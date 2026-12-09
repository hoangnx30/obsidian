
# Prim's Minimum Spanning Tree Algorithm

Prim's algorithm is used to find a spanning tree with the minimum cost. Similar to Dijkstra, Prim's is also a greedy algorithm and works on weighted undirected graphs.

But, what is a spanning tree? If we are given a graph GG, a spanning tree is a subset of edges from GG where the total weight of the edges is minimized. So, it is similar to Dijkstra in the sense of minimizing the cost.

Recall that by definition a tree is a connected graph, the same is true for a minimum spanning tree. However, a tree cannot have any cycles. This means that if GG has nn nodes, our minimum spanning tree will have at most n−1n−1 edges.

### The idea

GG could have multiple valid minimum spanning trees with the same cost. So, given GG, how do we go about finding the minimum spanning tree? We will start with an empty spanning tree and and at each vertex, we pick the connected vertex with the smallest weight, among all of its neighboring vertices. When we reach n−1n−1 edges, we can stop our algorithm. In the visual below, for the MST, we start at vertex `A`, where the minimum cost of the connected component is 11 `A->B`, after which we have 22 `B->C`, which gives us n−1n−1 edges and a minimum cost of 33. The spanning tree at the bottom of the visual is another valid spanning tree but it is not a minimum cost spanning tree.

![img](https://imagedelivery.net/CLfkmk9Wzy8_9HRyug4EVA/5a631466-6be0-48b8-05bd-3e3bc78ead00/sharpen=1)

> One application of the minimum spanning tree is a road network among cities. Using the example above, if we wanted to connect city A, B and C together, it can be done so using the concept of a MST.

### The Algorithm

Suppose we are asked to find the minimum spanning tree for a graph. Similar to Dijkstra, finding the next connected component with the minimum cost can be done using a min-heap. Each heap node will have `<weight, n1, n2>`, where `weight` represents the cost from `n1` to `n2` vertices. To avoid cycles, and keep track of the number of nodes, we can use a hashset named `visit`. We will then build our `mst` from scratch, adding one edge at a time. There are three different conditions we can use to terminate the execution of the algorithm:

1. Keep popping from the min-heap until it becomes empty
2. Stop once `visit.size() == n`, i.e. we have visited all of the nodes
3. Keep track of number of edges in our MST. When our edges reach n−1n−1, we can stop the algorithm

> In the visual below, we build one of the valid MST from scratch given the graph shown in blue edges. Notice that in this implementation, we stop the algorithm once we have our valid MST, regardless of the state of our min-heap.

![img](https://imagedelivery.net/CLfkmk9Wzy8_9HRyug4EVA/8bb6d4b9-5a66-48a2-7263-5234c6910a00/sharpen=1)

#### Code implementation

If we are given an array of `edges`, we will have to build an adjacency list. Since our graph is undirected, we must append our source to the destination and our destination to the source. `adj` is a hashmap where the key is every vertex in the graph, and it maps to a list of its respective neighboring vertices and their respective weights.

```javascript
import { MinPriorityQueue } from '@datastructures-js/priority-queue';

// Given a list of edges of a connected undirected graph,
// with nodes numbered from 1 to n,
// return a list edges making up the minimum spanning tree.
function minimumSpanningTree(edges, n) {
    let adj = {};
    for (let i = 1; i < n + 1; i++) {
        adj[i] = [];
    }
    for (let edge of edges) {
        let {n1, n2, weight} = edge;
        adj[n1].push([n2, weight]);
        adj[n2].push([n1, weight]);
    }

    ...
}
```

In our `minHeap`, we will push the weight (key of our minheap), the source and the neighbor of that source. We can use a list `mst`, which will keep track of all the edges in our spanning tree. `set()`, which allows us to keep track of the visited nodes. Then, while our `visit<n`, we will pop from our heap, which gives us the `weight`, `n1` (source) and `n2` (neighbor of `n1`) and if we have already visited `n2`, we can skip it and continue to the next element in the heap. Otherwise, we will add `n1` and `n2` to our `mst` and mark `n2` as visited. We will then visit the neighbors of `n2` and push to our `minHeap`. Once `len(visit) == n`, we will have all the edges for a MST and can return `mst`.

```javascript
const PriorityQueue = require('priority-queue-js');

// Given a list of edges of a connected undirected graph,
// with nodes numbered from 1 to n,
// return a list edges making up the minimum spanning tree.
function minimumSpanningTree(edges, n) {
    let adj = {};
    for (let i = 1; i < n + 1; i++) {
        adj[i] = [];
    }
    for (let edge of edges) {
        let {n1, n2, weight} = edge;
        adj[n1].push([n2, weight]);
        adj[n2].push([n1, weight]);
    }

    // Initialize the heap by choosing a single node
    // (in this case 1) and pushing all its neighbors.
    let minHeap = new PriorityQueue({
        comparator: (a, b) => a[0] - b[0]  // min heap based on weight
    });
    for (let neighbor of adj[1]) {
        let node = neighbor[0], weight = neighbor[1];
        minHeap.queue([weight, 1, node]);
    }
    let mst = [];
    let visit = new Set();
    visit.add(1);
    while (visit.size() < n) {
        let [weight, n1, n2] = minHeap.dequeue();
        if (visit.has(n2)) {
            continue;
        }
        mst.push([n1, n2]);
        visit.add(n2);
        for (let pair of adj[n2]) {
            let [neighbor, weight] = pair;
            if (!visit.has(neighbor)) {
                minHeap.queue([weight, n2, neighbor]);
            }
        }
    } 
    return mst;
}
```

Expand

## Time Complexity

Since the algorithm is so similar to Dijkstra's algorithm, the time complexity will be the same - O(E logV)O(E logV), where EE is the number of edges and VV is the number of vertices.

The space complexity is O(E)O(E) since our hashset grows linearly to the number of edges our graph has.

## Closing Notes

Prim's algorithm does not work on disconnected graphs is because there is no way to create a spanning tree with a disconnected graph. Even if there are two components within a disconnected graph, we can only find the spanning tree for each individual component.

### Suggested Problems
1. [Min Cost to Connect All Points](https://neetcode.io/problems/min-cost-to-connect-points/question?list=neetcode150)
2. [Find Critical and Pseudo Critical Edges in Minimum Spanning Tree](https://neetcode.io/problems/find-critical-and-pseudo-critical-edges-in-minimum-spanning-tree/question?list=neetcode150)