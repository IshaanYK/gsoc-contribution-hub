# GSoC Contribution Dossier: `pytest-dev/pytest` #7395

- **Organization**: Pytest / Python Testing (PSF)
- **Upstream Issue**: [skipping: possible improvements to pytest.mark.skipif/xfail condition handling](https://github.com/pytest-dev/pytest/issues/7395)
- **Prepared Branch**: [`IshaanYK:gsoc/fix-7395-skipping-possible-improvements-to-py`](https://github.com/IshaanYK/pytest/tree/gsoc/fix-7395-skipping-possible-improvements-to-py)
- **Status**: Ready for Review (Tests Passed)
- **1-Click Open Upstream PR**: [Create Pull Request on GitHub](https://github.com/pytest-dev/pytest/compare/main...IshaanYK:gsoc/fix-7395-skipping-possible-improvements-to-py?expand=1)

## Root Cause Analysis
`evaluate_condition` in `src/_pytest/skipping.py` only special-cased `str` conditions and passed all other objects directly to `bool()`, preventing deferred evaluation against `item` or `item.config` without string `eval()`.

## Modified Files
- `src/_pytest/skipping.py`
- `testing/test_skipping.py`

## Local `pytest` Verification
```text
........................................................................ [ 66%]
.....................................                                    [100%]
109 passed in 17.50s
```

## Proposed PR Title & Body
**Title:** `Support callable conditions taking item in skipif and xfail`

```markdown
Fixes #7395.

Allow `skipif` and `xfail` conditions to be callables accepting `item`, enabling config and item-based conditions without `eval` strings. Adds unit tests in `testing/test_skipping.py`.
```

## Full Diff
```diff
diff --git a/src/_pytest/skipping.py b/src/_pytest/skipping.py
index 465e100b2..1538cb7a7 100644
--- a/src/_pytest/skipping.py
+++ b/src/_pytest/skipping.py
@@ -136,6 +136,17 @@ def evaluate_condition(item: Item, mark: Mark, condition: object) -> tuple[bool,
             ]
             fail("\n".join(msglines), pytrace=False)
 
+    # Callable condition.
+    elif callable(condition):
+        try:
+            result = bool(condition(item))
+        except Exception as exc:
+            msglines = [
+                f"Error evaluating {mark.name!r} condition",
+                *traceback.format_exception_only(exc),
+            ]
+            fail("\n".join(msglines), pytrace=False)
+
     # Boolean condition.
     else:
         try:
diff --git a/testing/test_skipping.py b/testing/test_skipping.py
index 170573bd7..21a385bb6 100644
--- a/testing/test_skipping.py
+++ b/testing/test_skipping.py
@@ -104,6 +104,20 @@ class TestEvaluation:
         assert skipped
         assert skipped.reason == "condition: not hasattr(os, 'murks')"
 
+    def test_marked_skipif_callable_condition(self, pytester: Pytester) -> None:
+        item = pytester.getitem(
+            """
+            import pytest
+
+            @pytest.mark.skipif(lambda item: item.name == "test_func", reason="skip func")
+            def test_func():
+                pass
+        """
+        )
+        skipped = evaluate_skip_marks(item)
+        assert skipped
+        assert skipped.reason == "skip func"
+
     def test_marked_skipif_with_boolean_without_reason(
         self, pytester: Pytester
     ) -> None:

```
