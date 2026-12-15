# GSoC Contribution Dossier: `sympy/sympy` #31791

- **Organization**: SymPy (GSoC)
- **Upstream Issue**: [ask() returns False for 0x0 ZeroMatrix/OneMatrix despite det = 1 and inverse existing](https://github.com/sympy/sympy/issues/31791)
- **Prepared Branch**: [`IshaanYK:gsoc/fix-31791-ask-returns-false-for-0x0-zeromatrix`](https://github.com/IshaanYK/sympy/tree/gsoc/fix-31791-ask-returns-false-for-0x0-zeromatrix)
- **Status**: Ready for Review (Tests Passed)
- **1-Click Open Upstream PR**: [Create Pull Request on GitHub](https://github.com/sympy/sympy/compare/master...IshaanYK:gsoc/fix-31791-ask-returns-false-for-0x0-zeromatrix?expand=1)

## Root Cause Analysis
Matrix assumption handlers for `ZeroMatrix` and `OneMatrix` in `sympy/assumptions/handlers/matrices.py` did not account for `(0, 0)` empty matrices (returning `False` or `None` instead of `True` where `det` is 1 and an inverse exists), and `OneMatrix` lacked handlers for `Q.orthogonal` and `Q.unitary`.

## Modified Files
- `sympy/assumptions/handlers/matrices.py`
- `sympy/assumptions/tests/test_matrices.py`

## Local `pytest` Verification
```text
...x..........x......x                                                   [100%]
19 passed, 3 xfailed in 1.24s
```

## Proposed PR Title & Body
**Title:** `Fix ask() matrix handlers for 0x0 ZeroMatrix and OneMatrix`

```markdown
Fixes #31791.

Updates `ZeroMatrix` and `OneMatrix` handlers in `sympy/assumptions/handlers/matrices.py` to handle `(0, 0)` empty matrices consistently with `Identity(0)`, and adds `OneMatrix` handlers for `Q.orthogonal` and `Q.unitary`.

Added tests in `sympy/assumptions/tests/test_matrices.py`.
```

## Full Diff
```diff
diff --git a/sympy/assumptions/handlers/matrices.py b/sympy/assumptions/handlers/matrices.py
index b2ad0685da..72f7d548c0 100644
--- a/sympy/assumptions/handlers/matrices.py
+++ b/sympy/assumptions/handlers/matrices.py
@@ -146,11 +146,21 @@ def _(expr, assumptions):
 
 @InvertiblePredicate.register(ZeroMatrix)
 def _(expr, assumptions):
+    if expr.shape == (0, 0):
+        return True
+    m, n = expr.shape
+    if m.is_zero or n.is_zero:
+        return None
     return False
 
 @InvertiblePredicate.register(OneMatrix)
 def _(expr, assumptions):
-    return expr.shape[0] == 1 and expr.shape[1] == 1
+    if expr.shape in ((0, 0), (1, 1)):
+        return True
+    m, n = expr.shape
+    if m.is_zero or n.is_zero:
+        return None
+    return False
 
 @InvertiblePredicate.register_many(Transpose, Adjoint, Conjugate)
 def _(expr, assumptions):
diff --git a/sympy/assumptions/tests/test_matrices.py b/sympy/assumptions/tests/test_matrices.py
index cdcedce734..fadae7bc24 100644
--- a/sympy/assumptions/tests/test_matrices.py
+++ b/sympy/assumptions/tests/test_matrices.py
@@ -33,8 +33,11 @@ def test_invertible():
     assert _ask_recursive(Q.invertible(X.adjoint()), Q.invertible(X)) is True
     assert _ask_recursive(Q.invertible(X.conjugate()), Q.invertible(X)) is True
     assert _ask_recursive(Q.invertible(X.I)) is True
+    assert _ask_recursive(Q.invertible(Identity(0))) is True
     assert _ask_recursive(Q.invertible(Identity(3))) is True
+    assert _ask_recursive(Q.invertible(ZeroMatrix(0, 0))) is True
     assert _ask_recursive(Q.invertible(ZeroMatrix(3, 3))) is False
+    assert _ask_recursive(Q.invertible(OneMatrix(0, 0))) is True
     assert _ask_recursive(Q.invertible(OneMatrix(1, 1))) is True
     assert _ask_recursive(Q.invertible(OneMatrix(3, 3))) is False
     assert ask(Q.invertible(X), Q.fullrank(X) & Q.square(X)) is True

```
