Having already covered BFS, we will now cover another shortest path algorithm - Dijkstra's algorithm. The downside of using BFS is that it only works when the graph is unweighted - i.e. where the default weight of each edge is 11.

If we are given the following unweighted graph: `edges = [[A,B], [A,C], [B,D], [C,B], [C,D], [C,E], [D,E]]`, and are asked to find the shortest path from `A` (source node) to `D` (destination node), we can apply classic BFS and keep adding the weights until we get to `D`.

Because all the weights are the same, BFS gives the shortest path in terms of the amount of vertices we visit. However, this fails when we have different weights for different edges as shown below.

![img](https://imagedelivery.net/CLfkmk9Wzy8_9HRyug4EVA/1dad3ca2-1b38-4391-578f-a3e790386400/sharpen=1)

Dijkstra's algorithm is used to find the shortest path to all nodes in a weighted graph. It is similar to BFS, except it operates on weighted graphs. Because Dijkstra's algorithm operates on different weights, it will prioritize finding the shortest path such that the path to each destination is the "lightest".

In other words, BFS does not revisit nodes but Dijkstra will, if it finds a shorter path (in terms of weight).

### The setup

Suppose we are faced with the following question:

> Q: Starting from A, find the length of the shortest path to every other node.

Given the previous weighted graph, and a source vertex, `A`, we want to find the shortest paths from `A` to every other vertex in our graph. It should be noted that when we say "shortest", it means "lightest", i.e. paths that have the smallest total weight (the sum of the weight for the edges on the path).

Starting from `A`, the shortest path to reach `C` is `A -> C`, with a weight of `3`. And, this is guaranteed to be the shortest path. This makes sense because `A -> B` costs `10`, so even if there was a path to `C` through `B`, it would never be less than `4`. This only works if we have no negative weights. The visual below demonstrates the graph, `edges = [[A,B,10], [A,C,3], [B,D,2], [C,B,4], [C,D,8], [C,E,2], [D,E,5]]`, and the numbers under the letters denote the shortest path to that vertex.

![img](https://imagedelivery.net/CLfkmk9Wzy8_9HRyug4EVA/7d2b9f24-92b2-4bdd-7f1f-0eeafafdc800/sharpen=1)

#### Walk-through of Dijsktra's algorithm

Let's go over how we came to the above result. Since `A` is the source vertex, and no self-loop, distance from `A` to `A` is 00. From `A`, we can take `A -> B` (10) and `A -> C` (3). From `B` and `C`, we can take `B -> D` (2), `C -> B` (4), `C -> E` (2), `C -> D` (8).

- For `B`, we can update our shortest path to 77 since `B` can be reached through `C` 3+4=7<103+4=7<10.
- The only way to reach `C` is `A -> C`, so shortest path to `C` is 33.
- `D` can be reached through `A -> B`, `A -> C -> B` or `A -> C`. The shortest path is `A -> C -> B -> D`, i.e. 3+4+2=93+4+2=9.
- `E`'s shortest path is `A -> C -> E`, i.e. 3+2=53+2=5. Other valid paths to `E` are `A -> B -> D -> E`, `A -> C -> D -> E`, and `A -> B -> D -> E`.

> Dijkstra's algorithm is a classic example of a greedy algorithm. A greedy algorithm makes the optimal choice at each step, meaning it selects the best option available at each step. In this case, the smallest weight.

### Implementation

Since we are choosing the path with the minimum weight, a min-heap is the perfect data structure here. Each "node" in the min-heap will contain the node letter and the cost associated with that node, like `<cost, node>`.

> Notice that cost is the first element in the tuple. This is because we want to sort the min-heap by the cost.

Since we are optimizing for the shortest path, it might be the case that we have to add the same vertex many times to get the shortest possible path. We will also declare a hashmap to map our vertices and their respective shortest paths.

> The visual below demonstrates the step-by-step process of how the min-heap implementation works to find the shortest path. We always pop the node with the lowest cost.

![img](https://imagedelivery.net/CLfkmk9Wzy8_9HRyug4EVA/d620c4ce-5017-4c62-6e53-55fb39c2d600/sharpen=1)

The code implementation of Dijkstra is rather simple. Firstly, given a pair of `edges`, we want to build an adjacency list so that we can traverse the graph. `adj` represents this adjacency list. We will initialize our list with the source `s` vertex, `d` (destination) and `w` (weight). This part connects all of the vertices together with their weights.

We then use another hashmap `shortest`, which contains our vertices and their respective shortest paths. This is what we will return. We will then add our `src` to our `minHeap` and its weight, `0`. We will then run a while loop until our `minHeap` is empty. Because it is a min-heap, we will always be popping the edge with the smallest weight. If we have already visited a vertex, i.e. it has been popped before, we will skip this vertex. Otherwise, we will visit all the neighbors of the popped vertex, and if the neighbor is unvisited, we add it to our `minHeap`, with its respective weight. In this particular implementation, `shortest` will only return once we have exhausted the `minHeap`, even if it requires skipping the vertices.

```javascript
const { PriorityQueue } = require('@datastructures-js/priority-queue');

class Solution {
    /**
     * Implementation for Dijkstra's shortest path algorithm
     * @param {number} n Number of nodes in the graph
     * @param {number[][]} edges List of edges [src, dst, weight]
     * @param {number} src Source node
     * @returns {Object} Shortest distances from source node to other nodes
     */
    shortestPath(n, edges, src) {
        const adj = {};
        for (let i = 1; i < n + 1; i++) {
            adj[i] = [];
        }

        for (const [s, d, w] of edges) {
            adj[s].push([d, w]);
        }

        const shortest = {};
        const minHeap = new PriorityQueue((a, b) => a[0] - b[0]);
        minHeap.enqueue([0, src]);

        while (!minHeap.isEmpty()) {
            const [w1, n1] = minHeap.dequeue();
            if (shortest.hasOwnProperty(n1)) {
                continue;
            }
            shortest[n1] = w1;

            for (const [n2, w2] of adj[n1]) {
                if (!shortest.hasOwnProperty(n2)) {
                    minHeap.enqueue([w1 + w2, n2]);
                }
            }
        }
        return shortest;
    }
}
```

Expand

## Time Complexity

The time complexity for this algorithm can be written as O(E logE)O(E logE), where EE is the number of edges. Recall that in the worst case, each vertex is connected to the other, i.e. V2V2. In the worst case, we might have every single edge inside of our heap. Since insertion and removal from a heap is lognlogn, this gives us a total of O(E logE)O(E logE).

## Closing Notes

You might have noticed that the graph we were operating on does not contain any negative weights. This is actually one of the weaknesses of Dijkstra. It cannot handle negative weights. This makes sense because in the graph above, we assumed that there couldn't exist a path to `C` through `A -> B` because `A -> C = 3` and `A -> B = 10`. Knowing that `A -> B` is "heavier" than `A -> C`, a shorter path to `C`, through `B` is not possible under Dijkstra. However, what if we have a negative weight such that we could find a path to `C` even shorter than 33? For this, there is another algorithm - Bellman-Ford Shortest Path Algorithm. We will not cover this algorithm in our course but here is a [NeetCode Youtube video](https://youtu.be/5eIK3zUdYmE) that explains it, if that is something that interests you.

### Suggested Problems
1. [Network Delay Time](https://neetcode.io/problems/network-delay-time/question?list=neetcode150)
2. [Swim In Rising Water](https://neetcode.io/problems/swim-in-rising-water/question?list=neetcode150)
3. [Path with Maximum Probability](https://neetcode.io/problems/path-with-maximum-probability/question?list=neetcode150) 