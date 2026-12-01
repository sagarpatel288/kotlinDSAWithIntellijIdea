# Does Bidirectional Dijkstra's algorithm work if it stops when both the searches find (discover) a vertex?

* Discovery is like a draft, and process is permanent.
* Discovering a vertex means inserting a vertex to a priority queue after the edge relaxation.
* Processing a vertex means extracting from the priority queue.
* Processing happens after the discovery.
* Discovery alone is an incomplete step.
* Only when we extract the vertex, we get the final shortest distance from the source (or from the target).
* So, if the Bidirectional Dijkstra's algorithm stops after discovering a vertex, it does not work.

# Does Bidirectional Dijkstra's algorithm process every single node?

* No.
* The Bidirectional Dijkstra's algorithm follows the shortest tentative distance.
* In fact, not every vertex on every shortest path is necessarily processed.
* And we don't even try to find another shortest path.
* If there are two shortest paths with exactly the same value exist, the algorithm processes only one of them.
* In fact, the algorithm may not even process all the vertices of the shortest path itself.
* As soon as the algorithm meets the stop condition, it does not continue the exploration.
* So, it is possible that before we discover, or process all the vertices of the shortest path, the algorithm stops.

# Can we replace the Bidirectional Dijkstra with Breadth-First-Search if we keep everything else the same?

* No.
* The objective of BFS is to cover the entire graph, and not the shortest path between a source and a target.
* BFS does not follow the shortest tentative path.
* It does not have any particular order.
* It focuses on the total vertices and edges, not on the weights.
* Both the searches might meet via the longest path.
* And if we make BFS to progress according to the distance, we are essentially converting it into the Dijkstra's algorithm.

# How do we manage and optimize both the searches in the Bidirectional Dijkstra's Algorithm?

* As soon as we find that the distance between the source and the vertex is longer than the distance between a vertex and the target.
* This is to balance the search radius so that both the searches travel and work almost the same.
* We don't want one search work far more than the other.

# What is the preferable characteristics of a heuristic function?

* An admissible heuristic function (or value) never overestimate the actual distance.

# Does A* only discover edges of the shortest path?

* No.
* It might discover a few edges here and there, maybe away from the shortest path.
* But it does not process it.
* As soon as it finds the deviation, it aligns, stabilizes, and moves back towards the shortest path.
* In technical terms, it relaxes (discovers) all the outgoing edges of some vertex, `v`.
* But it only processes (extracts) the most tentative (promising, cheaper, smaller) one.
* The algorithm stops before it gets the chance to process the expensive edges.

# If the potential function of the forward search is admissible and consistent, but the potential function of the backward search is constant (0), does it work for the A* algorithm?

* No.
* Because it makes the overall estimate wrong.
* Two parts (searches) make one complete path.
* Both the parts (searches) must match, mirror, and be compatible with each other.
* Otherwise, it does not work.

# Can an augmented graph be smaller than the original graph in the contraction hierarchy?

* Yes, it is possible.
* A good shortcut removes more edges.
* And we may find many such shortcuts.
* So overall, we get a smaller-sized (reduced-sized) augmented graph.

# Can we stop the query phase of the contraction hierarchy as soon as both the searches process a common vertex?

![065bidirectionalDijkstraOrder.webp](../../../../../../assets/images/03graph/courses/uc/module06advancedShortestPathProject/part01BidirectionalDijkstra/065bidirectionalDijkstraOrder.webp)

* Maybe, not necessarily.
* When both the searches process a common vertex, we find a complete path.
* But it doesn't have to be the shortest one.
* We might get a better (even shorter) path later.
* This is because a vertex that does not form the shortest path, but is equally far away (distanced) from each search.
* Then, it will be commonly processed before the vertex that forms the shortest path.
* Because a common vertex that forms the shortest path can be closer to one search but far away from the other.
* It means that the other search will process it later.
* If we stop as soon as we find the first commonly processed vertex, it would mean that we stop as soon as we find a complete path.
* We stop based on the stop condition that checks the shortest complete path found so far. 
* We stop only when we find that the current complete path exceeds the current shortest path.

# What are the minimum required information that we need to store to determine the shortest path in contraction hierarchy preprocessing?

* We need the list of edges (incoming and outgoing) to traverse the graph (Used by Bidirectional Dijkstra in query phase).
* Uncontracted neighbors, because that's what the query phase will use to inspect the outgoing edges.
  * We can find the shortcuts on the fly using the witness search on (between) the uncontracted neighbors.
  * That will also help us find the shortcut cover.
  * Based on the shortcuts, we can find the edge difference.
  * Because we have the added shortcuts, incoming and outgoing edges.
  * So, we store some information that says whether a particular vertex is contracted or not.
  * For that, we inspect edges of the vertex and for each neighbor, we check the stored information.
  * This way, we find contracted neighbors.
* Levels of each vertex. 
  * We can calculate the level of the vertex every time we contract a vertex.
  * When we contract a vertex `v`, the level of the neighbor `u` becomes: `max( L(u), L(v) + 1)`.
  * Because `u` can be either before or after `v`.
