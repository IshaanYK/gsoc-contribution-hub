# GSoC Contribution Dossier: `sympy/sympy` #30222

- **Organization**: SymPy (GSoC)
- **Upstream Issue**: [Make `satask` handle more cases](https://github.com/sympy/sympy/issues/30222)
- **Prepared Branch**: [`IshaanYK:gsoc/fix-30222-make-satask-handle-more-cases`](https://github.com/IshaanYK/sympy/tree/gsoc/fix-30222-make-satask-handle-more-cases)
- **Status**: Ready for Review (Tests Passed)
- **1-Click Open Upstream PR**: [Create Pull Request on GitHub](https://github.com/sympy/sympy/compare/master...IshaanYK:gsoc/fix-30222-make-satask-handle-more-cases?expand=1)

## Root Cause Analysis
`Add` in `sathandlers.py` registered closure rules for `Q.positive`, `Q.negative`, `Q.real`, `Q.rational`, and `Q.integer` across all arguments, but omitted `Q.nonnegative` and `Q.nonpositive`, causing `satask` to return `None` when all addends are nonnegative or nonpositive.

## Modified Files
- `sympy/assumptions/sathandlers.py`
- `sympy/assumptions/tests/test_satask.py`

## Local `pytest` Verification
```text
Collected 0 items to run in parallel
....x...................                                                 [100%]
23 passed, 1 xfailed in 1.88s
```

## Proposed PR Title & Body
**Title:** `Add nonnegative and nonpositive sathandlers for Add`

```markdown
Fixes #30222

Adds `Q.nonnegative` and `Q.nonpositive` closure rules for `Add` expressions in `sathandlers.py` when all arguments satisfy the respective predicate, along with unit tests in `test_satask.py`.
```

## Full Diff
```diff
diff --git a/sympy/assumptions/sathandlers.py b/sympy/assumptions/sathandlers.py
index b4197a9053..2898bde5a8 100644
--- a/sympy/assumptions/sathandlers.py
+++ b/sympy/assumptions/sathandlers.py
@@ -217,6 +217,8 @@ def _(expr):
 def _(expr):
     return [allargs(x, Q.positive(x), expr) >> Q.positive(expr),
             allargs(x, Q.negative(x), expr) >> Q.negative(expr),
+            allargs(x, Q.nonnegative(x), expr) >> Q.nonnegative(expr),
+            allargs(x, Q.nonpositive(x), expr) >> Q.nonpositive(expr),
             allargs(x, Q.real(x), expr) >> Q.real(expr),
             allargs(x, Q.rational(x), expr) >> Q.rational(expr),
             allargs(x, Q.integer(x), expr) >> Q.integer(expr),
diff --git a/sympy/assumptions/tests/test_satask.py b/sympy/assumptions/tests/test_satask.py
index f7fb8878ec..d38d3577a2 100644
--- a/sympy/assumptions/tests/test_satask.py
+++ b/sympy/assumptions/tests/test_satask.py
@@ -72,6 +72,8 @@ def test_zero_positive():
 
     assert satask(Q.positive(pi*x*y + 1), Q.positive(x) & Q.positive(y)) is True
     assert satask(Q.positive(pi*x*y - 5), Q.positive(x) & Q.positive(y)) is None
+    assert satask(Q.nonnegative(x + y), Q.nonnegative(x) & Q.nonnegative(y)) is True
+    assert satask(Q.nonpositive(x + y), Q.nonpositive(x) & Q.nonpositive(y)) is True
 
 
 def test_zero_pow():

```
