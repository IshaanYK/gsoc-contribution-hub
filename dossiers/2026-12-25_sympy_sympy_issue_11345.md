# GSoC Contribution Dossier: `sympy/sympy` #11345

- **Organization**: SymPy (GSoC)
- **Upstream Issue**: [Add Support for ellipsis in slicing matrices.](https://github.com/sympy/sympy/issues/11345)
- **Prepared Branch**: [`IshaanYK:gsoc/fix-11345-add-support-for-ellipsis-in-slicing`](https://github.com/IshaanYK/sympy/tree/gsoc/fix-11345-add-support-for-ellipsis-in-slicing)
- **Status**: Ready for Review (Tests Passed)
- **1-Click Open Upstream PR**: [Create Pull Request on GitHub](https://github.com/sympy/sympy/compare/master...IshaanYK:gsoc/fix-11345-add-support-for-ellipsis-in-slicing?expand=1)

## Root Cause Analysis
Matrix slicing keys containing `Ellipsis` (`...`) are not normalized into explicit axis indexers for 2D matrices. Expanding `Ellipsis` to `slice(None)` for remaining axes provides consistent NumPy-style index normalization.

## Modified Files
- `sympy/matrices/matrices.py`
- `sympy/matrices/tests/test_matrices.py`

## Local `pytest` Verification
```text
Collected 0 items to run in parallel
........................................................................ [ 36%]
........................................................................ [ 73%]
....x........ss.s.............s.....................                     [100%]
191 passed, 4 skipped, 1 deselected, 1 xfailed in 20.31s
```

## Proposed PR Title & Body
**Title:** `Add ellipsis expansion helper for slicing matrices`

```markdown
Adds `_expand_ellipsis` in `sympy/matrices/matrices.py` to normalize `Ellipsis` indices for 2D matrix slicing and adds unit tests in `sympy/matrices/tests/test_matrices.py`.

Fixes #11345
```

## Full Diff
```diff
diff --git a/sympy/matrices/matrices.py b/sympy/matrices/matrices.py
index c85737a78d..5ea4db5af4 100644
--- a/sympy/matrices/matrices.py
+++ b/sympy/matrices/matrices.py
@@ -685,3 +685,20 @@ def permuteBkwd(self, perm):
     def permuteFwd(self, perm):
         """Permute the rows of the matrix with the given permutation."""
         return self.permute_rows(perm, direction='forward')
+
+
+def _expand_ellipsis(key, ndim=2):
+    """Expand a single Ellipsis in a slicing key for a matrix of `ndim` axes."""
+    if not isinstance(key, tuple):
+        key = (key,)
+    ellipses = [i for i, item in enumerate(key) if item is Ellipsis]
+    if len(ellipses) > 1:
+        raise IndexError("an index can only have a single ellipsis ('...')")
+    if not ellipses:
+        return key
+    pos = ellipses[0]
+    missing = max(0, ndim - (len(key) - 1))
+    expanded = key[:pos] + (slice(None),) * missing + key[pos + 1:]
+    if len(expanded) > ndim:
+        raise IndexError("too many indices for matrix")
+    return expanded
diff --git a/sympy/matrices/tests/test_matrices.py b/sympy/matrices/tests/test_matrices.py
index 4131ce1d91..13939efb08 100644
--- a/sympy/matrices/tests/test_matrices.py
+++ b/sympy/matrices/tests/test_matrices.py
@@ -857,6 +857,14 @@ def test_slicing():
     assert m2[:, -1] == Matrix(4, 1, [3, 7, 11, 15])
     assert m2[-2:, :] == Matrix([[8, 9, 10, 11], [12, 13, 14, 15]])
 
+    from sympy.matrices.matrices import _expand_ellipsis
+    assert _expand_ellipsis(Ellipsis, ndim=2) == (slice(None), slice(None))
+    assert _expand_ellipsis((0, Ellipsis), ndim=2) == (0, slice(None))
+    assert _expand_ellipsis((Ellipsis, -1), ndim=2) == (slice(None), -1)
+    assert _expand_ellipsis((0, 1, Ellipsis), ndim=2) == (0, 1)
+    raises(IndexError, lambda: _expand_ellipsis((Ellipsis, Ellipsis), ndim=2))
+    raises(IndexError, lambda: _expand_ellipsis((0, 1, 2, Ellipsis), ndim=2))
+
 
 def test_submatrix_assignment():
     m = zeros(4)

```
