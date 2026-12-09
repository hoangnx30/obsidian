# Kruskal's Minimum Spanning Tree Algorithm

Kruskal's algorithm, similar to Prim's algorithm, is another algorithm for finding the minimum spanning tree in an undirected weighted graph. Kruskal's is also a greedy algorithm that works better on sparse graphs. while Prim's works better on denser graphs.

### The idea

Kruskal's algorithm works by sorting the edges in increasing (or rather non-decreasing) order of weights; then, starting with an initially empty tree, considers all edges, and adds the edge with the minimum weight to our MST, if it does not result in a cycle. Kruskal's will discard an edge if it results in a cycle.

### Cycle Detection

Kruskal's makes use of the union-find data structure to detect if adding an edge would result in a cycle. Recall that union-find data structure operates on disjoint sets. It does so by keeping track of the parent of each vertex and if the two vertices we are trying to union have the same parent, it returns false since there is a cycle.

Of course, at any point there will be multiple valid spanning trees, which can occur if multiple edges have the same weight. It does not really matter which one we pick as all of them will lead to the same cost. Although, the resultant tree might look different.

> The visual below demonstrates the process of building the minimum spanning tree from the graph with blue edges. The red edges denote that the graph is a spanning tree. The white check-marks represent valid spanning trees and the red Xs represent invalid spanning trees, i.e. there is a cycle.

![img](https://imagedelivery.net/CLfkmk9Wzy8_9HRyug4EVA/0c41bac7-ece7-4a4c-8ce8-e3f995fc4c00/sharpen=1)

### Implementation

We can borrow the same idea from Prim's and use a minHeap to always get the next smallest weight. We don't need to build an adjacency list because we are not concerned about picking the next smallest weight of the connected components but rather the smallest weight of all vertices. As such, we fill our heap with `weight`, where `weight` represents the cost to get from `n1` to `n2`. Then, we can instantiate our `UnionFind` class (we are using the code we built in our Union-Find chapter) where we initialize all vertices pointing to themselves. We can then repeatedly pop from our heap and if we can union the popped vertices, we will append them to our `mst` list. Otherwise, we will continue to the next element in the heap. We will continue this until `len(mst) < n - 1` since there are `n-1` edges.

```javascript
const PriorityQueue = require('priority-queue-js');

// Given a list of edges of a connected undirected graph,
// with nodes numbered from 1 to n,
// return a list edges making up the minimum spanning tree.
function minimumSpanningTree(edges, n) {
    let minHeap = new PriorityQueue({
        comparator: (a, b) => a[0] - b[0]  // min heap based on weight
    });
    for (let edge of edges) {
        let {n1, n2, weight} = edge;
        minHeap.queue([weight, n1, n2]);
    }

    let unionFind = new UnionFind(n);
    let mst = [];
    while (mst.length < n - 1) {
        let [weight, n1, n2] = minHeap.dequeue();
        if (unionFind.union(n1, n2) == false) {
            continue;
        }
        mst.push([n1, n2]);
    } 
    return mst;
}
```

### Time Space Complexity

The difference between Kruska'ls and Prim's is that in Kruskal's, we are using the Union-Find data structure. Still, we are making use of a min-heap which gives us $E$ edges to add in the worst case. To add/remove, the heap takes $O(logV2)$ time, which can be reduced to $O(logV)$, using the log power rule. This gives us a total time complexity of $O(E logV)$, where $V$ is the number of vertices.

The memory complexity will be $O(E)$, where $E$ is the number of edges.