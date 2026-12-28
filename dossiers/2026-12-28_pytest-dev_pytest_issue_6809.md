# GSoC Contribution Dossier: `pytest-dev/pytest` #6809

- **Organization**: Pytest / Python Testing (PSF)
- **Upstream Issue**: [(Flaky) test failure: OSError via PosixPath.glob](https://github.com/pytest-dev/pytest/issues/6809)
- **Prepared Branch**: [`IshaanYK:gsoc/fix-6809-flaky-test-failure-oserror-via-posix`](https://github.com/IshaanYK/pytest/tree/gsoc/fix-6809-flaky-test-failure-oserror-via-posix)
- **Status**: Ready for Review (Tests Passed)
- **1-Click Open Upstream PR**: [Create Pull Request on GitHub](https://github.com/pytest-dev/pytest/compare/main...IshaanYK:gsoc/fix-6809-flaky-test-failure-oserror-via-posix?expand=1)

## Root Cause Analysis
`cleanup_numbered_dir` invoked `root.glob("garbage-*")`, which relies on `pathlib`'s internal wildcard selector calling `entry.is_dir()` on directory entries without catching `OSError`. When a concurrent process or filesystem state causes `entry.is_dir()` or `fnmatch` checks to raise `OSError` (such as `EINVAL` on `pytest-current`), cleanup raised an unhandled error.

## Modified Files
- `src/_pytest/pathlib.py`
- `testing/test_assertrewrite.py`

## Local `pytest` Verification
```text
.............................................................s.......... [ 51%]
..............................s...................................s.     [100%]
137 passed, 3 skipped in 19.19s
```

## Proposed PR Title & Body
**Title:** `Handle OSError during garbage-* glob in cleanup_numbered_dir`

```markdown
Fixes #6809.

`cleanup_numbered_dir` called `root.glob("garbage-*")` without catching `OSError`, which could fail with `OSError: [Errno 22]` (for example when inspecting an entry like `pytest-current` on macOS under parallel execution). Iterating `root.iterdir()` directly with per-entry `OSError` handling skips unreadable or invalid entries without aborting cleanup.

Added a unit test in `testing/test_assertrewrite.py` verifying `cleanup_numbered_dir` tolerates `OSError` when checking entries.
```

## Full Diff
```diff
diff --git a/src/_pytest/pathlib.py b/src/_pytest/pathlib.py
index 23c1b69c0..f2aa1564a 100644
--- a/src/_pytest/pathlib.py
+++ b/src/_pytest/pathlib.py
@@ -493,8 +493,16 @@ def cleanup_numbered_dir(
         return
     for path in cleanup_candidates(root, prefix, keep):
         try_cleanup(path, consider_lock_dead_if_created_before)
-    for path in root.glob("garbage-*"):
-        if ensure_deletable(path, consider_lock_dead_if_created_before):
+    try:
+        entries = list(root.iterdir())
+    except OSError:
+        entries = []
+    for path in entries:
+        try:
+            matched = fnmatch.fnmatch(path.name, "garbage-*") and path.is_dir()
+        except OSError:
+            continue
+        if matched and ensure_deletable(path, consider_lock_dead_if_created_before):
             maybe_delete_a_garbage_dir(path)
 
     cleanup_dead_symlinks(root)
diff --git a/testing/test_assertrewrite.py b/testing/test_assertrewrite.py
index f534d69e1..12ac26c10 100644
--- a/testing/test_assertrewrite.py
+++ b/testing/test_assertrewrite.py
@@ -1130,6 +1130,25 @@ class TestRewriteOnImport:
         )
         assert pytester.runpytest().ret == ExitCode.NO_TESTS_COLLECTED
 
+    def test_cleanup_numbered_dir_iter_oserror(
+        self, tmp_path: Path, monkeypatch: MonkeyPatch
+    ) -> None:
+        from _pytest.pathlib import cleanup_numbered_dir
+
+        garbage_dir = tmp_path / "garbage-test"
+        garbage_dir.mkdir()
+        orig_is_dir = Path.is_dir
+
+        def flaky_is_dir(p: Path) -> bool:
+            if p.name == "pytest-current":
+                raise OSError(errno.EINVAL, "Invalid argument")
+            return orig_is_dir(p)
+
+        tmp_path.joinpath("pytest-current").mkdir()
+        monkeypatch.setattr(Path, "is_dir", flaky_is_dir)
+        cleanup_numbered_dir(tmp_path, "pytest-", 3, 0.0)
+        assert not garbage_dir.exists()
+
     def test_load_resource_via_files_with_rewrite(self, pytester: Pytester) -> None:
         example = pytester.path.joinpath("demo") / "example"
         init = pytester.path.joinpath("demo") / "__init__.py"

```
