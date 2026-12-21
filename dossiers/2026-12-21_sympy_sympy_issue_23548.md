# GSoC Contribution Dossier: `sympy/sympy` #23548

- **Organization**: SymPy (GSoC)
- **Upstream Issue**: [Infinite recursion rewriting bessel functions](https://github.com/sympy/sympy/issues/23548)
- **Prepared Branch**: [`IshaanYK:gsoc/fix-23548-infinite-recursion-rewriting-bessel`](https://github.com/IshaanYK/sympy/tree/gsoc/fix-23548-infinite-recursion-rewriting-bessel)
- **Status**: Ready for Review (Tests Passed)
- **1-Click Open Upstream PR**: [Create Pull Request on GitHub](https://github.com/sympy/sympy/compare/master...IshaanYK:gsoc/fix-23548-infinite-recursion-rewriting-bessel?expand=1)

## Root Cause Analysis
`besseli._eval_rewrite_as_bessely` previously delegated to `_eval_rewrite_as_besselj` followed by `.rewrite(bessely)`. For integer orders such as `besseli(1, 2)`, `besselj` can evaluate back to `besseli` and cause infinite recursion, while for symbolic orders with unknown integer assumption it can return an expression containing `besselj`.

## Modified Files
- `sympy/functions/special/bessel.py`
- `sympy/functions/special/tests/test_bessel.py`

## Local `pytest` Verification
```text
Collected 0 items to run in parallel
...............................                                          [100%]
31 passed, 1 deselected in 23.99s
```

## Proposed PR Title & Body
**Title:** `Fix infinite recursion when rewriting besseli in terms of bessely`

```markdown
Fixes #23548.

Rewriting `besseli(nu, z)` in terms of `bessely` previously called `_eval_rewrite_as_besselj` and then `.rewrite(bessely)`, which could re-evaluate back to `besseli` (e.g. for integer order) and trigger a `RecursionError`, or leave `besselj` unevaluated when `nu.is_integer` is `None`. Inline the `bessely` rewrite directly when `nu.is_integer is False`, and add a test in `sympy/functions/special/tests/test_bessel.py`.
```

## Full Diff
```diff
diff --git a/sympy/functions/special/bessel.py b/sympy/functions/special/bessel.py
index a00b9fc764..5b12499c80 100644
--- a/sympy/functions/special/bessel.py
+++ b/sympy/functions/special/bessel.py
@@ -526,9 +526,10 @@ def _eval_rewrite_as_besselj(self, nu, z, **kwargs):
         return exp(-I*pi*nu/2)*besselj(nu, polar_lift(I)*z)
 
     def _eval_rewrite_as_bessely(self, nu, z, **kwargs):
-        aj = self._eval_rewrite_as_besselj(*self.args)
-        if aj:
-            return aj.rewrite(bessely)
+        if nu.is_integer is False:
+            return (-cot(pi*nu)*bessely(nu, z*polar_lift(I))
+                    + csc(pi*nu)*bessely(-nu, z*polar_lift(I))
+                    )*exp(-I*pi*nu/2)
 
     def _eval_rewrite_as_jn(self, nu, z, **kwargs):
         return self._eval_rewrite_as_besselj(*self.args).rewrite(jn)
diff --git a/sympy/functions/special/tests/test_bessel.py b/sympy/functions/special/tests/test_bessel.py
index 47fb625bd7..9a6202ecaf 100644
--- a/sympy/functions/special/tests/test_bessel.py
+++ b/sympy/functions/special/tests/test_bessel.py
@@ -10,7 +10,7 @@
 from sympy.functions.elementary.exponential import (exp, exp_polar, log)
 from sympy.functions.elementary.hyperbolic import (cosh, sinh)
 from sympy.functions.elementary.miscellaneous import sqrt
-from sympy.functions.elementary.trigonometric import (cos, sin)
+from sympy.functions.elementary.trigonometric import (cos, cot, csc, sin)
 from sympy.functions.special.bessel import (besseli, besselj, besselk, bessely, hankel1, hankel2, hn1, hn2, jn, jn_zeros, yn)
 from sympy.functions.special.gamma_functions import (gamma, uppergamma)
 from sympy.functions.special.hyper import hyper
@@ -211,6 +211,16 @@ def test_besselk_frac_order_series():
     assert besselk(-S(7)/6, x).series(x) == besselk(S(7)/6, x).series(x)
 
 
+def test_besseli_rewrite_bessely():
+    assert besseli(1, 2).rewrite(bessely) == besseli(1, 2)
+    assert besseli(x, z).rewrite(bessely) == besseli(x, z)
+    nu = Symbol('nu', integer=False)
+    assert besseli(nu, z).rewrite(bessely) == (
+        -cot(pi*nu)*bessely(nu, z*polar_lift(I))
+        + csc(pi*nu)*bessely(-nu, z*polar_lift(I))
+    )*exp(-I*pi*nu/2)
+
+
 def test_diff():
     assert besselj(n, z).diff(z) == besselj(n - 1, z)/2 - besselj(n + 1, z)/2
     assert bessely(n, z).diff(z) == bessely(n - 1, z)/2 - bessely(n + 1, z)/2

```
