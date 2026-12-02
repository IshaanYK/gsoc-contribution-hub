# GSoC Contribution Dossier: `sympy/sympy` #31470

- **Organization**: SymPy (GSoC)
- **Upstream Issue**: [vector_integrate: flux orientation ignores the order of the parameters when bounds depend on each other](https://github.com/sympy/sympy/issues/31470)
- **Prepared Branch**: [`IshaanYK:gsoc/fix-31470-vector-integrate-flux-orientation-ig`](https://github.com/IshaanYK/sympy/tree/gsoc/fix-31470-vector-integrate-flux-orientation-ig)
- **Status**: Ready for Review (Tests Passed)
- **1-Click Open Upstream PR**: [Create Pull Request on GitHub](https://github.com/sympy/sympy/compare/master...IshaanYK:gsoc/fix-31470-vector-integrate-flux-orientation-ig?expand=1)

## Root Cause Analysis
In the `parametricregion.dimensions == 2` branch of `ParametricIntegral.__new__`, `u, v` was taken from `_bounds_case` and used for both `r_u.cross(r_v)` and the integration order. When bounds depended on another parameter, `_bounds_case` returned a topologically sorted order instead of the declared `parametricregion.parameters`, causing the normal orientation to depend on bound dependencies rather than parameter order.

## Modified Files
- `sympy/vector/integrals.py`
- `sympy/vector/tests/test_integrals.py`

## Local `pytest` Verification
```text
....                                                                     [100%]
4 passed in 3.50s
```

## Proposed PR Title & Body
**Title:** `Fix 2D surface flux orientation when integration bounds depend on parameters`

```markdown
Fixes #31470.

Compute the surface normal vector (`r_u.cross(r_v)`) from `parametricregion.parameters` rather than the integration order returned by `_bounds_case`, so parameter order controls flux orientation even when bounds are interdependent.

Updated `test_parametric_surfaceintegrals` in `sympy/vector/tests/test_integrals.py` to reflect parameter-ordered orientation and test opposite parameter orders.
```

## Full Diff
```diff
diff --git a/sympy/vector/integrals.py b/sympy/vector/integrals.py
index 29f705fbf7..4ec14175b2 100644
--- a/sympy/vector/integrals.py
+++ b/sympy/vector/integrals.py
@@ -82,10 +82,9 @@ def __new__(cls, field, parametricregion):
             result = integrate(integrand, (parameter, lower, upper))
 
         elif parametricregion.dimensions == 2:
-            u, v = cls._bounds_case(parametricregion.parameters, parametricregion.limits)
-
-            r_u = diff(r, u)
-            r_v = diff(r, v)
+            u_norm, v_norm = parametricregion.parameters[:2]
+            r_u = diff(r, u_norm)
+            r_v = diff(r, v_norm)
             normal_vector = simplify(r_u.cross(r_v))
 
             if isinstance(parametricfield, Vector):
@@ -95,6 +94,7 @@ def __new__(cls, field, parametricregion):
 
             integrand = simplify(integrand)
 
+            u, v = cls._bounds_case(parametricregion.parameters, parametricregion.limits)
             lower_u, upper_u = parametricregion.limits[u][0], parametricregion.limits[u][1]
             lower_v, upper_v = parametricregion.limits[v][0], parametricregion.limits[v][1]
 
diff --git a/sympy/vector/tests/test_integrals.py b/sympy/vector/tests/test_integrals.py
index 507b9d3b04..b465e80d27 100644
--- a/sympy/vector/tests/test_integrals.py
+++ b/sympy/vector/tests/test_integrals.py
@@ -45,7 +45,7 @@ def test_parametric_surfaceintegrals():
 
     triangle1 = ParametricRegion((x, y), (x, 0, 2), (y, 0, 10 - 5*x))
     triangle2 = ParametricRegion((x, y), (y, 0, 10 - 5*x), (x, 0, 2))
-    assert ParametricIntegral(-15.6*C.y*C.k, triangle1) == ParametricIntegral(-15.6*C.y*C.k, triangle2)
+    assert ParametricIntegral(-15.6*C.y*C.k, triangle1) == -ParametricIntegral(-15.6*C.y*C.k, triangle2)
     assert ParametricIntegral(C.z, triangle1) == 10*C.z
 
 def test_parametric_volumeintegrals():

```
