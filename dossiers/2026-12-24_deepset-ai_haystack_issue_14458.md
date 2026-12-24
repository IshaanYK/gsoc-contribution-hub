# GSoC Contribution Dossier: `deepset-ai/haystack` #14458

- **Organization**: AI / NLP Open Source
- **Upstream Issue**: [Compaction can remove a tool call rejection before the model has seen it](https://github.com/deepset-ai/haystack/issues/14458)
- **Prepared Branch**: [`IshaanYK:gsoc/fix-14458-compaction-can-remove-a-tool-call-re`](https://github.com/IshaanYK/haystack/tree/gsoc/fix-14458-compaction-can-remove-a-tool-call-re)
- **Status**: Ready for Review (Tests Passed)
- **1-Click Open Upstream PR**: [Create Pull Request on GitHub](https://github.com/deepset-ai/haystack/compare/main...IshaanYK:gsoc/fix-14458-compaction-can-remove-a-tool-call-re?expand=1)

## Root Cause Analysis
When a hook splits an assistant message with multiple tool calls into separate assistant messages, `_agent_step_spans` ended each span before the next assistant message. Compactors then treated each split part as a separate step, allowing earlier rejections and their tool results to be compacted away while retaining later parts of the same reply.

## Modified Files
- `haystack/hooks/compaction/utils.py`
- `test/hooks/compaction/test_sliding_window.py`

## Local `pytest` Verification
```text
st_sliding_window.py::TestSlidingWindowCompactor::test_omission_note_can_be_turned_off PASSED [ 54%]
test/hooks/compaction/test_sliding_window.py::TestSlidingWindowCompactor::test_omission_note_can_be_customized[placeholder-substituted] PASSED [ 57%]
test/hooks/compaction/test_sliding_window.py::TestSlidingWindowCompactor::test_omission_note_can_be_customized[no-placeholder-used-as-written] PASSED [ 60%]
test/hooks/compaction/test_sliding_window.py::TestSlidingWindowCompactor::test_omission_note_can_be_customized[other-braces-left-alone] PASSED [ 62%]
test/hooks/compaction/test_sliding_window.py::TestSlidingWindowCompactor::test_returns_none_when_only_an_earlier_note_would_be_removed PASSED [ 65%]
test/hooks/compaction/test_sliding_window.py::TestSlidingWindowCompactor::test_returns_none_when_there_is_nothing_to_remove[conversation-already-fits] PASSED [ 68%]
test/hooks/compaction/test_sliding_window.py::TestSlidingWindowCompactor::test_returns_none_when_there_is_nothing_to_remove[only-system] PASSED [ 71%]
test/hooks/compaction/test_sliding_window.py::TestSlidingWindowCompactor::test_returns_none_when_there_is_nothing_to_remove[only-system-and-task] PASSED [ 74%]
test/hooks/compaction/test_sliding_window.py::TestSlidingWindowCompactor::test_keeps_a_parallel_tool_call_together_with_all_results PASSED [ 77%]
test/hooks/compaction/test_sliding_window.py::TestSlidingWindowCompactor::test_min_keep_steps_wins_over_an_unaffordable_target[0-0] PASSED [ 80%]
test/hooks/compaction/test_sliding_window.py::TestSlidingWindowCompactor::test_min_keep_steps_wins_over_an_unaffordable_target[1-1] PASSED [ 82%]
test/hooks/compaction/test_sliding_window.py::TestSlidingWindowCompactor::test_min_keep_steps_wins_over_an_unaffordable_target[2-2] PASSED [ 85%]
test/hooks/compaction/test_sliding_window.py::TestSlidingWindowCompactor::test_min_keep_steps_wins_over_an_unaffordable_target[20-2] PASSED [ 88%]
test/hooks/compaction/test_sliding_window.py::TestSlidingWindowCompactor::test_rejects_negative_min_keep_steps PASSED [ 91%]
test/hooks/compaction/test_sliding_window.py::TestSlidingWindowCompactor::test_keeping_no_steps_still_preserves_the_current_task PASSED [ 94%]
test/hooks/compaction/test_sliding_window.py::TestSlidingWindowCompactor::test_serde_round_trip PASSED [ 97%]
test/hooks/compaction/test_sliding_window.py::TestSlidingWindowCompactorAsync::test_compact_async_matches_compact PASSED [100%]

============================= 35 passed in 0.46s ==============================
```

## Proposed PR Title & Body
**Title:** `Keep split reply parts in a single agent step span during compaction`

```markdown
Fixes #14458.

When a hook splits a single assistant reply into multiple assistant messages (such as partial tool call rejections followed by approved calls), `_agent_step_spans` previously treated each assistant message as a separate step. This allowed compaction to drop or summarize earlier parts of the same reply while keeping later parts.

Updated `_agent_step_spans` to extend a step span across subsequent assistant messages marked as split continuations of the same reply, and added a unit test in `test/hooks/compaction/test_sliding_window.py`.
```

## Full Diff
```diff
diff --git a/haystack/hooks/compaction/utils.py b/haystack/hooks/compaction/utils.py
index 82605c057..edcc4f79f 100644
--- a/haystack/hooks/compaction/utils.py
+++ b/haystack/hooks/compaction/utils.py
@@ -81,9 +81,12 @@ def _agent_step_spans(messages: list[ChatMessage], start: int) -> list[tuple[int
         if not messages[index].is_from(role=ChatRole.ASSISTANT):
             index += 1
             continue
-        # Find the end of the step by looking for the first message that is not a tool result.
+        # Find the end of the step, including tool results and any split assistant continuations.
         end = index + 1
-        while end < len(messages) and messages[end].tool_call_results:
+        while end < len(messages) and (
+            messages[end].tool_call_results
+            or (messages[end].is_from(role=ChatRole.ASSISTANT) and messages[end].meta.get("split_reply"))
+        ):
             end += 1
         # Record the span and continue searching for the next step.
         spans.append((index, end))
diff --git a/test/hooks/compaction/test_sliding_window.py b/test/hooks/compaction/test_sliding_window.py
index 87d75ecaf..b26f81701 100644
--- a/test/hooks/compaction/test_sliding_window.py
+++ b/test/hooks/compaction/test_sliding_window.py
@@ -230,6 +230,34 @@ class TestSlidingWindowCompactor:
         assert compacted == [messages[0], compacted[1], *messages[3:]]
         assert compacted[1].meta[_COMPACTION_META_KEY]["removed_messages"] == 2
 
+    def test_keeps_split_reply_parts_together_in_one_step(self):
+        rejected_call = ChatMessage.from_assistant(tool_calls=[ToolCall("delete_file", {"path": "app.db"}, id="c1")])
+        rejected_res = ChatMessage.from_tool(
+            tool_result="rejected: never delete app.db",
+            origin=ToolCall("delete_file", {"path": "app.db"}, id="c1"),
+            error=True,
+        )
+        approved_call = ChatMessage.from_assistant(
+            tool_calls=[ToolCall("read_log", {"path": "app.log"}, id="c2")], meta={"split_reply": True}
+        )
+        approved_res = tool_result(result="log output", call_id="c2")
+        latest_call = tool_call("c3")
+        latest_res = tool_result(result="latest output", call_id="c3")
+        messages = [
+            ChatMessage.from_system(text="rules"),
+            ChatMessage.from_user(text="current task"),
+            rejected_call,
+            rejected_res,
+            approved_call,
+            approved_res,
+            latest_call,
+            latest_res,
+        ]
+        compacted = SlidingWindowCompactor(min_keep_steps=1, omission_note=None).compact(
+            messages=messages, target_tokens=SMALLEST, token_counter=COUNTER
+        )
+        assert compacted == [messages[0], messages[1], latest_call, latest_res]
+
     def test_keeps_or_removes_a_system_reminder_with_the_reply_after_it(self):
         messages = [
             ChatMessage.from_system(text="rules"),

```
