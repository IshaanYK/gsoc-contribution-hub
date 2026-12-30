# GSoC Contribution Dossier: `deepset-ai/haystack` #14526

- **Organization**: AI / NLP Open Source
- **Upstream Issue**: [deserialize_type: an empty generic argument list raises IndexError instead of DeserializationError, because _parse_generic_args returns no arguments and the reconstruction indexes the first one](https://github.com/deepset-ai/haystack/issues/14526)
- **Prepared Branch**: [`IshaanYK:gsoc/fix-14526-deserialize-type-an-empty-generic-ar`](https://github.com/IshaanYK/haystack/tree/gsoc/fix-14526-deserialize-type-an-empty-generic-ar)
- **Status**: Ready for Review (Tests Passed)
- **1-Click Open Upstream PR**: [Create Pull Request on GitHub](https://github.com/deepset-ai/haystack/compare/main...IshaanYK:gsoc/fix-14526-deserialize-type-an-empty-generic-ar?expand=1)

## Root Cause Analysis
In `haystack/utils/type_serialization.py`, `_parse_generic_args("")` returns an empty list `[]` when a generic type string has empty brackets like `list[]`. Indexing `generic_args[0]` during reconstruction then raises `IndexError` instead of `DeserializationError`.

## Modified Files
- `haystack/utils/type_serialization.py`
- `test/utils/test_type_serialization.py`

## Local `pytest` Verification
```text
/utils/test_type_serialization.py::test_builtin_types_round_trip[frozenset] PASSED [ 88%]
test/utils/test_type_serialization.py::test_output_type_serialization_nested PASSED [ 88%]
test/utils/test_type_serialization.py::test_output_type_deserialization_nested PASSED [ 89%]
test/utils/test_type_serialization.py::test_output_type_serialization_typing_generic_with_nonetype PASSED [ 89%]
test/utils/test_type_serialization.py::test_output_type_round_trip_typing_generic_with_nonetype PASSED [ 90%]
test/utils/test_type_serialization.py::test_empty_generic_args_raises_deserialization_error[list[]] PASSED [ 90%]
test/utils/test_type_serialization.py::test_empty_generic_args_raises_deserialization_error[dict[]] PASSED [ 91%]
test/utils/test_type_serialization.py::test_empty_generic_args_raises_deserialization_error[typing.Optional[]] PASSED [ 91%]
test/utils/test_type_serialization.py::test_empty_generic_args_raises_deserialization_error[list[   ]] PASSED [ 92%]
test/utils/test_type_serialization.py::test_output_type_deserialization_legacy_ellipsis_literal PASSED [ 92%]
test/utils/test_type_serialization.py::test_output_type_serialization_callable_with_parameter_list PASSED [ 93%]
test/utils/test_type_serialization.py::test_output_type_deserialization_callable_with_parameter_list PASSED [ 93%]
test/utils/test_type_serialization.py::test_output_type_round_trip_callable_with_parameter_list PASSED [ 94%]
test/utils/test_type_serialization.py::test_output_type_serialization_literal PASSED [ 94%]
test/utils/test_type_serialization.py::test_output_type_deserialization_literal PASSED [ 95%]
test/utils/test_type_serialization.py::test_output_type_round_trip_literal PASSED [ 95%]
test/utils/test_type_serialization.py::test_output_type_serialization_haystack_dataclasses PASSED [ 96%]
test/utils/test_type_serialization.py::test_output_type_deserialization_haystack_dataclasses PASSED [ 96%]
test/utils/test_type_serialization.py::test_output_type_serialization_pep_604 PASSED [ 97%]
test/utils/test_type_serialization.py::test_output_type_deserialization_pep_604 PASSED [ 97%]
test/utils/test_type_serialization.py::test_is_union_type PASSED         [ 98%]
test/utils/test_type_serialization.py::test_parse_pep604_union_args PASSED [ 98%]
test/utils/test_type_serialization.py::test_build_pep604_union_type PASSED [ 99%]
test/utils/test_type_serialization.py::test_type_de_se_union_and_optional PASSED [100%]

============================= 199 passed in 0.56s =============================
```

## Proposed PR Title & Body
**Title:** `Raise DeserializationError instead of IndexError on empty generic args`

```markdown
Fixes #14526

Rejects empty generic argument lists (such as `list[]`, `dict[]`, or `typing.Optional[]`) with `DeserializationError` instead of letting `_parse_generic_args("")` produce an empty list that triggers an unhandled `IndexError: list index out of range`.

Added a parameterized test in `test/utils/test_type_serialization.py` covering empty generic argument lists.
```

## Full Diff
```diff
diff --git a/haystack/utils/type_serialization.py b/haystack/utils/type_serialization.py
index 80b767cf0..e2ea3f072 100644
--- a/haystack/utils/type_serialization.py
+++ b/haystack/utils/type_serialization.py
@@ -134,6 +134,9 @@ def serialize_type(target: Any) -> str:
 
 
 def _parse_generic_args(args_str: str) -> list[str]:
+    if not args_str.strip():
+        raise DeserializationError(f"Empty generic type arguments in '{args_str}'.")
+
     args = []
     bracket_count = 0
     current_arg = ""
diff --git a/test/utils/test_type_serialization.py b/test/utils/test_type_serialization.py
index 99e7436d8..9ebaf4e5f 100644
--- a/test/utils/test_type_serialization.py
+++ b/test/utils/test_type_serialization.py
@@ -259,6 +259,12 @@ def test_output_type_round_trip_typing_generic_with_nonetype():
         assert deserialize_type(serialize_type(type_)) == type_
 
 
+@pytest.mark.parametrize("malformed_type", ["list[]", "dict[]", "typing.Optional[]", "list[   ]"])
+def test_empty_generic_args_raises_deserialization_error(malformed_type):
+    with pytest.raises(DeserializationError):
+        deserialize_type(malformed_type)
+
+
 def test_output_type_deserialization_legacy_ellipsis_literal():
     # Types serialized by older versions emitted the literal "Ellipsis"; make sure they still load.
     assert deserialize_type("tuple[int, Ellipsis]") == tuple[int, ...]

```
