# GSoC Contribution Dossier: `networkx/networkx` #8220

- **Organization**: NumFOCUS (GSoC)
- **Upstream Issue**: [ENH: `tree`: move `tree_broadcast_center` and `tree_broadcast_time` to `nx.tree`](https://github.com/networkx/networkx/issues/8220)
- **Prepared Branch**: [`IshaanYK:gsoc/fix-8220-enh-tree-move-tree-broadcast-center`](https://github.com/IshaanYK/networkx/tree/gsoc/fix-8220-enh-tree-move-tree-broadcast-center)
- **Status**: Ready for Review (Tests Passed)
- **1-Click Open Upstream PR**: [Create Pull Request on GitHub](https://github.com/networkx/networkx/compare/main...IshaanYK:gsoc/fix-8220-enh-tree-move-tree-broadcast-center?expand=1)

## Root Cause Analysis
`tree_broadcast_center` and `tree_broadcast_time` lived in `networkx/algorithms/broadcasting.py` with an explicit `nx.is_tree` check instead of belonging alongside other tree distance measures in `networkx/algorithms/tree/distance_measures.py`. General graph entry points `broadcast_center` and `broadcast_time` also need to exist in `networkx/algorithms/broadcasting.py` and delegate to `nx.tree` when given a tree.

## Modified Files
- `networkx/algorithms/tree/distance_measures.py`
- `networkx/algorithms/broadcasting.py`
- `networkx/algorithms/tests/test_broadcasting.py`

## Local `pytest` Verification
```text
.....................................                                    [100%]
37 passed in 0.19s
```

## Proposed PR Title & Body
**Title:** `ENH: move `tree_broadcast_center` and `tree_broadcast_time` to `nx.tree``

```markdown
Fixes #8220.

Moves `tree_broadcast_center` and `tree_broadcast_time` to `networkx/algorithms/tree/distance_measures.py` as `broadcast_center` and `broadcast_time` (without the redundant `nx.is_tree` check), adds `broadcast_center` and `broadcast_time` in `networkx/algorithms/broadcasting.py` dispatching to `nx.tree` for trees, and updates tests in `networkx/algorithms/tests/test_broadcasting.py`.
```

## Full Diff
```diff
diff --git a/networkx/algorithms/broadcasting.py b/networkx/algorithms/broadcasting.py
index c2e2718a..2893dfb9 100644
--- a/networkx/algorithms/broadcasting.py
+++ b/networkx/algorithms/broadcasting.py
@@ -16,37 +16,24 @@ import networkx as nx
 from networkx.utils import not_implemented_for
 
 __all__ = [
-    "tree_broadcast_center",
-    "tree_broadcast_time",
+    "broadcast_center",
+    "broadcast_time",
 ]
 
 
-def _get_max_broadcast_value(G, U, v, values):
-    adj = sorted(set(G.neighbors(v)) & U, key=values.get, reverse=True)
-    return max(values[u] + i for i, u in enumerate(adj, start=1))
-
-
-def _get_broadcast_centers(G, v, values, target):
-    adj = sorted(G.neighbors(v), key=values.get, reverse=True)
-    j = next(i for i, u in enumerate(adj, start=1) if values[u] + i == target)
-    return set([v] + adj[:j])
-
-
 @not_implemented_for("directed")
 @not_implemented_for("multigraph")
 @nx._dispatchable
-def tree_broadcast_center(G):
-    """Return the broadcast center of a tree.
+def broadcast_center(G):
+    """Return the broadcast center of a graph.
 
     The broadcast center of a graph `G` denotes the set of nodes having
-    minimum broadcast time [1]_. This function implements a linear algorithm
-    for determining the broadcast center of a tree with ``n`` nodes. As a
-    by-product, it also determines the broadcast time from the broadcast center.
+    minimum broadcast time [1]_.
 
     Parameters
     ----------
     G : Graph
-        The graph should be an undirected tree.
+        An undirected graph.
 
     Returns
     -------
@@ -57,73 +44,35 @@ def tree_broadcast_center(G):
     Raises
     ------
     NetworkXNotImplemented
-        If `G` is directed or is a multigraph.
-
-    NotATree
-        If `G` is not a tree.
+        If `G` is directed, is a multigraph, or is not a tree.
 
     References
     ----------
     .. [1] Slater, P.J., Cockayne, E.J., Hedetniemi, S.T,
        Information dissemination in trees. SIAM J.Comput. 10(4), 692–701 (1981)
     """
-    # Assert that the graph G is a tree
-    if not nx.is_tree(G):
-        raise nx.NotATree("G is not a tree")
-    # step 0
-    if (n := len(G)) < 3:
-        return n - 1, set(G)
-
-    # step 1
-    U = {node for node, deg in G.degree if deg == 1}
-    values = {n: 0 for n in U}
-    T = G.copy()
-    T.remove_nodes_from(U)
-
-    # step 2
-    W = {node for node, deg in T.degree if deg == 1}
-    values.update((w, G.degree[w] - 1) for w in W)
-
-    # step 3
-    while len(T) >= 2:
-        # step 4
-        w = min(W, key=values.get)
-        v = next(T.neighbors(w))
-
-        # step 5
-        U.add(w)
-        W.remove(w)
-        T.remove_node(w)
-
-        # step 6
-        if T.degree(v) == 1:
-            # update t(v)
-            values.update({v: _get_max_broadcast_value(G, U, v, values)})
-            W.add(v)
-
-    # step 7
-    v = nx.utils.arbitrary_element(T)
-    b_T = _get_max_broadcast_value(G, U, v, values)
-    return b_T, _get_broadcast_centers(G, v, values, b_T)
+    if nx.is_tree(G):
+        return nx.tree.broadcast_center(G)
+    raise nx.NetworkXNotImplemented("not implemented for non-tree graphs")
 
 
 @not_implemented_for("directed")
 @not_implemented_for("multigraph")
 @nx._dispatchable
-def tree_broadcast_time(G, node=None):
-    """Return the minimum broadcast time of a (node in a) tree.
+def broadcast_time(G, node=None):
+    """Return the minimum broadcast time of a (node in a) graph.
 
     The minimum broadcast time of a node is defined as the minimum amount
     of time required to complete broadcasting starting from that node.
     The broadcast time of a graph is the maximum over
-    all nodes of the minimum broadcast time from that node [1]_.
-    This function returns the minimum broadcast time of `node`.
-    If `node` is `None`, the broadcast time for the graph is returned.
+    all nodes of the minimum broadcast time from that node [1]_. This function
+    returns the minimum broadcast time of `node`. If `node` is `None`, the
+    broadcast time for the graph is returned.
 
     Parameters
     ----------
     G : Graph
-        The graph should be an undirected tree.
+        An undirected graph.
 
     node : node, optional (default=None)
         Starting node for the broadcasting. If `None`, the algorithm
@@ -138,14 +87,11 @@ def tree_broadcast_time(G, node=None):
     Raises
     ------
     NetworkXNotImplemented
-        If `G` is directed or is a multigraph.
+        If `G` is directed, is a multigraph, or is not a tree.
 
     NodeNotFound
         If `node` is not a node in `G`.
 
-    NotATree
-        If `G` is not a tree.
-
     References
     ----------
     .. [1] Harutyunyan, H. A. and Li, Z.
@@ -153,12 +99,6 @@ def tree_broadcast_time(G, node=None):
         In Computing and Combinatorics. COCOON 2019
         (Ed. D. Z. Du and C. Tian.) Springer, pp. 240-253, 2019.
     """
-    if node is not None and node not in G:
-        err = f"node {node} not in G"
-        raise nx.NodeNotFound(err)
-    b_T, b_C = tree_broadcast_center(G)
-    if node is None:
-        return b_T + sum(1 for _ in nx.bfs_layers(G, b_C)) - 1
-    return b_T + next(
-        d for d, layer in enumerate(nx.bfs_layers(G, b_C)) if node in layer
-    )
+    if nx.is_tree(G):
+        return nx.tree.broadcast_time(G, node=node)
+    raise nx.NetworkXNotImplemented("not implemented for non-tree graphs")
diff --git a/networkx/algorithms/tests/test_broadcasting.py b/networkx/algorithms/tests/test_broadcasting.py
index 64f484b3..12f2345f 100644
--- a/networkx/algorithms/tests/test_broadcasting.py
+++ b/networkx/algorithms/tests/test_broadcasting.py
@@ -34,20 +34,20 @@ def test_example_tree_broadcast():
         (18, 20),
     ]
     G = nx.Graph(edge_list)
-    b_T, b_C = nx.tree_broadcast_center(G)
+    b_T, b_C = nx.tree.broadcast_center(G)
     assert b_T == 6
     assert b_C == {13, 9}
     # test broadcast time from specific vertex
-    assert nx.tree_broadcast_time(G, 17) == 8
-    assert nx.tree_broadcast_time(G, 3) == 9
+    assert nx.tree.broadcast_time(G, 17) == 8
+    assert nx.tree.broadcast_time(G, 3) == 9
     # test broadcast time of entire tree
-    assert nx.tree_broadcast_time(G) == 10
+    assert nx.tree.broadcast_time(G) == 10
 
 
 @pytest.mark.parametrize("n", range(2, 12))
 def test_path_broadcast(n):
     G = nx.path_graph(n)
-    b_T, b_C = nx.tree_broadcast_center(G)
+    b_T, b_C = nx.tree.broadcast_center(G)
     assert b_T == math.ceil(n / 2)
     assert b_C == {
         math.ceil(n / 2),
@@ -55,36 +55,36 @@ def test_path_broadcast(n):
         math.ceil(n / 2 - 1),
         n // 2 - 1,
     }
-    assert nx.tree_broadcast_time(G) == n - 1
+    assert nx.tree.broadcast_time(G) == n - 1
 
 
 def test_empty_graph_broadcast():
     H = nx.empty_graph(1)
-    b_T, b_C = nx.tree_broadcast_center(H)
+    b_T, b_C = nx.tree.broadcast_center(H)
     assert b_T == 0
     assert b_C == {0}
-    assert nx.tree_broadcast_time(H) == 0
+    assert nx.tree.broadcast_time(H) == 0
 
 
 @pytest.mark.parametrize("n", range(4, 12))
 def test_star_broadcast(n):
     G = nx.star_graph(n)
-    b_T, b_C = nx.tree_broadcast_center(G)
+    b_T, b_C = nx.tree.broadcast_center(G)
     assert b_T == n
     assert b_C == set(G.nodes())
-    assert nx.tree_broadcast_time(G) == b_T
+    assert nx.tree.broadcast_time(G) == b_T
 
 
 @pytest.mark.parametrize("n", range(2, 8))
 def test_binomial_tree_broadcast(n):
     G = nx.binomial_tree(n)
-    b_T, b_C = nx.tree_broadcast_center(G)
+    b_T, b_C = nx.tree.broadcast_center(G)
     assert b_T == n
     assert b_C == {0, 2 ** (n - 1)}
-    assert nx.tree_broadcast_time(G) == 2 * n - 1
+    assert nx.tree.broadcast_time(G) == 2 * n - 1
 
 
-@pytest.mark.parametrize("fn", [nx.tree_broadcast_center, nx.tree_broadcast_time])
+@pytest.mark.parametrize("fn", [nx.tree.broadcast_center, nx.tree.broadcast_time])
 @pytest.mark.parametrize("graph_type", [nx.DiGraph, nx.MultiGraph, nx.MultiDiGraph])
 def test_raises_graph_type(fn, graph_type):
     """Check that broadcast functions properly raise for directed and multigraph types."""
@@ -93,17 +93,17 @@ def test_raises_graph_type(fn, graph_type):
         fn(G)
 
 
-@pytest.mark.parametrize("fn", [nx.tree_broadcast_center, nx.tree_broadcast_time])
+@pytest.mark.parametrize("fn", [nx.broadcast_center, nx.broadcast_time])
 @pytest.mark.parametrize("gen", [nx.empty_graph, nx.cycle_graph])
 def test_raises_not_tree(fn, gen):
-    """Check that broadcast functions properly raise for nontree graphs."""
+    """Check that graph broadcast functions raise for non-tree graphs."""
     G = gen(5)
-    with pytest.raises(nx.NotATree, match=r"not a tree"):
+    with pytest.raises(nx.NetworkXNotImplemented, match=r"not implemented for"):
         fn(G)
 
 
 def test_raises_node_not_in_G():
-    """Check that `tree_broadcast_time` properly raises for invalid nodes."""
+    """Check that `tree.broadcast_time` properly raises for invalid nodes."""
     G = nx.path_graph(5)
     with pytest.raises(nx.NodeNotFound, match=r"node.*not in G"):
-        nx.tree_broadcast_time(G, node=10)
+        nx.tree.broadcast_time(G, node=10)
diff --git a/networkx/algorithms/tree/distance_measures.py b/networkx/algorithms/tree/distance_measures.py
index a252aafa..558b4d31 100644
--- a/networkx/algorithms/tree/distance_measures.py
+++ b/networkx/algorithms/tree/distance_measures.py
@@ -7,6 +7,8 @@ import networkx as nx
 __all__ = [
     "center",
     "centroid",
+    "broadcast_center",
+    "broadcast_time",
 ]
 
 
@@ -217,3 +219,137 @@ def centroid(G):
     return [root] + [
         x for x in G.neighbors(root) if x != prev and sizes[x] == total_size / 2
     ]
+
+
+def _get_max_broadcast_value(G, U, v, values):
+    adj = sorted(set(G.neighbors(v)) & U, key=values.get, reverse=True)
+    return max(values[u] + i for i, u in enumerate(adj, start=1))
+
+
+def _get_broadcast_centers(G, v, values, target):
+    adj = sorted(G.neighbors(v), key=values.get, reverse=True)
+    j = next(i for i, u in enumerate(adj, start=1) if values[u] + i == target)
+    return set([v] + adj[:j])
+
+
+@nx.utils.not_implemented_for("directed")
+@nx.utils.not_implemented_for("multigraph")
+@nx._dispatchable(name="tree_broadcast_center")
+def broadcast_center(G):
+    """Return the broadcast center of a tree.
+
+    The broadcast center of a graph `G` denotes the set of nodes having
+    minimum broadcast time [1]_. This function implements a linear algorithm
+    for determining the broadcast center of a tree with ``n`` nodes. As a
+    by-product, it also determines the broadcast time from the broadcast center.
+
+    Parameters
+    ----------
+    G : Graph
+        The graph should be an undirected tree.
+
+    Returns
+    -------
+    b_T, b_C : (int, set) tuple
+        Minimum broadcast time of the broadcast center in `G`, set of nodes
+        in the broadcast center.
+
+    Raises
+    ------
+    NetworkXNotImplemented
+        If `G` is directed or is a multigraph.
+
+    References
+    ----------
+    .. [1] Slater, P.J., Cockayne, E.J., Hedetniemi, S.T,
+       Information dissemination in trees. SIAM J.Comput. 10(4), 692–701 (1981)
+    """
+    # step 0
+    if (n := len(G)) < 3:
+        return n - 1, set(G)
+
+    # step 1
+    U = {node for node, deg in G.degree if deg == 1}
+    values = {n: 0 for n in U}
+    T = G.copy()
+    T.remove_nodes_from(U)
+
+    # step 2
+    W = {node for node, deg in T.degree if deg == 1}
+    values.update((w, G.degree[w] - 1) for w in W)
+
+    # step 3
+    while len(T) >= 2:
+        # step 4
+        w = min(W, key=values.get)
+        v = next(T.neighbors(w))
+
+        # step 5
+        U.add(w)
+        W.remove(w)
+        T.remove_node(w)
+
+        # step 6
+        if T.degree(v) == 1:
+            # update t(v)
+            values.update({v: _get_max_broadcast_value(G, U, v, values)})
+            W.add(v)
+
+    # step 7
+    v = nx.utils.arbitrary_eleme
```
