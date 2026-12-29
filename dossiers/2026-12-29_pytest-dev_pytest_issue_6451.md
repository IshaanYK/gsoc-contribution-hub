# GSoC Contribution Dossier: `pytest-dev/pytest` #6451

- **Organization**: Pytest / Python Testing (PSF)
- **Upstream Issue**: [[docs] The difference between `--pyargs pkg.testing` vs. `testpaths = pkg/testing/`](https://github.com/pytest-dev/pytest/issues/6451)
- **Prepared Branch**: [`IshaanYK:gsoc/fix-6451-docs-the-difference-between-pyargs-p`](https://github.com/IshaanYK/pytest/tree/gsoc/fix-6451-docs-the-difference-between-pyargs-p)
- **Status**: Ready for Review (Tests Passed)
- **1-Click Open Upstream PR**: [Create Pull Request on GitHub](https://github.com/pytest-dev/pytest/compare/main...IshaanYK:gsoc/fix-6451-docs-the-difference-between-pyargs-p?expand=1)

## Root Cause Analysis
Users lack clear documentation distinguishing `--pyargs` (which resolves CLI arguments as importable Python package/module names to filesystem paths) from `testpaths` (which specifies default filesystem directories searched when no CLI positional arguments are passed), as well as how both behave when combined.

## Modified Files
- `src/_pytest/main.py`
- `testing/test_config.py`

## Local `pytest` Verification
```text
.............................................ss......................... [ 22%]
........................................x............................... [ 45%]
s....................................................................... [ 67%]
........................................................................ [ 90%]
...............................                                          [100%]
315 passed, 3 skipped, 1 xfailed in 13.55s
```

## Proposed PR Title & Body
**Title:** `Clarify --pyargs vs testpaths in config and collection help`

```markdown
Updates collection option and config help strings to clarify how `--pyargs` differs from `testpaths` and how they behave together. Adds a unit test in `testing/test_config.py`.

Fixes #6451.
```

## Full Diff
```diff
diff --git a/src/_pytest/main.py b/src/_pytest/main.py
index 2d40b1fe3..9f39adbff 100644
--- a/src/_pytest/main.py
+++ b/src/_pytest/main.py
@@ -160,7 +160,7 @@ def pytest_addoption(parser: Parser) -> None:
     group.addoption(
         "--pyargs",
         action="store_true",
-        help="Try to interpret all arguments as Python packages",
+        help="Try to interpret CLI arguments as Python packages/modules rather than filesystem paths",
     )
     group.addoption(
         "--ignore",
@@ -243,8 +243,8 @@ def pytest_addoption(parser: Parser) -> None:
     )
     parser.addini(
         "testpaths",
-        "Directories to search for tests when no files or directories are given on the "
-        "command line",
+        "Filesystem directories to search when no positional arguments are passed on the CLI "
+        "(ignored when explicit arguments or --pyargs targets are given)",
         type="args",
         default=[],
     )
diff --git a/testing/test_config.py b/testing/test_config.py
index 94e084b45..56197e4dc 100644
--- a/testing/test_config.py
+++ b/testing/test_config.py
@@ -2164,6 +2164,32 @@ def test_disable_plugin_autoload(
     assert "__spec__" not in PseudoPlugin.attrs_used
 
 
+def test_pyargs_and_testpaths_combined(pytester: Pytester, tmp_path: Path) -> None:
+    """Verify `--pyargs` resolves package targets while `testpaths` applies when no CLI args are given."""
+    pytester.syspathinsert(tmp_path)
+    pkg = tmp_path / "pkg"
+    sub = pkg / "testing"
+    sub.mkdir(parents=True)
+    (pkg / "__init__.py").touch()
+    (sub / "__init__.py").touch()
+    (sub / "test_pkg.py").write_text("def test_from_pyargs(): pass", encoding="utf-8")
+
+    pytester.makeini(
+        """
+        [pytest]
+        testpaths = tests
+        """
+    )
+    tests_dir = pytester.mkdir("tests")
+    (tests_dir / "test_local.py").write_text("def test_from_testpaths(): pass", encoding="utf-8")
+
+    res_pyargs = pytester.runpytest("--pyargs", "pkg.testing", "-v")
+    res_pyargs.stdout.fnmatch_lines(["*test_from_pyargs*", "*1 passed*"])
+
+    res_default = pytester.runpytest("-v")
+    res_default.stdout.fnmatch_lines(["*test_from_testpaths*", "*1 passed*"])
+
+
 def test_plugin_loading_order(pytester: Pytester) -> None:
     """Test order of plugin loading with `-p`."""
     p1 = pytester.makepyfile(

```
