# Topological Sort

## The idea

Topological sort is a way of sorting a directed acyclic graph (DAG) such that each node comes before its dependent nodes. A simple example of this is university courses. There are some courses that can be taken without any pre-requisites and then there are those that have pre-requisites, i.e. you cannot take them unless you have taken other courses first.

In other words, some courses can be taken independent of other courses and others have to be taken in a specific order. We can represent this scenario using a DAG, where the edges represent the dependencies between the courses.

So, if we have node `C` and it has node `A` and `B` as its dependents, `A` and `B` will appear before `C` in the topological ordering. What order they appear in is not important unless `A` and `B` also have a dependency on each other.

### Example

Suppose we are given the following directed acyclic graph (DAG). The topological ordering for this graph would be `A,B,C,D,E,F`. Notice that each node appears before its dependent node.

![img](https://imagedelivery.net/CLfkmk9Wzy8_9HRyug4EVA/979ba7fc-3450-4996-bf3a-0c017a362900/sharpen=1)

This is a rather simple example. We mentioned previously that topological sort works on acyclic graphs. What if we had a cycle in our graph? Let's take a slight modification of the graph above and apply the same concept to it. In this case, we have an edge coming out of `E`, going into `A`. The order would be: `E,A,B,C,D,E,F`. This actually contradicts the idea of topological sort since it is not possible to have `E` before `A`, and also after `A`. This would be like saying to take course `A`, you must take course `E` first, but to take course `E`, you must take course `A` first - it is a cycle.

![img](https://imagedelivery.net/CLfkmk9Wzy8_9HRyug4EVA/1b1bad76-1649-40ee-233b-910011fe2800/sharpen=1)

Even if there are no cycles allowed, topological sort will still work on disconnected graphs. If we have two connected components in a graph, the ordering in which we place the vertices of the individual disconnected components does not matter as they are independent of each other. The graph below has two connected components and one possible valid ordering could be `A,B,C,D,E,F,G,H`.

![img](https://imagedelivery.net/CLfkmk9Wzy8_9HRyug4EVA/88ea38b8-9630-498d-91f7-225930f2a100/sharpen=1)

### The algorithm

To traverse the graph, we can make use of either BFS or DFS. In our case, we will be using recursive DFS. The question here is what will be our base case? Taking a look at our graph, it looks like we want to return when we reach `F`. However, this way, we will end up visiting `F` twice because `F` can be reached from `D`, but also from `E`, i.e. `D->F`, `E->F`. To avoid this, we can make use of a hashset, `visit`, to keep track of the visited nodes. This will result in the order `A,B,D,F,C,E,G,H`, which happens to be the wrong order. The issue here is that `F` appears before `C` and `E`, but `F` is dependent on both `C` and `E`.

We want to find a way so that we can visit `C` and `E` before we visit `F`. There are two common techniques that we can use to solve this issue.

1. Reverse the edges of the graph and run a post-order traversal. Recall that post-order traversal is: `left, right, root`. This will give us the correct topological order, which is shown below.

> The numbers next to the vertices represent the order in which they are visited.

![img](https://imagedelivery.net/CLfkmk9Wzy8_9HRyug4EVA/40240193-f335-4b36-143a-e73dad2db000/sharpen=1)

1. Instead of reversing the graph, perform a post-order traversal and reverse the resultant array instead. This saves us from reversing the graph and still gives us the correct topological order.

![img](https://imagedelivery.net/CLfkmk9Wzy8_9HRyug4EVA/0bac9520-18d8-4610-2a34-6cc499216400/sharpen=1)

### Topological Sort without a known start point

In the examples above, we talked about graphs where we knew which vertices were the "head" of the connected components. However, most problems are not so convenient. Still, as long as we have a list of every vertex in the input graph, we can solve the problem. Instead of performing DFS starting from "head" (or source vertex) of each component, we will instead run it on every single vertex of each component in the order they appear in.

Suppose the first four vertices show up in the order `B,C,H,A`. In this case, we can just perform post-order DFS one vertex at a time. We can visit neighbors of `B`, then neighbors of `C` and finally neighbors of `H` and `A`. By the time we visit the other nodes, we will have already visited them or their neighbors, so we can simply return. This would look like the following.

![img](https://imagedelivery.net/CLfkmk9Wzy8_9HRyug4EVA/eee42f17-9d1e-4118-5873-168621124100/sharpen=1)

### Implementation

Let's assume that we are given a directed acyclic graph and we want to return the topological order. First, we will build our adjacency list using our given array of edges. To store our topological ordering, we can use a list, `topSort`, and a `visit` hashset to avoid re-visiting the same vertex twice. We can perform our DFS and return the `topSort` list with the topological order.

#### DFS

Though a helper function, the `dfs` function is what builds our list. We can pass in `src`, which denotes the current node we are on. `adj`, which represents the adjacency list and allows us to go through the neighbors. `visit`, and `topSort` list, which is what we will return in the end. If the current node, `src` is already in the `visit` hashset, we can return. Otherwise, we will add it to `visit` and perform `dfs` on its neighbors. After performing `dfs`, we can append the `src` to our `topSort`.

```javascript
// Given a directed acyclical graph, return a valid
// topological ordering of the graph. 
function topologicalSort(edges, n) {
    let adj = new Map();
    for (let i = 1; i < n + 1; i++) {
        adj.set(i, new Array());
    }
    for (let edge of edges) {
        let src = edge[0], dst = edge[1];
        adj.get(src).push(dst);
    }

    topSort = new Array();
    visit = new Set();
    for (let i = 1; i < n + 1; i++) {
        dfs(i, adj, visit, topSort);
    }
    topSort.reverse();
    return topSort;
}

function dfs(src, adj, visit, topSort) {
    if (visit.has(src)) {
        return;
    }
    visit.add(src);

    for (let neighbor of adj.get(src)) {
        dfs(neighbor, adj, visit, topSort);
    }
    topSort.push(src);
    return;
}
```

#### Cyclical Path

What if we were not guaranteed that the graph was acyclic? How would we go about adding some cycle detection to our graph? We can declare another hashset, `path`, which will keep track of the current path in our DFS. Just like `visit`, we will add vertices to our `path`. Then, once we pop from the recursion stack of a path in the graph, we will also pop from our `path`. If we visit the same vertex along a path twice, we can return false since this means our graph has a cycle.

### Closing Notes

In the introduction we mentioned that one application of topological sort is course pre-requisites.

The graph below is a concrete example of this, where A = Algebra, C = Chemistry, E = English, and P = Physics. The topological order makes sense because you are required to take Physics I before taking Physics II, so on and so forth.

![img](https://imagedelivery.net/CLfkmk9Wzy8_9HRyug4EVA/35b193ed-f333-4de4-46f9-69ee1c5f8500/sharpen=1)

### Suggested Problems
1. [Course Schedule](https://neetcode.io/problems/course-schedule/question?list=neetcode150)
2. [Course Schedule II](https://neetcode.io/problems/course-schedule-ii/question?list=neetcode150)
3. [Course Schedule IV](https://neetcode.io/problems/course-schedule-iv/question?list=neetcode150)
4. [Alien Dictionary](https://neetcode.io/problems/foreign-dictionary/question?list=neetcode150)