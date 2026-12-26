# GSoC Contribution Dossier: `sympy/sympy` #31983

- **Organization**: SymPy (GSoC)
- **Upstream Issue**: [SDM.vstack allows silently changing source matrix, even if source is immutable](https://github.com/sympy/sympy/issues/31983)
- **Prepared Branch**: [`IshaanYK:gsoc/fix-31983-sdm-vstack-allows-silently-changing`](https://github.com/IshaanYK/sympy/tree/gsoc/fix-31983-sdm-vstack-allows-silently-changing)
- **Status**: Ready for Review (Tests Passed)
- **1-Click Open Upstream PR**: [Create Pull Request on GitHub](https://github.com/sympy/sympy/compare/master...IshaanYK:gsoc/fix-31983-sdm-vstack-allows-silently-changing?expand=1)

## Root Cause Analysis
`SDM.vstack` reuses inner row dictionaries from source `DomainMatrix` representations, so mutating an entry in the resulting matrix can mutate the corresponding row dictionary in a source matrix even when the source is an `ImmutableMatrix`.

## Modified Files
- `sympy/matrices/repmatrix.py`
- `sympy/matrices/tests/test_matrixbase.py`

## Local `pytest` Verification
```text
Collected 0 items to run in parallel
.............................s.......................................... [ 32%]
........................................................................ [ 64%]
.....................................................ss.s............s.. [ 97%]
......                                                                   [100%]
217 passed, 5 skipped, 2 deselected in 25.11s
```

## Proposed PR Title & Body
**Title:** `Avoid mutating source matrices when modifying vstack result`

```markdown
Fixes #31983.

Copying `RepMatrix` arguments' internal representations in `RepMatrix.vstack` prevents mutating entries of the stacked result from altering source matrices (including `ImmutableMatrix`).

Added a test in `sympy/matrices/tests/test_matrixbase.py` verifying source matrices are unchanged after modifying `vstack` output.
```

## Full Diff
```diff
diff --git a/sympy/matrices/repmatrix.py b/sympy/matrices/repmatrix.py
index ce2be465f1..f792d6cbf7 100644
--- a/sympy/matrices/repmatrix.py
+++ b/sympy/matrices/repmatrix.py
@@ -286,6 +286,11 @@ def _eval_iter_items(self):
     def copy(self):
         return self._fromrep(self._rep.copy())
 
+    @classmethod
+    def vstack(cls, *args):
+        args = [arg._fromrep(arg._rep.copy()) if isinstance(arg, RepMatrix) else arg for arg in args]
+        return super().vstack(*args)
+
     @property
     def kind(self) -> MatrixKind:
         domain = self._rep.domain
diff --git a/sympy/matrices/tests/test_matrixbase.py b/sympy/matrices/tests/test_matrixbase.py
index 7add34d95d..b1135e2883 100644
--- a/sympy/matrices/tests/test_matrixbase.py
+++ b/sympy/matrices/tests/test_matrixbase.py
@@ -219,6 +219,12 @@ def test_vstack():
     raises(ShapeError, lambda: m.vstack(m, m2))
     assert Matrix.vstack() == Matrix()
 
+    for mat_cls in (Matrix, ImmutableMatrix):
+        B = mat_cls([[3, 4]])
+        M = Matrix.vstack(eye(2), B)
+        M[2, 0] = 100
+        assert B == mat_cls([[3, 4]])
+
 
 def test_has():
     A = Matrix(((x, y), (2, 3)))

```
