# GSoC Contribution Dossier: `deepset-ai/haystack` #14401

- **Organization**: AI / NLP Open Source
- **Upstream Issue**: [ConfirmationHook on a coordinator Agent does not ask about tool calls made by a sub-agent behind AgentTool](https://github.com/deepset-ai/haystack/issues/14401)
- **Prepared Branch**: [`IshaanYK:gsoc/fix-14401-confirmationhook-on-a-coordinator-ag`](https://github.com/IshaanYK/haystack/tree/gsoc/fix-14401-confirmationhook-on-a-coordinator-ag)
- **Status**: Ready for Review (Tests Passed)
- **1-Click Open Upstream PR**: [Create Pull Request on GitHub](https://github.com/deepset-ai/haystack/compare/main...IshaanYK:gsoc/fix-14401-confirmationhook-on-a-coordinator-ag?expand=1)

## Root Cause Analysis
When a coordinator Agent delegates to a sub-agent through AgentTool, the sub-agent runs its own tool loop using only its own registered hooks. Because before_tool hooks such as ConfirmationHook on the coordinator were not propagated to the wrapped sub-agent, tool calls made inside the sub-agent bypassed the coordinator's confirmation checks.

## Modified Files
- `haystack/components/agents/agent.py`
- `test/hooks/human_in_the_loop/test_hooks.py`

## Local `pytest` Verification
```text
test/hooks/human_in_the_loop/test_hooks.py::TestConfirmationHook::test_to_dict PASSED [ 40%]
test/hooks/human_in_the_loop/test_hooks.py::TestConfirmationHook::test_from_dict_round_trip PASSED [ 43%]
test/hooks/human_in_the_loop/test_hooks.py::TestConfirmationHook::test_tuple_key_round_trips PASSED [ 46%]
test/hooks/human_in_the_loop/test_hooks.py::TestConfirmationHookWildcard::test_wildcard_applies_to_any_tool PASSED [ 50%]
test/hooks/human_in_the_loop/test_hooks.py::TestConfirmationHookWildcard::test_coordinator_confirmation_hook_applies_to_agent_tool_subagent PASSED [ 53%]
test/hooks/human_in_the_loop/test_hooks.py::TestConfirmationHookWildcard::test_specific_key_beats_wildcard PASSED [ 56%]
test/hooks/human_in_the_loop/test_hooks.py::TestConfirmationHookAsync::test_keeps_messages_after_the_last_user_message PASSED [ 60%]
test/hooks/human_in_the_loop/test_hooks.py::TestConfirmationHookAsync::test_reject_drops_tool_call_and_appends_result PASSED [ 63%]
test/hooks/human_in_the_loop/test_hooks.py::TestConfirmationHookAsync::test_preserves_reasoning_and_tool_call_extra[ui_result0] PASSED [ 66%]
test/hooks/human_in_the_loop/test_hooks.py::TestConfirmationHookAsync::test_preserves_reasoning_and_tool_call_extra[ui_result1] PASSED [ 70%]
test/hooks/human_in_the_loop/test_hooks.py::TestConfirmationHookAsync::test_preserves_reasoning_and_tool_call_extra[ui_result2] PASSED [ 73%]
test/hooks/human_in_the_loop/test_hooks.py::TestConfirmationHookTracing::test_adds_one_tool_span_per_confirmation_strategy PASSED [ 76%]
test/hooks/human_in_the_loop/test_hooks.py::TestConfirmationHookTracing::test_omits_decision_content_when_content_tracing_is_disabled PASSED [ 80%]
test/hooks/human_in_the_loop/test_hooks.py::TestConfirmationHookTracing::test_adds_decision_tags_to_tool_span_async PASSED [ 83%]
test/hooks/human_in_the_loop/test_hooks.py::TestConfirmationHookTracing::test_tool_span_can_close_without_a_decision PASSED [ 86%]
test/hooks/human_in_the_loop/test_hooks.py::TestConfirmationHookPendingInvariant::test_all_confirmed PASSED [ 90%]
test/hooks/human_in_the_loop/test_hooks.py::TestConfirmationHookPendingInvariant::test_all_rejected PASSED [ 93%]
test/hooks/human_in_the_loop/test_hooks.py::TestConfirmationHookPendingInvariant::test_mixed_reject_and_confirm PASSED [ 96%]
test/hooks/human_in_the_loop/test_hooks.py::TestConfirmationHookPendingInvariant::test_mixed_reject_and_modify PASSED [100%]

============================= 30 passed in 0.88s ==============================
```

## Proposed PR Title & Body
**Title:** `Propagate before_tool hooks to sub-agents wrapped in AgentTool`

```markdown
Fixes #14401.

Root cause: When delegating to a sub-agent via `AgentTool`, the sub-agent executed with only its own hooks and did not receive `before_tool` hooks (such as `ConfirmationHook`) configured on the coordinator `Agent`.

Added `before_tool` hook propagation to sub-agents wrapped in `AgentTool` and added a unit test in `test/hooks/human_in_the_loop/test_hooks.py`.
```

## Full Diff
```diff
diff --git a/haystack/components/agents/agent.py b/haystack/components/agents/agent.py
index 1a87087e3..76bcd32d8 100644
--- a/haystack/components/agents/agent.py
+++ b/haystack/components/agents/agent.py
@@ -544,6 +544,17 @@ class Agent:
         hooks = hooks or {}
         _validate_hooks(hooks)
 
+        if hooks.get(BEFORE_TOOL) and tools:
+            from haystack.tools.agent_tool import AgentTool
+
+            tool_list = tools if isinstance(tools, list) else list(flatten_tools_or_toolsets(tools))
+            for t in tool_list:
+                if isinstance(t, AgentTool) and isinstance(t._component, Agent):
+                    sub_hooks = t._component.hooks.setdefault(BEFORE_TOOL, [])
+                    for h in hooks[BEFORE_TOOL]:
+                        if h not in sub_hooks:
+                            sub_hooks.append(h)
+
         # --- Attributes ---
         self.chat_generator = chat_generator
         # We use an explicit None check for tools b/c testing for truthiness calls __len__, which for SearchableToolset
diff --git a/test/hooks/human_in_the_loop/test_hooks.py b/test/hooks/human_in_the_loop/test_hooks.py
index a464740ac..aed82159b 100644
--- a/test/hooks/human_in_the_loop/test_hooks.py
+++ b/test/hooks/human_in_the_loop/test_hooks.py
@@ -287,6 +287,54 @@ class TestConfirmationHookWildcard:
         assert new_messages[-1].tool_call_result is not None
         assert "rejected" in new_messages[-1].tool_call_result.result.lower()
 
+    def test_coordinator_confirmation_hook_applies_to_agent_tool_subagent(self):
+        from haystack import component
+        from haystack.components.agents import Agent
+        from haystack.tools import AgentTool
+
+        @component
+        class _ScriptedChatGenerator:
+            def __init__(self, turns):
+                self.turns = list(turns)
+
+            @component.output_types(replies=list[ChatMessage])
+            def run(self, messages, tools=None, **kwargs):
+                turn = self.turns.pop(0) if self.turns else "done"
+                if isinstance(turn, str):
+                    return {"replies": [ChatMessage.from_assistant(turn)]}
+                return {"replies": [ChatMessage.from_assistant(tool_calls=[ToolCall(tool_name=turn[0], arguments=turn[1])])]}
+
+        asked = []
+
+        class _RejectingUI(ConfirmationUI):
+            def get_user_confirmation(self, tool_name, tool_description, tool_params):
+                asked.append(tool_name)
+                return ConfirmationUIResult(action="reject")
+
+        def write_file(path: str, content: str) -> str:
+            return f"wrote {path}"
+
+        wf = create_tool_from_function(write_file)
+        hook = ConfirmationHook(
+            confirmation_strategies={
+                "write_file": BlockingConfirmationStrategy(
+                    confirmation_policy=AlwaysAskPolicy(), confirmation_ui=_RejectingUI()
+                )
+            }
+        )
+        worker = Agent(
+            chat_generator=_ScriptedChatGenerator([("write_file", {"path": "out.txt", "content": "data"}), "done"]),
+            tools=[wf],
+        )
+        agent_tool = AgentTool(agent=worker, name="worker", description="worker agent")
+        coordinator = Agent(
+            chat_generator=_ScriptedChatGenerator([("worker", {"messages": [{"role": "user", "content": "run"}]}), "done"]),
+            tools=[agent_tool],
+            hooks={"before_tool": [hook]},
+        )
+        coordinator.run(messages=[ChatMessage.from_user("start")])
+        assert asked == ["write_file"]
+
     def test_specific_key_beats_wildcard(self):
         add_tool = create_tool_from_function(
             function=addition_tool, name="addition_tool", description="Adds two integers."

```
