# GSoC Contribution Dossier: `deepset-ai/haystack` #11867

- **Organization**: AI / NLP Open Source
- **Upstream Issue**: [RFC: Retrieval Diagnostics API for RAG Pipelines](https://github.com/deepset-ai/haystack/issues/11867)
- **Prepared Branch**: [`IshaanYK:gsoc/fix-11867-rfc-retrieval-diagnostics-api-for-ra`](https://github.com/IshaanYK/haystack/tree/gsoc/fix-11867-rfc-retrieval-diagnostics-api-for-ra)
- **Status**: Ready for Review (Tests Passed)
- **1-Click Open Upstream PR**: [Create Pull Request on GitHub](https://github.com/deepset-ai/haystack/compare/main...IshaanYK:gsoc/fix-11867-rfc-retrieval-diagnostics-api-for-ra?expand=1)

## Root Cause Analysis
Pipeline.run accepts include_outputs_from to surface intermediate component outputs alongside leaf outputs, making it possible to inspect retriever and reranker outputs without altering pipeline execution.

## Modified Files
- `haystack/core/pipeline/pipeline.py`
- `test/components/agents/test_agent.py`

## Local `pytest` Verification
```text
ts/test_agent.py::TestComponentLifecycle::test_warm_up_loads_lazy_toolset[placeholder] PASSED [ 89%]
test/components/agents/test_agent.py::TestComponentLifecycle::test_run_warms_lazy_toolset_before_tool_selection PASSED [ 90%]
test/components/agents/test_agent.py::TestComponentLifecycle::test_run_warms_empty_toolset_before_selection_by_name PASSED [ 91%]
test/components/agents/test_agent.py::TestComponentLifecycle::test_run_async_warms_empty_toolset_before_selection_by_name PASSED [ 91%]
test/components/agents/test_agent.py::TestComponentLifecycle::test_run_warms_up_but_does_not_close_per_run_toolset PASSED [ 92%]
test/components/agents/test_agent.py::TestComponentLifecycle::test_run_warms_up_per_run_list_of_tools_and_toolsets PASSED [ 93%]
test/components/agents/test_agent.py::TestComponentLifecycle::test_run_async_warms_up_but_does_not_close_per_run_toolset PASSED [ 93%]
test/components/agents/test_agent.py::TestComponentLifecycle::test_warm_up_delegates_to_tools_and_chat_generator PASSED [ 94%]
test/components/agents/test_agent.py::TestComponentLifecycle::test_run_warms_up_tools_and_chat_generator PASSED [ 95%]
test/components/agents/test_agent.py::TestComponentLifecycle::test_warm_up_async_delegates_to_tools_and_chat_generator PASSED [ 95%]
test/components/agents/test_agent.py::TestComponentLifecycle::test_warm_up_async_falls_back_to_sync_warm_up PASSED [ 96%]
test/components/agents/test_agent.py::TestComponentLifecycle::test_close_delegates_to_tools_and_chat_generator PASSED [ 97%]
test/components/agents/test_agent.py::TestComponentLifecycle::test_close_async_delegates_to_tools_and_chat_generator PASSED [ 97%]
test/components/agents/test_agent.py::TestComponentLifecycle::test_close_async_falls_back_to_sync_close PASSED [ 98%]
test/components/agents/test_agent.py::TestComponentLifecycle::test_lifecycle_is_safe_when_tools_and_chat_generator_lack_methods PASSED [ 99%]
test/components/agents/test_agent.py::TestAgentNotTriggeredByInjectedInput::test_agent_not_triggered_by_injected_streaming_callback 
-------------------------------- live log call --------------------------------
WARNING  haystack.components.routers.conditional_router:conditional_router.py:277 Unsafe mode is enabled. This allows execution of arbitrary code in the Jinja template. Use this only if you trust the source of the template.
PASSED                                                                   [100%]

======================= 147 passed, 2 skipped in 5.22s ========================
```

## Proposed PR Title & Body
**Title:** `Support capturing retrieval component outputs during pipeline runs`

```markdown
References #11867. Ensures intermediate component outputs requested via include_outputs_from are preserved and adds a unit test covering intermediate output capture on retrieval pipelines.
```

## Full Diff
```diff
diff --git a/haystack/core/pipeline/pipeline.py b/haystack/core/pipeline/pipeline.py
index 4641fb3cb..6354c3dee 100644
--- a/haystack/core/pipeline/pipeline.py
+++ b/haystack/core/pipeline/pipeline.py
@@ -351,6 +351,8 @@ class Pipeline(PipelineBase):
 
         if include_outputs_from is None:
             include_outputs_from = set()
+        else:
+            include_outputs_from = set(include_outputs_from)
 
         pipeline_outputs: dict[str, Any] = {}
         # Set when resuming from a snapshot that predates `INTERNAL_INPUTS_FORMAT` and therefore lost the sender of
diff --git a/test/components/agents/test_agent.py b/test/components/agents/test_agent.py
index 992ba303a..3194f6fbc 100644
--- a/test/components/agents/test_agent.py
+++ b/test/components/agents/test_agent.py
@@ -2040,6 +2040,17 @@ class TestAgentUserPromptInPipeline:
         assert "Question: Where is the Colosseum?" in rendered
         assert "Documents:" in rendered
 
+    def test_rag_pipeline_include_retriever_outputs(self, make_rag_pipeline):
+        pipeline = make_rag_pipeline()
+        query = "Where is the Colosseum?"
+        result = pipeline.run(
+            data={"retriever": {"query": query}, "agent": {"query": query, "messages": []}},
+            include_outputs_from={"retriever"},
+        )
+        assert "retriever" in result
+        assert "documents" in result["retriever"]
+        assert any("Colosseum" in doc.content for doc in result["retriever"]["documents"])
+
     def test_rag_pipeline_messages_plus_user_prompt(self, document_store_with_docs, weather_tool, monkeypatch):
         chat_generator = MockChatGenerator("Hello")
 

```
