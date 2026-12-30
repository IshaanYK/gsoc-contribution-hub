# GSoC Contribution Dossier: `deepset-ai/haystack` #14518

- **Organization**: AI / NLP Open Source
- **Upstream Issue**: [FallbackChatGenerator does not switch generators when a Responses call returns status=failed](https://github.com/deepset-ai/haystack/issues/14518)
- **Prepared Branch**: [`IshaanYK:gsoc/fix-14518-fallbackchatgenerator-does-not-switc`](https://github.com/IshaanYK/haystack/tree/gsoc/fix-14518-fallbackchatgenerator-does-not-switc)
- **Status**: Ready for Review (Tests Passed)
- **1-Click Open Upstream PR**: [Create Pull Request on GitHub](https://github.com/deepset-ai/haystack/compare/main...IshaanYK:gsoc/fix-14518-fallbackchatgenerator-does-not-switc?expand=1)

## Root Cause Analysis
_get_response_finish_reason in haystack/components/generators/chat/openai_responses.py did not check for response.status == "failed" and returned "stop" by default. Because no exception was raised on a HTTP 200 payload with status="failed", FallbackChatGenerator treated the response as successful instead of failing over to the next generator.

## Modified Files
- `haystack/components/generators/chat/openai_responses.py`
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

======================= 147 passed, 2 skipped in 2.97s ========================
```

## Proposed PR Title & Body
**Title:** `Raise RuntimeError when OpenAI Responses returns status=failed`

```markdown
Fixes #14518.

`_get_response_finish_reason` previously fell through to `"stop"` when a non-streaming OpenAI Responses payload had `status="failed"`, preventing `FallbackChatGenerator` from catching a failure and switching to the next generator. Raises a `RuntimeError` when `response.status == "failed"`, including error code and message when present.

Updated `test/components/agents/test_agent.py` with a unit test covering `_get_model_exit_reason` and failed response handling.
```

## Full Diff
```diff
diff --git a/haystack/components/generators/chat/openai_responses.py b/haystack/components/generators/chat/openai_responses.py
index 555cefc5a..0fbe061f8 100644
--- a/haystack/components/generators/chat/openai_responses.py
+++ b/haystack/components/generators/chat/openai_responses.py
@@ -59,6 +59,12 @@ _DEFAULT_MAX_RETRIES = 5
 
 def _get_response_finish_reason(response: Response | ParsedResponse) -> FinishReason:
     """Return the normalized finish reason for a terminal OpenAI Responses API response."""
+    if response.status == "failed":
+        error = getattr(response, "error", None)
+        code = getattr(error, "code", None) if error is not None else None
+        message = getattr(error, "message", None) if error is not None else None
+        detail = ": ".join(part for part in (code, message) if part) or "Response status is 'failed'."
+        raise RuntimeError(detail)
     if (
         response.status == "incomplete"
         and response.incomplete_details is not None
diff --git a/test/components/agents/test_agent.py b/test/components/agents/test_agent.py
index 992ba303a..dec0d5db2 100644
--- a/test/components/agents/test_agent.py
+++ b/test/components/agents/test_agent.py
@@ -731,6 +731,19 @@ class TestGetModelExitReason:
     def test_empty_message_batch_is_not_an_exit(self):
         assert _get_model_exit_reason([]) is None
 
+    def test_failed_responses_status_raises_runtime_error(self):
+        from types import SimpleNamespace
+
+        from haystack.components.generators.chat.openai_responses import _get_response_finish_reason
+
+        failed_response = SimpleNamespace(
+            status="failed",
+            error=SimpleNamespace(code="server_error", message="upstream generation failed"),
+            output=[],
+        )
+        with pytest.raises(RuntimeError, match="server_error: upstream generation failed"):
+            _get_response_finish_reason(failed_response)  # type: ignore[arg-type]
+
 
 class TestAgentRun:
     def test_agent_with_no_tools(self):

```
