# GSoC Contribution Dossier: `sympy/sympy` #31086

- **Organization**: SymPy (GSoC)
- **Upstream Issue**: [Should finite `Ordinal`s evaluate as equal to `int`s and `Integer`s?](https://github.com/sympy/sympy/issues/31086)
- **Prepared Branch**: [`IshaanYK:gsoc/fix-31086-should-finite-ordinal-s-evaluate-as`](https://github.com/IshaanYK/sympy/tree/gsoc/fix-31086-should-finite-ordinal-s-evaluate-as)
- **Status**: Ready for Review (Tests Passed)
- **1-Click Open Upstream PR**: [Create Pull Request on GitHub](https://github.com/sympy/sympy/compare/master...IshaanYK:gsoc/fix-31086-should-finite-ordinal-s-evaluate-as?expand=1)

## Root Cause Analysis
`Ordinal.__eq__` and `OmegaPower.__eq__` implicitly converted `int` and `Integer` arguments into ordinals before comparing terms or args, causing `0 == ord0` to evaluate to `True` even though `S.Zero == ord0` is `False` and `Ordinal` instances are not drop-in `Expr` numbers.

## Modified Files
- `sympy/sets/ordinals.py`
- `sympy/core/tests/test_args.py`

## Local `pytest` Verification
```text
...s..s..sss............................................................ [  7%]
........................sss.............s................s........s.ss.. [ 14%]
..s...............s..........................ss...........sss.....s.s... [ 21%]
.....................ss................................................. [ 28%]
.....................................................................s.. [ 35%]
.........................................s...sss............s......s...s [ 42%]
ss..............sss...............................s......s.............. [ 49%]
........ss..s............s........................s....s..s....s........ [ 56%]
.....s.s.............ss........s......................................s. [ 63%]
...s.................................................................... [ 70%]
........................s............................................... [ 77%]
s..s...s..................s..........s...........s....s.s......s....s... [ 84%]
..s..............s...s................s...s...s........s................ [ 91%]
s....................................................................... [ 99%]
..........                                                               [100%]
============================== warnings summary ===============================
sympy/core/tests/test_args.py::test_all_classes_are_tested
  C:\Users\ISHAAN SEN\AppData\Local\Programs\Python\Python311\Lib\site-packages\torch\cuda\__init__.py:64: FutureWarning: The pynvml package is deprecated. Please install nvidia-ml-py instead. If you did not install pynvml directly, please report this to the maintainers of the package that installed pynvml for you.
    import pynvml  # type: ignore[import]

-- Docs: https://docs.pytest.org/en/stable/how-to/capture-warnings.html
945 passed, 73 skipped, 1 warning in 11.87s
```

## Proposed PR Title & Body
**Title:** `Do not treat Ordinal and OmegaPower as equal to int or Integer`

```markdown
Fixes #31086.

Removes implicit conversion of `int` and `Integer` in `Ordinal.__eq__` and `OmegaPower.__eq__` so finite ordinals are not falsely equal to Python `int`s or SymPy `Integer`s (consistent with `S.Zero == ord0` returning `False`).

Adds a test in `sympy/core/tests/test_args.py` checking equality between `ord0`, `OmegaPower`, `0`, `S.Zero`, and `Integer(0)`.
```

## Full Diff
```diff
diff --git a/sympy/core/tests/test_args.py b/sympy/core/tests/test_args.py
index 5f2c4e7501..c1a58aae82 100644
--- a/sympy/core/tests/test_args.py
+++ b/sympy/core/tests/test_args.py
@@ -916,8 +916,14 @@ def test_sympy__sets__ordinals__OrdinalOmega():
     assert _test_args(OrdinalOmega())
 
 def test_sympy__sets__ordinals__OrdinalZero():
-    from sympy.sets.ordinals import OrdinalZero
+    from sympy.core.numbers import Integer
+    from sympy.sets.ordinals import OrdinalZero, OmegaPower, ord0
     assert _test_args(OrdinalZero())
+    assert ord0 != 0
+    assert ord0 != S.Zero
+    assert ord0 != Integer(0)
+    assert OmegaPower(0, 1) != 1
+    assert OmegaPower(0, 1) != Integer(1)
 
 
 def test_sympy__sets__powerset__PowerSet():
diff --git a/sympy/sets/ordinals.py b/sympy/sets/ordinals.py
index 7dbf84199d..d3e01808fc 100644
--- a/sympy/sets/ordinals.py
+++ b/sympy/sets/ordinals.py
@@ -34,9 +34,7 @@ def mult(self) -> Integer:
 
     def __eq__(self, other: object) -> bool:
         if not isinstance(other, OmegaPower):
-            if not isinstance(other, (Integer, int)):
-                return NotImplemented
-            other = OmegaPower(0, other)
+            return NotImplemented
         return self.args == other.args
 
     def __hash__(self) -> int:
@@ -129,9 +127,7 @@ def convert(cls, integer_value: Integer | int) -> Ordinal:
 
     def __eq__(self, other: object) -> bool:
         if not isinstance(other, Ordinal):
-            if not isinstance(other, (Integer, int)):
-                return NotImplemented
-            other = Ordinal.convert(other)
+            return NotImplemented
 
         return self.terms == other.terms
 

```
