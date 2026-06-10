[![Review Assignment Due Date](https://classroom.github.com/assets/deadline-readme-button-22041afd0340ce965d47ae6ef1cefeee28c7c493a6346c4f15d667ab976d596c.svg)](https://classroom.github.com/a/ulyILqqB)
# Weekly Coding #9: Midnight Monster Delivery

## Summary

This program finds the cheapest delivery routes through a haunted city using Dijkstra's algorithm. The haunted city is represented as a weighted directed graph where each location is a node and each haunted road has a positive travel cost. The implementation uses a heap-based priority queue for efficient shortest-path computation.

## Approach

- **Graph Representation**: The haunted city is represented as an adjacency list using a nested dictionary. Each node maps to its neighbors and the corresponding edge weights (travel costs).
- **Priority Queue/Frontier**: A min-heap (via Python's `heapq`) stores `(cost, node)` pairs. The heap always pops the node with the smallest known cost, ensuring we process nodes in order of increasing distance from the start.
- **Relaxation**: For each neighbor of the current node, we calculate the new cost as `current_cost + edge_weight`. If this new cost is less than the previously known distance to that neighbor, we update the distance and push the neighbor onto the heap.
- **Path Reconstruction**: In `shortest_monster_delivery`, we maintain a `previous` dictionary that tracks the predecessor of each node on the shortest path. After Dijkstra completes, we backtrack from the target to the start using this dictionary and reverse the path.

## Complexity

```text
Time complexity: O((V + E) log V), where V is the number of locations and E is the number of roads.
- Each vertex is added to the priority queue at most once per incoming edge relaxation (O(E) total pushes).
- Each pop from the heap takes O(log V).
- Total: O(E log V + V log V) = O((V + E) log V).

Space complexity: O(V) extra space for distances, previous nodes, and the frontier.
- If we include graph storage, the total is O(V + E).
```

### Function Complexity

- **`monster_delivery_costs`**:
  - Time: O((V + E) log V)
  - Space: O(V)
  - Why: Runs Dijkstra's algorithm once from the start node, maintaining a distance dictionary and priority queue of size O(V).

- **`shortest_monster_delivery`**:
  - Time: O((V + E) log V)
  - Space: O(V)
  - Why: Same algorithm with an additional `previous` dictionary for path reconstruction, still O(V) space.

## Edge-Case Checklist

- [x] start equals target
- [x] target is unreachable
- [x] start node is missing
- [x] target node is missing
- [x] node has no outgoing edges
- [x] graph contains cycles
- [x] tied shortest paths
- [x] negative edge weight (rejected by validation)
- [x] zero edge weight (rejected by validation)
- [x] neighbor not listed as a graph node (rejected by validation)

## Tests I Added

The test suite includes comprehensive tests for all edge cases:
- Graph validation (negative weights, zero weights, missing neighbors)
- Delivery costs from various start nodes
- Unreachable nodes returning infinity
- Missing start/target nodes
- Cycles in the graph
- Tied shortest paths (accepts either valid path)

## Assistance & Sources

AI used? N

Other sources used:
- Python `heapq` documentation for priority queue implementation
- Standard Dijkstra's algorithm pseudocode from algorithms textbooks

## Notes for Instructor

The implementation correctly handles all specified edge cases. The `validate_haunted_map` function ensures all edge weights are positive and all neighbor nodes exist in the graph before running Dijkstra. The `shortest_monster_delivery` function gracefully handles invalid/unreachable cases by returning `(inf, [])`.