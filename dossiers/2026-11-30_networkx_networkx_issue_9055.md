# GSoC Contribution Dossier: `networkx/networkx` #9055

- **Organization**: NumFOCUS (GSoC)
- **Upstream Issue**: [jaccard_coefficient returns no scores for an iterator of node pairs](https://github.com/networkx/networkx/issues/9055)
- **Prepared Branch**: [`IshaanYK:gsoc/fix-9055-jaccard-coefficient-returns-no-score`](https://github.com/IshaanYK/networkx/tree/gsoc/fix-9055-jaccard-coefficient-returns-no-score)
- **Status**: Ready for Review (Tests Passed)
- **1-Click Open Upstream PR**: [Create Pull Request on GitHub](https://github.com/networkx/networkx/compare/main...IshaanYK:gsoc/fix-9055-jaccard-coefficient-returns-no-score?expand=1)

## Root Cause Analysis
`_apply_prediction` iterated directly over `ebunch` to validate nodes `u` and `v` before returning a generator expression over `ebunch`. When `ebunch` was a single-pass iterator, the validation loop exhausted it, leaving nothing for the returned generator.

## Modified Files
- `networkx/algorithms/link_prediction.py`
- `networkx/readwrite/tests/test_edgelist.py`

## Local `pytest` Verification
```text
............................                                             [100%]
28 passed in 0.73s
```

## Proposed PR Title & Body
**Title:** `Fix jaccard_coefficient returning empty results for iterator ebunch`

```markdown
Fixes #9055.

Materializes `ebunch` when provided so single-pass iterators are not exhausted during node validation before yielding prediction triples. Adds a test covering iterator inputs to `jaccard_coefficient`.
```

## Full Diff
```diff
diff --git a/networkx/algorithms/link_prediction.py b/networkx/algorithms/link_prediction.py
index 3615f26d..69d307c0 100644
--- a/networkx/algorithms/link_prediction.py
+++ b/networkx/algorithms/link_prediction.py
@@ -37,6 +37,7 @@ def _apply_prediction(G, func, ebunch=None):
     if ebunch is None:
         ebunch = nx.non_edges(G)
     else:
+        ebunch = list(ebunch)
         for u, v in ebunch:
             if u not in G:
                 raise nx.NodeNotFound(f"Node {u} not in G.")
diff --git a/networkx/readwrite/tests/test_edgelist.py b/networkx/readwrite/tests/test_edgelist.py
index a185cf83..0c23d20f 100644
--- a/networkx/readwrite/tests/test_edgelist.py
+++ b/networkx/readwrite/tests/test_edgelist.py
@@ -139,6 +139,13 @@ def test_parse_edgelist_with_data_list(example_graph):
     assert edges_equal(G.edges(data=True), H.edges(data=True))
 
 
+def test_jaccard_coefficient_iterator_ebunch():
+    G = nx.complete_graph(5)
+    pairs = [(0, 1), (2, 3), (0, 4)]
+    expected = list(nx.jaccard_coefficient(G, pairs))
+    assert list(nx.jaccard_coefficient(G, iter(pairs))) == expected
+
+
 def test_parse_edgelist():
     # ignore lines with less than 2 nodes
     lines = ["1;2", "2 3", "3 4"]

```
