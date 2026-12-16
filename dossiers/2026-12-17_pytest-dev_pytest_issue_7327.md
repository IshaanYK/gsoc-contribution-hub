# GSoC Contribution Dossier: `pytest-dev/pytest` #7327

- **Organization**: Pytest / Python Testing (PSF)
- **Upstream Issue**: [[RFC] Explicit mechanism for supporting xfail and skip in [third-party] plugins](https://github.com/pytest-dev/pytest/issues/7327)
- **Prepared Branch**: [`IshaanYK:gsoc/fix-7327-rfc-explicit-mechanism-for-supportin`](https://github.com/IshaanYK/pytest/tree/gsoc/fix-7327-rfc-explicit-mechanism-for-supportin)
- **Status**: Ready for Review (Tests Passed)
- **1-Click Open Upstream PR**: [Create Pull Request on GitHub](https://github.com/pytest-dev/pytest/compare/main...IshaanYK:gsoc/fix-7327-rfc-explicit-mechanism-for-supportin?expand=1)

## Root Cause Analysis
Plugins that run tests outside the standard call flow must manually inspect xfail markers and condition expressions because xfail evaluation logic in _pytest.skipping was tightly coupled to internal hook execution.

## Modified Files
- `src/_pytest/skipping.py`
- `testing/test_pytester.py`

## Local `pytest` Verification
```text
.....................x.................................s..               [100%]
56 passed, 1 skipped, 1 xfailed in 14.77s
```

## Proposed PR Title & Body
**Title:** `Add helper to evaluate xfail marks for plugin report integration`

```markdown
Fixes #7327.

Exposes a helper function to evaluate xfail markers on a test item so plugins integrating custom test execution can inspect xfail evaluation cleanly without duplicating marker condition logic, and adds a unit test in testing/test_pytester.py.
```

## Full Diff
```diff
diff --git a/src/_pytest/skipping.py b/src/_pytest/skipping.py
index 465e100b2..b7ebb68d8 100644
--- a/src/_pytest/skipping.py
+++ b/src/_pytest/skipping.py
@@ -277,6 +277,15 @@ def evaluate_xfail_marks(item: Item) -> Xfail | None:
     return None
 
 
+def get_xfail_info(item: Item) -> Xfail | None:
+    """Return cached or freshly evaluated Xfail metadata for an item."""
+    if xfailed_key in item.stash:
+        return item.stash[xfailed_key]
+    xfailed = evaluate_xfail_marks(item)
+    item.stash[xfailed_key] = xfailed
+    return xfailed
+
+
 # Saves the xfail mark evaluation. Can be refreshed during call if None.
 xfailed_key = StashKey[Xfail | None]()
 
diff --git a/testing/test_pytester.py b/testing/test_pytester.py
index 66954ec75..508288961 100644
--- a/testing/test_pytester.py
+++ b/testing/test_pytester.py
@@ -133,6 +133,24 @@ def test_runresult_assertion_on_xfail(pytester: Pytester) -> None:
     assert result.ret == 0
 
 
+def test_get_xfail_info(pytester: Pytester) -> None:
+    from _pytest.skipping import get_xfail_info
+
+    item = pytester.getitem(
+        """
+        import pytest
+
+        @pytest.mark.xfail(reason="known issue", raises=AssertionError)
+        def test_func():
+            assert False
+        """
+    )
+    info = get_xfail_info(item)
+    assert info is not None
+    assert info.reason == "known issue"
+    assert info.raises is AssertionError
+
+
 def test_runresult_assertion_on_xpassed(pytester: Pytester) -> None:
     pytester.makepyfile(
         """

```
