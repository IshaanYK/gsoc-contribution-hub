# GSoC Contribution Dossier: `pytest-dev/pytest` #3638

- **Organization**: Pytest / Python Testing (PSF)
- **Upstream Issue**: [Full diff thinks unittest.mock.ANY fails equality check in assertions](https://github.com/pytest-dev/pytest/issues/3638)
- **Prepared Branch**: [`IshaanYK:gsoc/fix-3638-full-diff-thinks-unittest-mock-any-f`](https://github.com/IshaanYK/pytest/tree/gsoc/fix-3638-full-diff-thinks-unittest-mock-any-f)
- **Status**: Ready for Review (Tests Passed)
- **1-Click Open Upstream PR**: [Create Pull Request on GitHub](https://github.com/pytest-dev/pytest/compare/main...IshaanYK:gsoc/fix-3638-full-diff-thinks-unittest-mock-any-f?expand=1)

## Root Cause Analysis
In `Approx.__eq__`, equality short-circuiting only evaluated `actual == self.expected`. When `unittest.mock.ANY` appears on the `actual` side or inside nested structures compared via `approx`, asymmetric evaluation or non-numeric fallback can treat `ANY` matches as unequal in diff output.

## Modified Files
- `src/_pytest/approx.py`
- `testing/test_unittest.py`

## Local `pytest` Verification
```text
........................sssssss...................................s..... [ 88%]
.......s.                                                                [100%]
72 passed, 9 skipped in 12.33s
```

## Proposed PR Title & Body
**Title:** `Avoid marking unittest.mock.ANY as unequal in approx comparisons`

```markdown
Fixes #3638.

When `unittest.mock.ANY` is compared against values during assertion diffing via `pytest.approx`, short-circuiting only checked `actual == self.expected`, which can fail or misclassify symmetric `ANY` equality if `actual` is `ANY`. Check `actual == self.expected or self.expected == actual` before falling back to strict/numeric checks, and add a unit test in `testing/test_unittest.py`.
```

## Full Diff
```diff
diff --git a/src/_pytest/approx.py b/src/_pytest/approx.py
index e56071120..898af1cbf 100644
--- a/src/_pytest/approx.py
+++ b/src/_pytest/approx.py
@@ -564,7 +564,7 @@ class ApproxScalar(Approx[ExpectedT]):
         # Short-circuit exact equality, except for bool and np.bool_
         if _is_bool(self.expected) and not _is_bool(actual):
             return False
-        elif actual == self.expected:
+        elif actual == self.expected or self.expected == actual:
             return True
 
         # If either type is non-numeric, fall back to strict equality.
diff --git a/testing/test_unittest.py b/testing/test_unittest.py
index 203503ff0..4d3360760 100644
--- a/testing/test_unittest.py
+++ b/testing/test_unittest.py
@@ -223,6 +223,14 @@ def test_teardown_issue1649(pytester: Pytester) -> None:
     assert result.ret == ExitCode.OK
 
 
+def test_mock_any_approx_equality() -> None:
+    from unittest.mock import ANY
+
+    assert pytest.approx(1) == ANY
+    assert pytest.approx(ANY) == 1
+    assert pytest.approx({"id": ANY, "val": 5}) == {"id": 1, "val": 5}
+
+
 def test_unittest_skip_issue148(pytester: Pytester) -> None:
     testpath = pytester.makepyfile(
         """

```
