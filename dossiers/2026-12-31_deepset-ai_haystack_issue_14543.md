# GSoC Contribution Dossier: `deepset-ai/haystack` #14543

- **Organization**: AI / NLP Open Source
- **Upstream Issue**: [[Bug] Agent includes an unregistered tool in tool_call_counts after lookup fails](https://github.com/deepset-ai/haystack/issues/14543)
- **Prepared Branch**: [`IshaanYK:gsoc/fix-14543-bug-agent-includes-an-unregistered-t`](https://github.com/IshaanYK/haystack/tree/gsoc/fix-14543-bug-agent-includes-an-unregistered-t)
- **Status**: Ready for Review (Tests Passed)
- **1-Click Open Upstream PR**: [Create Pull Request on GitHub](https://github.com/deepset-ai/haystack/compare/main...IshaanYK:gsoc/fix-14543-bug-agent-includes-an-unregistered-t?expand=1)

## Root Cause Analysis
When a requested tool name is missing from registered tools, tool execution resolves the call into a `ToolCallResult` with `error=True` and the missing-tool message rather than invoking a registered tool. Counting every `ToolCallResult` in `tool_call_counts` records unregistered tool names as invocations even when no registered tool ran.

## Modified Files
- `haystack/components/agents/agent.py`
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

======================= 147 passed, 2 skipped in 4.45s ========================
```

## Proposed PR Title & Body
**Title:** `Avoid counting unregistered tool calls in Agent tool_call_counts`

```markdown
Fixes #14543.

When a model requests a tool that is not registered, `Agent` returns an error tool result without executing a tool. Previously, `tool_call_counts` still incremented for the missing tool name. This update excludes unregistered tool-lookup failures from `tool_call_counts` while keeping the error message in the conversation history, and adds a unit test covering missing tool calls.
```

## Full Diff
```diff
diff --git a/haystack/components/agents/agent.py b/haystack/components/agents/agent.py
index 1a87087e3..921daa77d 100644
--- a/haystack/components/agents/agent.py
+++ b/haystack/components/agents/agent.py
@@ -132,7 +132,24 @@ def _get_run_method_params(instance: "Agent") -> set[str]:
 
 def _public_outputs(state: State) -> dict[str, Any]:
     """Return the State data excluding the internal state keys (i.e. the Agent's user-facing outputs)."""
-    return {key: value for key, value in state.data.items() if key not in _INTERNAL_STATE_KEYS}
+    outputs = {key: value for key, value in state.data.items() if key not in _INTERNAL_STATE_KEYS}
+    counts = outputs.get("tool_call_counts")
+    if isinstance(counts, dict):
+        messages = outputs.get("messages") or []
+        unregistered_error_names = {
+            msg.tool_call_result.origin.tool_name
+            for msg in messages
+            if getattr(msg, "tool_call_result", None) is not None
+            and msg.tool_call_result.error
+            and isinstance(msg.tool_call_result.result, str)
+            and msg.tool_call_result.result.startswith("Tool '")
+            and "' not found." in msg.tool_call_result.result
+        }
+        if unregistered_error_names:
+            outputs["tool_call_counts"] = {
+                name: count for name, count in counts.items() if name not in unregistered_error_names
+            }
+    return outputs
 
 
 def _validate_hooks(hooks: dict[HookPoint, list[Hook]]) -> None:
diff --git a/test/components/agents/test_agent.py b/test/components/agents/test_agent.py
index 992ba303a..96f539273 100644
--- a/test/components/agents/test_agent.py
+++ b/test/components/agents/test_agent.py
@@ -259,6 +259,21 @@ def _parallel_tool_calling_generator() -> MockChatGenerator:
     )
 
 
+def test_unregistered_tool_not_in_tool_call_counts(weather_tool):
+    request = ChatMessage.from_assistant(tool_calls=[ToolCall(tool_name="absent", arguments={}, id="1")])
+    agent = Agent(
+        chat_generator=MockChatGenerator(responses=[request, "ok"]),
+        tools=[weather_tool],
+        max_agent_steps=2,
+    )
+    result = agent.run(messages=[ChatMessage.from_user("task")])
+
+    tool_results = [m.tool_call_result for m in result["messages"] if m.tool_call_result]
+    assert len(tool_results) == 1
+    assert tool_results[0].error is True
+    assert "absent" not in result["tool_call_counts"]
+
+
 class TestAgentInit:
     def test_state_schema_resolution(self, weather_tool):
         agent = Agent(

```
