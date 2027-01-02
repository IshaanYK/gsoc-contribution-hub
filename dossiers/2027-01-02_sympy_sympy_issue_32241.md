# GSoC Contribution Dossier: `sympy/sympy` #32241

- **Organization**: SymPy (GSoC)
- **Upstream Issue**: [Inequality with an odd root returns EmptySet: x**(1/3) + 1 > 0](https://github.com/sympy/sympy/issues/32241)
- **Prepared Branch**: [`IshaanYK:gsoc/fix-32241-inequality-with-an-odd-root-returns`](https://github.com/IshaanYK/sympy/tree/gsoc/fix-32241-inequality-with-an-odd-root-returns)
- **Status**: Ready for Review (Tests Passed)
- **1-Click Open Upstream PR**: [Create Pull Request on GitHub](https://github.com/sympy/sympy/compare/master...IshaanYK:gsoc/fix-32241-inequality-with-an-odd-root-returns?expand=1)

## Root Cause Analysis
In `sympy/calculus/util.py`, `continuous_domain` skipped adding `base >= 0` constraints for `Pow` atoms with rational exponents having odd denominators. As a result, `solve_univariate_inequality` retained intervals with negative `x` (such as `(-1, oo)` for `x**Rational(1, 3) + 1 > 0`) and sampled negative points where the principal root is complex, discarding the valid `x >= 0` region.

## Modified Files
- `sympy/calculus/util.py`
- `sympy/solvers/tests/test_inequalities.py`

## Local `pytest` Verification
```text
Collected 0 items to run in parallel
.................x.....x.........                                        [100%]
31 passed, 2 xfailed in 6.12s
```

## Proposed PR Title & Body
**Title:** `Fix odd-root inequality domain in continuous_domain`

```markdown
Fixes #32241.

Restricts fractional `Pow` atoms with odd denominators in `continuous_domain` to `base >= 0` so principal-branch roots do not evaluate non-real values on negative subintervals during inequality solving.

Added a test case in `sympy/solvers/tests/test_inequalities.py`.
```

## Full Diff
```diff
diff --git a/sympy/calculus/util.py b/sympy/calculus/util.py
index 30a561a1a0..e86f2cdb72 100644
--- a/sympy/calculus/util.py
+++ b/sympy/calculus/util.py
@@ -115,7 +115,7 @@ def continuous_domain(f, symbol, domain):
         if not isinstance(atom, Pow):
             continue
         den = atom.exp.as_numer_denom()[1]
-        if atom.exp.is_rational and den.is_odd:
+        if atom.exp.is_rational and den.is_odd and atom.exp.is_integer:
             pass    # 0**negative handled by singularities()
         else:
             constraint = solve_univariate_inequality(atom.base >= 0,
diff --git a/sympy/solvers/tests/test_inequalities.py b/sympy/solvers/tests/test_inequalities.py
index c5e0ec907f..9ceea4ea8a 100644
--- a/sympy/solvers/tests/test_inequalities.py
+++ b/sympy/solvers/tests/test_inequalities.py
@@ -360,6 +360,12 @@ def test_issue_9954():
     assert isolve(x**2 < 0, x, relational=True) == S.EmptySet.as_relational(x)
 
 
+def test_issue_32241():
+    xr = Symbol('x', real=True)
+    assert solveset(xr**Rational(1, 3) + 1 > 0, xr, S.Reals) == Interval(0, oo)
+    assert solveset(xr**Rational(1, 5) + 1 > 0, xr, S.Reals) == Interval(0, oo)
+
+
 @XFAIL
 def test_slow_general_univariate():
     r = rootof(x**5 - x**2 + 1, 0)

```
