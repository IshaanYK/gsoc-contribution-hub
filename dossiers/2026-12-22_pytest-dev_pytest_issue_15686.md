# GSoC Contribution Dossier: `pytest-dev/pytest` #15686

- **Organization**: Pytest / Python Testing (PSF)
- **Upstream Issue**: [_rm_rf_lock_last skips on_rm_rf_error for top-level files](https://github.com/pytest-dev/pytest/issues/15686)
- **Prepared Branch**: [`IshaanYK:gsoc/fix-15686-rm-rf-lock-last-skips-on-rm-rf-error`](https://github.com/IshaanYK/pytest/tree/gsoc/fix-15686-rm-rf-lock-last-skips-on-rm-rf-error)
- **Status**: Ready for Review (Tests Passed)
- **1-Click Open Upstream PR**: [Create Pull Request on GitHub](https://github.com/pytest-dev/pytest/compare/main...IshaanYK:gsoc/fix-15686-rm-rf-lock-last-skips-on-rm-rf-error?expand=1)

## Root Cause Analysis
In `_rm_rf_lock_last()`, non-directory entries inside the target directory called `os.unlink(entry.path)` directly instead of using `on_rm_rf_error()` on `PermissionError`. On platforms such as Windows where unlinking a read-only file raises `PermissionError`, the error was not retried with `_chmod_rwx()`, causing cleanup of the directory to fail on the first pass.

## Modified Files
- `src/_pytest/pathlib.py`
- `testing/test_tmpdir.py`

## Local `pytest` Verification
```text
...........s...................s..ss.....ss..sss........................ [ 91%]
....s..                                                                  [100%]
69 passed, 10 skipped in 8.25s
```

## Proposed PR Title & Body
**Title:** `Retry read-only top-level files via on_rm_rf_error in _rm_rf_lock_last`

```markdown
Fixes #15686.

`_rm_rf_lock_last()` previously called `os.unlink(entry.path)` directly for non-directory entries while keeping `.lock` until last, skipping read-only permission handling for top-level files (especially on Windows). This retries `os.unlink(entry.path)` through `on_rm_rf_error()` on `PermissionError` and adds a unit test in `testing/test_tmpdir.py`.
```

## Full Diff
```diff
diff --git a/src/_pytest/pathlib.py b/src/_pytest/pathlib.py
index 4f1940256..5481d1cdf 100644
--- a/src/_pytest/pathlib.py
+++ b/src/_pytest/pathlib.py
@@ -339,7 +339,10 @@ def _rm_rf_lock_last(path: Path) -> None:
         if entry.is_dir(follow_symlinks=False):
             rm_rf(Path(entry.path), start_path=path)
         else:
-            os.unlink(entry.path)
+            try:
+                os.unlink(entry.path)
+            except PermissionError as exc:
+                on_rm_rf_error(os.unlink, entry.path, exc, start_path=path)
     os.unlink(lock)
     os.rmdir(path)
 
diff --git a/testing/test_tmpdir.py b/testing/test_tmpdir.py
index 1670e4242..481914e09 100644
--- a/testing/test_tmpdir.py
+++ b/testing/test_tmpdir.py
@@ -39,6 +39,28 @@ def test_tmp_path_fixture(pytester: Pytester) -> None:
     results.stdout.fnmatch_lines(["*1 passed*"])
 
 
+def test_maybe_delete_numbered_dir_readonly_top_level_file(
+    tmp_path: Path, monkeypatch: MonkeyPatch
+) -> None:
+    numbered_dir = tmp_path / "pytest-0"
+    numbered_dir.mkdir()
+    readonly_file = numbered_dir / "readonly.txt"
+    readonly_file.write_text("data", encoding="utf-8")
+    readonly_file.chmod(stat.S_IRUSR)
+
+    orig_unlink = os.unlink
+
+    def unlink_readonly_as_perm_error(p, *args, **kwargs):
+        if os.path.exists(p) and not (os.stat(p).st_mode & stat.S_IWUSR):
+            raise PermissionError(13, "Access is denied", str(p))
+        return orig_unlink(p, *args, **kwargs)
+
+    monkeypatch.setattr(os, "unlink", unlink_readonly_as_perm_error)
+    maybe_delete_a_numbered_dir(numbered_dir)
+    assert not numbered_dir.exists()
+    assert not any(p.name.startswith("garbage-") for p in tmp_path.iterdir())
+
+
 @dataclasses.dataclass
 class FakeConfig:
     basetemp: str | Path

```
