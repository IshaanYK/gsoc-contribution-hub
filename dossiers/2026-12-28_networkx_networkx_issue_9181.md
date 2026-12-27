# GSoC Contribution Dossier: `networkx/networkx` #9181

- **Organization**: NumFOCUS (GSoC)
- **Upstream Issue**: [join_trees ignores first_label when the input list is empty](https://github.com/networkx/networkx/issues/9181)
- **Prepared Branch**: [`IshaanYK:gsoc/fix-9181-join-trees-ignores-first-label-when`](https://github.com/IshaanYK/networkx/tree/gsoc/fix-9181-join-trees-ignores-first-label-when)
- **Status**: Ready for Review (Tests Passed)
- **1-Click Open Upstream PR**: [Create Pull Request on GitHub](https://github.com/networkx/networkx/compare/main...IshaanYK:gsoc/fix-9181-join-trees-ignores-first-label-when?expand=1)

## Root Cause Analysis
When `rooted_trees` is empty, `join_trees` returned `nx.empty_graph(1)` directly, which always labels its single node `0` and ignores `first_label`.

## Modified Files
- `networkx/algorithms/tree/operations.py`
- `networkx/algorithms/tree/tests/test_operations.py`

## Local `pytest` Verification
```text
....                                                                     [100%]
4 passed in 0.13s
```

## Proposed PR Title & Body
**Title:** `Respect first_label in join_trees when rooted_trees is empty`

```markdown
Fixes #9181.

When `rooted_trees` is empty, `join_trees` previously returned `nx.empty_graph(1)`, hardcoding the single node label to `0` instead of `first_label`. This caused subsequent calls using that node as a root to fail with `ValueError`.

Updated the empty input branch to create an empty graph and add `first_label` as its single node, and expanded `test_empty_sequence` to cover custom `first_label` values and joining the resulting tree.
```

## Full Diff
```diff
diff --git a/networkx/algorithms/tree/operations.py b/networkx/algorithms/tree/operations.py
index c23681b2..411b292f 100644
--- a/networkx/algorithms/tree/operations.py
+++ b/networkx/algorithms/tree/operations.py
@@ -69,7 +69,9 @@ def join_trees(rooted_trees, *, label_attribute=None, first_label=0):
 
     """
     if not rooted_trees:
-        return nx.empty_graph(1)
+        G = nx.empty_graph(0)
+        G.add_node(first_label)
+        return G
 
     # Unzip the zipped list of (tree, root) pairs.
     trees, roots = zip(*rooted_trees)
diff --git a/networkx/algorithms/tree/tests/test_operations.py b/networkx/algorithms/tree/tests/test_operations.py
index 284d94e2..5353eb7c 100644
--- a/networkx/algorithms/tree/tests/test_operations.py
+++ b/networkx/algorithms/tree/tests/test_operations.py
@@ -17,6 +17,15 @@ def test_empty_sequence():
     T = nx.join_trees([])
     assert len(T) == 1
     assert T.number_of_edges() == 0
+    assert list(T) == [0]
+
+    custom_root = nx.join_trees([], first_label=10)
+    assert list(custom_root) == [10]
+    assert custom_root.number_of_edges() == 0
+
+    joined = nx.join_trees([(custom_root, 10)], first_label=20)
+    assert set(joined.nodes()) == {20, 21}
+    assert edges_equal(joined.edges(), [(20, 21)])
 
 
 def test_single():

```
