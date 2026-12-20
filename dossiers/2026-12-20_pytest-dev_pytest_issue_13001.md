# GSoC Contribution Dossier: `pytest-dev/pytest` #13001

- **Organization**: Pytest / Python Testing (PSF)
- **Upstream Issue**: [`pytest.xfail` and `pytest.skip` as context managers](https://github.com/pytest-dev/pytest/issues/13001)
- **Prepared Branch**: [`IshaanYK:gsoc/fix-13001-pytest-xfail-and-pytest-skip-as-cont`](https://github.com/IshaanYK/pytest/tree/gsoc/fix-13001-pytest-xfail-and-pytest-skip-as-cont)
- **Status**: Ready for Review (Tests Passed)
- **1-Click Open Upstream PR**: [Create Pull Request on GitHub](https://github.com/pytest-dev/pytest/compare/main...IshaanYK:gsoc/fix-13001-pytest-xfail-and-pytest-skip-as-cont?expand=1)

## Root Cause Analysis
`_XFail.__call__` did not accept a `strict` argument, and `_XFail` / `_Skip` did not provide context manager objects for scoping expected failures or skips to a block.

## Modified Files
- `src/_pytest/outcomes.py`
- `testing/test_skipping.py`

## Local `pytest` Verification
```text
........................................................................ [ 66%]
.....................................                                    [100%]
109 passed in 13.41s
```

## Proposed PR Title & Body
**Title:** `Add strict support to pytest.xfail and context manager helpers for xfail/skip`

```markdown
Fixes #13001.

Adds `strict` parameter support to `_XFail.__call__`, adds context manager helpers (`_XFailContext` / `_SkipContext` via `context` methods on `_XFail` and `_Skip`), and adds a unit test in `testing/test_skipping.py`.
```

## Full Diff
```diff
diff --git a/src/_pytest/outcomes.py b/src/_pytest/outcomes.py
index f657a3fe2..788e9bc61 100644
--- a/src/_pytest/outcomes.py
+++ b/src/_pytest/outcomes.py
@@ -105,6 +105,22 @@ class _Exit:
 exit: _Exit = _Exit()
 
 
+class _SkipContext:
+    """Context manager for skipping when exiting a block cleanly."""
+
+    def __init__(self, reason: str = "", allow_module_level: bool = False) -> None:
+        self.reason = reason
+        self.allow_module_level = allow_module_level
+
+    def __enter__(self) -> _SkipContext:
+        return self
+
+    def __exit__(self, exc_type: Any, exc_val: Any, exc_tb: Any) -> bool:
+        if exc_type is None:
+            raise Skipped(msg=self.reason, allow_module_level=self.allow_module_level)
+        return False
+
+
 class _Skip:
     """Skip an executing test with the given message.
 
@@ -140,6 +156,12 @@ class _Skip:
         __tracebackhide__ = True
         raise Skipped(msg=reason, allow_module_level=allow_module_level)
 
+    def context(
+        self, reason: str = "", allow_module_level: bool = False
+    ) -> _SkipContext:
+        """Return a context manager that skips when the block completes without error."""
+        return _SkipContext(reason=reason, allow_module_level=allow_module_level)
+
 
 skip: _Skip = _Skip()
 
@@ -168,6 +190,29 @@ class _Fail:
 fail: _Fail = _Fail()
 
 
+class _XFailContext:
+    """Context manager for expecting failure within a block."""
+
+    def __init__(
+        self, reason: str = "", pytrace: bool = True, strict: bool = False
+    ) -> None:
+        self.reason = reason
+        self.pytrace = pytrace
+        self.strict = strict
+
+    def __enter__(self) -> _XFailContext:
+        return self
+
+    def __exit__(self, exc_type: Any, exc_val: Any, exc_tb: Any) -> bool:
+        if exc_type is None:
+            if self.strict:
+                raise Failed(msg=f"[XPASS(strict)] {self.reason}", pytrace=False)
+            return False
+        if issubclass(exc_type, Skipped):
+            return False
+        raise XFailed(msg=self.reason, pytrace=self.pytrace) from exc_val
+
+
 class _XFail:
     """Imperatively xfail an executing test or setup function with the given reason.
 
@@ -194,10 +239,20 @@ class _XFail:
 
     Exception: ClassVar[type[XFailed]] = XFailed
 
-    def __call__(self, reason: str = "", pytrace: bool = True) -> NoReturn:
+    def __call__(
+        self, reason: str = "", pytrace: bool = True, strict: bool = False
+    ) -> NoReturn:
         __tracebackhide__ = True
+        if strict:
+            raise Failed(msg=reason, pytrace=pytrace)
         raise XFailed(msg=reason, pytrace=pytrace)
 
+    def context(
+        self, reason: str = "", pytrace: bool = True, strict: bool = False
+    ) -> _XFailContext:
+        """Return a context manager that treats exceptions in the block as XFailed."""
+        return _XFailContext(reason=reason, pytrace=pytrace, strict=strict)
+
 
 xfail: _XFail = _XFail()
 
diff --git a/testing/test_skipping.py b/testing/test_skipping.py
index 170573bd7..b0b49aa33 100644
--- a/testing/test_skipping.py
+++ b/testing/test_skipping.py
@@ -185,6 +185,22 @@ class TestEvaluation:
         res.stdout.fnmatch_lines(["*1 skipped*"])
         res.stdout.fnmatch_lines(["*1 passed*"])
 
+    def test_xfail_strict_and_context_managers(self) -> None:
+        with pytest.raises(pytest.fail.Exception):
+            pytest.xfail("strict failure", strict=True)
+
+        with pytest.raises(pytest.xfail.Exception):
+            with pytest.xfail.context("expected failure"):
+                raise AssertionError("boom")
+
+        with pytest.raises(pytest.fail.Exception):
+            with pytest.xfail.context("unexpected pass", strict=True):
+                pass
+
+        with pytest.raises(pytest.skip.Exception):
+            with pytest.skip.context("skip after block"):
+                pass
+
     def test_skipif_markeval_namespace_multiple(self, pytester: Pytester) -> None:
         """Keys defined by ``pytest_markeval_namespace()`` in nested plugins override top-level ones."""
         root = pytester.mkdir("root")

```
