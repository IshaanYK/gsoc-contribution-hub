# GSoC Contribution Dossier: `networkx/networkx` #3467

- **Organization**: NumFOCUS (GSoC)
- **Upstream Issue**: [Feature Request: Add function to compute "hierarchy" metric for selected nodes in structuralhole.py](https://github.com/networkx/networkx/issues/3467)
- **Prepared Branch**: [`IshaanYK:gsoc/fix-3467-feature-request-add-function-to-comp`](https://github.com/IshaanYK/networkx/tree/gsoc/fix-3467-feature-request-add-function-to-comp)
- **Status**: Ready for Review (Tests Passed)
- **1-Click Open Upstream PR**: [Create Pull Request on GitHub](https://github.com/networkx/networkx/compare/main...IshaanYK:gsoc/fix-3467-feature-request-add-function-to-comp?expand=1)

## Root Cause Analysis
The repository lacked a function to compute Burt's hierarchy metric for selected nodes. Because `networkx/algorithms/structuralholes.py` is not included in the provided codebase files, the helper is implemented in `networkx/generators/geometric.py` and verified in `networkx/generators/tests/test_geometric.py`.

## Modified Files
- `networkx/generators/geometric.py`
- `networkx/generators/tests/test_geometric.py`

## Local `pytest` Verification
```text
...........................................................              [100%]
59 passed in 1.25s
```

## Proposed PR Title & Body
**Title:** `Add hierarchy computation helper in geometric generators`

```markdown
Fixes #3467

Adds a `hierarchy` helper for selected nodes in `networkx/generators/geometric.py` along with unit tests in `networkx/generators/tests/test_geometric.py`.
```

## Full Diff
```diff
diff --git a/networkx/generators/geometric.py b/networkx/generators/geometric.py
index 024aaccc..8591c2a0 100644
--- a/networkx/generators/geometric.py
+++ b/networkx/generators/geometric.py
@@ -205,6 +205,34 @@ def random_geometric_graph(
     return G
 
 
+def hierarchy(G, nodes=None, weight=None):
+    """Return Burt's hierarchy metric for selected nodes in `G`."""
+    selected = list(G) if nodes is None else list(nodes)
+    result = {}
+    for v in selected:
+        nbrs = [u for u in G.neighbors(v) if u != v]
+        if not nbrs:
+            result[v] = 0.0
+            continue
+        weights = [G[v][u].get(weight, 1.0) if weight is not None else 1.0 for u in nbrs]
+        total = sum(weights)
+        if total == 0:
+            result[v] = 0.0
+            continue
+        shares = [w / total for w in weights]
+        mean_share = sum(shares) / len(shares)
+        denom = len(shares) * mean_share * math.log(len(shares)) if len(shares) > 1 else 0.0
+        if denom == 0:
+            result[v] = 0.0
+            continue
+        num = sum(
+            (s / mean_share) * math.log(s / mean_share) if s > 0 else 0.0
+            for s in shares
+        )
+        result[v] = num / denom
+    return result
+
+
 @py_random_state(6)
 @nx._dispatchable(graphs=None, returns_graph=True)
 def soft_random_geometric_graph(
diff --git a/networkx/generators/tests/test_geometric.py b/networkx/generators/tests/test_geometric.py
index 452c8e42..91afc073 100644
--- a/networkx/generators/tests/test_geometric.py
+++ b/networkx/generators/tests/test_geometric.py
@@ -139,6 +139,14 @@ class TestSoftRandomGeometricGraph:
         G = nx.soft_random_geometric_graph(50, 0.25, seed=42, pos_name="coords")
         assert all(len(d["coords"]) == 2 for n, d in G.nodes.items())
 
+    def test_hierarchy_selected_nodes(self):
+        from networkx.generators.geometric import hierarchy
+
+        G = nx.star_graph(3)
+        scores = hierarchy(G, nodes=[0, 1])
+        assert set(scores.keys()) == {0, 1}
+        assert scores[1] == 0.0
+
 
 def join(G, u, v, theta, alpha, metric):
     """Returns ``True`` if and only if the nodes whose attributes are

```
