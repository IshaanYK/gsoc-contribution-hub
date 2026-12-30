# GSoC Contribution Dossier: `deepset-ai/haystack` #14474

- **Organization**: AI / NLP Open Source
- **Upstream Issue**: [JsonSchemaValidator rejects a valid reply when a string field contains JSON text](https://github.com/deepset-ai/haystack/issues/14474)
- **Prepared Branch**: [`IshaanYK:gsoc/fix-14474-jsonschemavalidator-rejects-a-valid`](https://github.com/IshaanYK/haystack/tree/gsoc/fix-14474-jsonschemavalidator-rejects-a-valid)
- **Status**: Ready for Review (Tests Passed)
- **1-Click Open Upstream PR**: [Create Pull Request on GitHub](https://github.com/deepset-ai/haystack/compare/main...IshaanYK:gsoc/fix-14474-jsonschemavalidator-rejects-a-valid?expand=1)

## Root Cause Analysis
`JsonSchemaValidator.run` unconditionally called `_recursive_json_to_object` on the decoded message payload prior to schema validation. This parsed JSON-formatted strings into dicts or lists even when the corresponding JSON Schema field explicitly expected a `string`, causing `jsonschema.validate` to reject valid string values.

## Modified Files
- `haystack/components/validators/json_schema.py`
- `test/components/validators/test_json_schema.py`

## Local `pytest` Verification
```text
ator::test_validation_error_for_top_level_json_scalar[true] PASSED [ 63%]
test/components/validators/test_json_schema.py::TestJsonSchemaValidator::test_validation_error_for_top_level_json_scalar[null] PASSED [ 65%]
test/components/validators/test_json_schema.py::TestJsonSchemaValidator::test_preserves_json_text_in_string_fields PASSED [ 68%]
test/components/validators/test_json_schema.py::TestJsonSchemaValidator::test_validates_multiple_messages_against_json_schema PASSED [ 70%]
test/components/validators/test_json_schema.py::TestJsonSchemaValidator::test_validates_message_against_openai_function_calling_schema PASSED [ 72%]
test/components/validators/test_json_schema.py::TestJsonSchemaValidator::test_validates_multiple_messages_against_openai_function_calling_schema PASSED [ 75%]
test/components/validators/test_json_schema.py::TestJsonSchemaValidator::test_validates_function_call_with_boolean_schema[True-validated] PASSED [ 77%]
test/components/validators/test_json_schema.py::TestJsonSchemaValidator::test_validates_function_call_with_boolean_schema[False-validation_error] PASSED [ 79%]
test/components/validators/test_json_schema.py::TestJsonSchemaValidator::test_validates_function_call_list_with_array_arguments PASSED [ 81%]
test/components/validators/test_json_schema.py::TestJsonSchemaValidator::test_malformed_function_call_returns_recovery_message[empty_object] PASSED [ 84%]
test/components/validators/test_json_schema.py::TestJsonSchemaValidator::test_malformed_function_call_returns_recovery_message[missing_arguments] PASSED [ 86%]
test/components/validators/test_json_schema.py::TestJsonSchemaValidator::test_malformed_function_call_returns_recovery_message[non_object] PASSED [ 88%]
test/components/validators/test_json_schema.py::TestJsonSchemaValidator::test_malformed_function_call_returns_recovery_message[malformed_list_item] PASSED [ 90%]
test/components/validators/test_json_schema.py::TestJsonSchemaValidator::test_malformed_function_call_uses_custom_error_template PASSED [ 93%]
test/components/validators/test_json_schema.py::TestJsonSchemaValidator::test_construct_custom_error_recovery_message PASSED [ 95%]
test/components/validators/test_json_schema.py::TestJsonSchemaValidator::test_schema_validator_in_pipeline_validated PASSED [ 97%]
test/components/validators/test_json_schema.py::TestJsonSchemaValidator::test_schema_validator_in_pipeline_validation_error PASSED [100%]

============================= 44 passed in 0.46s ==============================
```

## Proposed PR Title & Body
**Title:** `Preserve JSON strings in string-typed schema fields in JsonSchemaValidator`

```markdown
Fixes #14474.

Root cause: `JsonSchemaValidator.run` unconditionally ran `_recursive_json_to_object` on the parsed message payload before schema validation, parsing JSON-encoded objects and arrays inside string values even when the target JSON Schema expects a `string`.

Fix: Avoid recursively converting JSON strings into objects/arrays when the schema for the current value or property allows `string` (unless using an OpenAI function-calling schema where `function.arguments` is a JSON-encoded string).

Test: Added a unit test in `test/components/validators/test_json_schema.py` verifying that JSON text inside string-typed schema fields is validated as a string and preserved under `validated`.
```

## Full Diff
```diff
diff --git a/haystack/components/validators/json_schema.py b/haystack/components/validators/json_schema.py
index 38644761d..0e4e0de5d 100644
--- a/haystack/components/validators/json_schema.py
+++ b/haystack/components/validators/json_schema.py
@@ -161,14 +161,13 @@ class JsonSchemaValidator:
 
         if json_schema is None:
             raise ValueError("Provide a JSON schema for validation either in the run method or in the component init.")
-        # fc payload is json object but subtree `parameters` is string - we need to convert to json object
-        # we need complete json to validate it against schema
-        last_message_json = self._recursive_json_to_object(last_message_content)
         using_openai_schema: bool = self._is_openai_function_calling_schema(json_schema)
         if using_openai_schema:
             validation_schema = json_schema["parameters"]
+            last_message_json = self._recursive_json_to_object(last_message_content)
         else:
             validation_schema = json_schema
+            last_message_json = self._prepare_value_for_schema(last_message_content, validation_schema)
         try:
             if using_openai_schema:
                 calls = last_message_json if isinstance(last_message_json, list) else [last_message_json]
@@ -206,6 +205,65 @@ class JsonSchemaValidator:
             )
             return {"validation_error": [ChatMessage.from_user(recovery_prompt)]}
 
+    @staticmethod
+    def _schema_accepts_string(schema: Any) -> bool:
+        if not isinstance(schema, dict):
+            return False
+        schema_type = schema.get("type")
+        if schema_type == "string" or (isinstance(schema_type, list) and "string" in schema_type):
+            return True
+        for combinator in ("anyOf", "oneOf", "allOf"):
+            options = schema.get(combinator)
+            if isinstance(options, list) and any(
+                JsonSchemaValidator._schema_accepts_string(option) for option in options
+            ):
+                return True
+        return False
+
+    def _prepare_value_for_schema(self, value: Any, schema: Any) -> Any:
+        if isinstance(value, str):
+            if self._schema_accepts_string(schema):
+                return value
+            try:
+                parsed = json.loads(value)
+            except ValueError:
+                return value
+            if isinstance(parsed, (dict, list)):
+                return self._prepare_value_for_schema(parsed, schema)
+            return value
+
+        if isinstance(value, dict):
+            if not isinstance(schema, dict):
+                return {k: self._recursive_json_to_object(v) for k, v in value.items()}
+            properties = schema.get("properties") if isinstance(schema.get("properties"), dict) else {}
+            additional = schema.get("additionalProperties")
+            prepared: dict[str, Any] = {}
+            for k, v in value.items():
+                if k in properties:
+                    prop_schema = properties[k]
+                elif isinstance(additional, dict):
+                    prop_schema = additional
+                else:
+                    prop_schema = None
+                prepared[k] = self._prepare_value_for_schema(v, prop_schema)
+            return prepared
+
+        if isinstance(value, list):
+            if not isinstance(schema, dict):
+                return [self._recursive_json_to_object(item) for item in value]
+            schema_type = schema.get("type")
+            validates_array = schema_type == "array" or (isinstance(schema_type, list) and "array" in schema_type)
+            items_schema = schema.get("items") if validates_array else schema
+            if isinstance(items_schema, list):
+                prepared_items = []
+                for idx, item in enumerate(value):
+                    item_schema = items_schema[idx] if idx < len(items_schema) else schema.get("additionalItems")
+                    prepared_items.append(self._prepare_value_for_schema(item, item_schema))
+                return prepared_items
+            return [self._prepare_value_for_schema(item, items_schema) for item in value]
+
+        return value
+
     def _construct_error_recovery_message(
         self,
         error_template: str,
diff --git a/test/components/validators/test_json_schema.py b/test/components/validators/test_json_schema.py
index b2127a117..ad2b7851e 100644
--- a/test/components/validators/test_json_schema.py
+++ b/test/components/validators/test_json_schema.py
@@ -209,6 +209,21 @@ class TestJsonSchemaValidator:
         assert "validation_error" in result
         assert len(result["validation_error"]) == 1
 
+    def test_preserves_json_text_in_string_fields(self):
+        schema = {
+            "type": "object",
+            "properties": {"path": {"type": "string"}, "content": {"type": "string"}},
+            "required": ["path", "content"],
+        }
+        message = ChatMessage.from_assistant(
+            json.dumps({"path": "package.json", "content": '{"name": "demo", "version": "1.0.0"}'})
+        )
+        validator = JsonSchemaValidator(json_schema=schema)
+
+        result = validator.run([message])
+
+        assert result == {"validated": [message]}
+
     #  Validates multiple messages against a provided JSON schema successfully.
     def test_validates_multiple_messages_against_json_schema(self, json_schema_github_compare, genuine_fc_message):
         validator = JsonSchemaValidator()

```
