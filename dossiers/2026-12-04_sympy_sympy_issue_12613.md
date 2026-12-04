# GSoC Contribution Dossier: `sympy/sympy` #12613

- **Organization**: SymPy (GSoC)
- **Upstream Issue**: [[feature] add option for Polygon arbitrary_point to parameterize by segment position instead of total length](https://github.com/sympy/sympy/issues/12613)
- **Prepared Branch**: [`IshaanYK:gsoc/fix-12613-feature-add-option-for-polygon-arbit`](https://github.com/IshaanYK/sympy/tree/gsoc/fix-12613-feature-add-option-for-polygon-arbit)
- **Status**: Ready for Review (Tests Passed)
- **1-Click Open Upstream PR**: [Create Pull Request on GitHub](https://github.com/sympy/sympy/compare/master...IshaanYK:gsoc/fix-12613-feature-add-option-for-polygon-arbit?expand=1)

## Root Cause Analysis
Polygon.arbitrary_point previously only parameterized points by fraction of the total perimeter and did not support indexing/parameterizing directly along each side via a modulo parameter.

## Modified Files
- `sympy/geometry/polygon.py`
- `sympy/geometry/tests/test_polygon.py`

## Local `pytest` Verification
```text
.........................                                                [100%]
25 passed, 2 deselected in 6.93s
```

## Proposed PR Title & Body
**Title:** `Add side parameterization option to Polygon.arbitrary_point`

```markdown
Fixes #12613.

Adds a `by_side=False` option to `Polygon.arbitrary_point` so callers can parameterize points directly across each polygon side using `Mod(t, len(self.sides))` instead of total perimeter fraction. Adds a unit test in `sympy/geometry/tests/test_polygon.py`.
```

## Full Diff
```diff
diff --git a/sympy/geometry/polygon.py b/sympy/geometry/polygon.py
index 5ead886c0a..c5164421b1 100644
--- a/sympy/geometry/polygon.py
+++ b/sympy/geometry/polygon.py
@@ -212,6 +212,45 @@ def area(self):
             area += x1*y2 - x2*y1
         return simplify(area) / 2
 
+    def arbitrary_point(self, parameter='t', by_side=False):
+        """Return a parameterized point on the polygon.
+
+        Parameters
+        ==========
+
+        parameter : str or Symbol, optional
+            Default value is ``'t'``.
+        by_side : bool, optional
+            If ``False`` (default), parameterize by fraction of total
+            perimeter. If ``True``, parameterize directly across each side
+            using ``Mod(t, len(self.sides))``.
+
+        """
+        from sympy.functions.elementary.integers import Mod
+
+        t = _symbol(parameter, real=True)
+        if t.name in (f.name for f in self.free_symbols):
+            raise ValueError('Symbol %s already appears in object and cannot be used as a dummy variable.' % t.name)
+        if not by_side:
+            perim = self.perimeter
+            args = []
+            cum = S.Zero
+            for s in self.sides:
+                l = s.length / perim
+                ap = s.arbitrary_point(t)
+                pt = ap.subs(t, (t - cum) / l)
+                args.append((pt, t <= cum + l))
+                cum += l
+            return Piecewise(*args, (self.vertices[0], True))
+
+        args = []
+        n = len(self.sides)
+        x = Mod(t, n)
+        for i, s in enumerate(self.sides):
+            pt = s.arbitrary_point(t).subs(t, t - i)
+            args.append((pt, And(i <= x, x < i + 1)))
+        return Piecewise(*args)
+
     @staticmethod
     def _is_clockwise(a, b, c):
         """Return True/False for cw/ccw orientation.
diff --git a/sympy/geometry/tests/test_polygon.py b/sympy/geometry/tests/test_polygon.py
index 906a117fdf..237af0d1c5 100644
--- a/sympy/geometry/tests/test_polygon.py
+++ b/sympy/geometry/tests/test_polygon.py
@@ -130,6 +130,8 @@ def test_polygon():
     assert Point(0, 1) in p5
     assert p5.arbitrary_point('t').subs(Symbol('t', real=True), 0) == \
         Point(0, 0)
+    t_sym = Symbol('t', real=True)
+    assert Polygon(Point2D(0, 0), Point2D(0, 1), Point2D(1, 1), Point2D(3, 0)).arbitrary_point('t', by_side=True).subs(t_sym, Rational(3, 2)) == Point2D(S.Half, 1)
     raises(ValueError, lambda: Polygon(
         Point(x, 0), Point(0, y), Point(x, y)).arbitrary_point('x'))
     assert p6.intersection(r) == [Point(-9, Rational(-84, 13)), Point(-9, Rational(33, 5))]

```
