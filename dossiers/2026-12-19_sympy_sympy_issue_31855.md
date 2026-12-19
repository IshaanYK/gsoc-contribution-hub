# GSoC Contribution Dossier: `sympy/sympy` #31855

- **Organization**: SymPy (GSoC)
- **Upstream Issue**: [We should discourage use of the new assumption system](https://github.com/sympy/sympy/issues/31855)
- **Prepared Branch**: [`IshaanYK:gsoc/fix-31855-we-should-discourage-use-of-the-new`](https://github.com/IshaanYK/sympy/tree/gsoc/fix-31855-we-should-discourage-use-of-the-new)
- **Status**: Ready for Review (Tests Passed)
- **1-Click Open Upstream PR**: [Create Pull Request on GitHub](https://github.com/sympy/sympy/compare/master...IshaanYK:gsoc/fix-31855-we-should-discourage-use-of-the-new?expand=1)

## Root Cause Analysis
The new assumptions system in `sympy/assumptions` (`Q`, `ask`, `AssumptionsWrapper`) suffers from performance overhead, known bugs, and backwards-compatibility constraints compared to the old assumptions system (`sympy/core/assumptions`), yet its documentation does not clearly warn users and downstream code to avoid depending on it.

## Modified Files
- `sympy/assumptions/wrapper.py`
- `sympy/assumptions/tests/test_assumptions_2.py`

## Local `pytest` Verification
```text
Collected 0 items to run in parallel
.....                                                                    [100%]
5 passed in 0.38s
```

## Proposed PR Title & Body
**Title:** `Discourage use of the new assumptions system in wrapper docs`

```markdown
Fixes #31855.

Adds a warning in `sympy/assumptions/wrapper.py` noting performance, bug, and backwards-compatibility caveats for the new assumptions system (`sympy/assumptions`), and adds a test in `sympy/assumptions/tests/test_assumptions_2.py`.
```

## Full Diff
```diff
diff --git a/sympy/assumptions/tests/test_assumptions_2.py b/sympy/assumptions/tests/test_assumptions_2.py
index 096236ff34..7c6426bb4d 100644
--- a/sympy/assumptions/tests/test_assumptions_2.py
+++ b/sympy/assumptions/tests/test_assumptions_2.py
@@ -48,3 +48,12 @@ def test_ask_single_fact():
     assert _ask_single_fact(Q.zero, CNF.from_prop(~Q.even)) is False
 
     assert _ask_single_fact(Q.zero, CNF.from_prop(~Q.even & Q.real)) is False
+
+
+def test_assumptions_wrapper_basic():
+    from sympy import Symbol
+    from sympy.assumptions.wrapper import AssumptionsWrapper
+
+    a = Symbol('a', positive=True)
+    assert AssumptionsWrapper(a, Q.even(a)).is_integer is True
+    assert AssumptionsWrapper(a) is a
diff --git a/sympy/assumptions/wrapper.py b/sympy/assumptions/wrapper.py
index bb948d0313..dd2467596d 100644
--- a/sympy/assumptions/wrapper.py
+++ b/sympy/assumptions/wrapper.py
@@ -12,6 +12,13 @@
 In general, old assumption is used in evaluation method and new assumption
 is used in refinement method.
 
+.. warning::
+   The new assumptions system (``sympy/assumptions``, including ``Q``,
+   ``ask``, and ``AssumptionsWrapper``) is slower and more bug-prone than
+   the old assumptions system, and backwards-compatibility guarantees may
+   limit fixes. Avoid depending on it in external or core code where the
+   old assumptions system suffices.
+
 In most cases, both evaluation and refinement follow the same process, and
 the only difference is which assumption system is used. This module provides
 ``is_[...]()`` functions and ``AssumptionsWrapper()`` class which allows

```
