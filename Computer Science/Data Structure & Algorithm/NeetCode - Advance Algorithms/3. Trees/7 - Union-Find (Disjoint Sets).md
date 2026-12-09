
Union-Find is a useful tool for keeping track of nodes connected in a graph and detecting cycles in a graph. Of course, we can achieve this with DFS as well by using a hashset, however this is only efficient when there is a static graph. If we are adding edges overtime, that makes the graph dynamic, and Union-Find is a better choice.

## Disjoint sets

Union-Find operates on disjoint sets. Let's briefly go over them.

Disjoint sets are sets that don't have any element(s) in common. Formally, two disjoint sets are sets whose intersection is the empty set. Suppose we have two sets, `S1 = {1,2,3}` and `S2 = {4,5,6}`. `S1` and `S2` are referred to as disjoint sets, while two sets, `S3 = {1,2,5}`, and `S4 = {5,6,7}` are not disjoint.

Union-Find operates on disjoint sets. If we want to perform a union of two vertices, we need to ensure that those vertices belong to disjoint sets.

## Concept

Suppose that we are given an array of edges, `edges: [1,2], [4,1], [2,4]`, which represents a graph. Here, each array in `edges` is an undirected, connected pair of vertices, i.e. `1` is connected to `2`.

Our task is to determine if this graph contains a cycle. We can solve this with Union-Find.

Union-Find is referred to as a "forest of trees". Initially, each vertex stands by itself, and for each vertex, we want to store the pointer to its parent. Since we have not connected them yet, each node is a parent to itself, i.e. points to itself.

![img](https://imagedelivery.net/CLfkmk9Wzy8_9HRyug4EVA/361f46bc-4999-4e55-65d1-85f114129600/sharpen=1)

Next, we go through the edges to connect the vertices. We start with the first edge, `[1,2]`.

Since `2` is connected to `1`, we can select it to be the child of `1`. Here, it does not matter which vertex is the parent and which vertex is the child. However, this order starts to matter when the two components we are trying to union have different heights, also referred to as the rank. If you are confused about this part, don't worry, we will expand on this soon.

The Union-Find data structure, has two operations. The Find operation and the Union operation. We want to ensure that we are not connecting vertices that are part of the same component. So, given a vertex, `n`, the find operation finds the parent of `n`. We can then use this in the union operation to join vertices together.

## Implementation

To implement Union-Find, we can have a `UnionFind` class. Within the constructor we can instantiate our `parent` hashmap and our `rank` hashmap. Alternatively, we can often use arrays to store the parents and ranks as well.

### The initial setup

```javascript
class UnionFind {

    constructor(n) {
        this.par = new Map();
        this.rank = new Map();

        for (let i = 1; i < n + 1; i++) {
            this.par.set(i,i);
            this.rank.set(i,0);
        }
    }
}
```

### Find

Our `find` function will accept a vertex `n` as an argument and return its root parent. We can use our `parent` hashmap where the key is the vertex and the value is the parent.

By traversing up the tree, we can find the root parent. If a vertex is a parent to itself, then it is the root parent.

If two vertices have the same root parent, then they are already apart of the same connected component. If they have different parents, they are part of different connected components.

##### Path Compression

As we are performing union on a large number of vertices, it can end up creating a pretty long chain, similar to a long linked list.

However, we can reduce the amount of these steps by traversing up two vertices at a time instead of one. This would mean that when we are going up the tree, we can set the parent of each node to be the root parent. This process is called **path compression**.

We can do this recursively.

```javascript
find(x) {
    if (x !== this.parent[x]) {
        this.parent[x] = this.find(this.parent[x]);
    }
    return this.parent[x];
}
```

The line `self.parent[n] = self.find(self.parent[n])` is performing the path compression. It is updating the parent of the given vertex to point to the root parent.

### Union

The union function takes two vertices and determines if a union can be performed.

1. If the two vertices share the same root parent, a union cannot be formed and we can return false.
2. If the two vertices, call them `n1` and `n2`, have parents `p1` and `p2` respectively, and `p1`'s rank is higher than `p2`, `p2` is the child to `p1`.
3. Conversely, `p1` is the child to `p2` if `p2`'s rank is higher than `p1`. If the rank/height of `p1` and `p2` are equal, we can set `p2` to be the parent of `p1` and increment the rank by 1.

```javascript
union(n1, n2) {
    let p1 = this.find(n1), p2 = this.find(n2);
    if (p1 == p2) {
        return false;
    }

    if (this.rank.get(p1) > this.rank.get(p2)) {
        this.par.set(p2, p1);
    } else if (this.rank.get(p1) < this.rank.get(p2)) {
        this.par.set(p1, p2);
    } else {
        this.par.set(p1, p2);
        this.rank.set(p2, this.rank.get(p2) + 1);
    }
    return true;
}
```

The below visual demonstrates the find and the union function given `edges = [1,2], [4,1], [2,4]`. Notice that we connect 2 to 1, then we connect 4 to 1 because 1 has a higher rank. But, when we reach `[2,4]`, `2`'s parent is `1` and `4`'s parent is also `1`, meaning they belong to the same connected component, i.e. there is a cycle.

![img](https://imagedelivery.net/CLfkmk9Wzy8_9HRyug4EVA/3459bbfd-9b91-4eba-8467-917697776a00/sharpen=1)

## Time Space Complexity

In the naive case, the `find` function will result in $O(n)$ because it is possible that the tree is just a chain like a linked list and we have to traverse every single node.

By implementing union by rank and path compression, we get a time complexity of $\alpha(n)$, where $\alpha$ is called the Inverse Ackermann function. It is assumed to be constant, $O(1)$, for nearly all input sizes.

So, if mm is the number of edges we have, then the time complexity of Union-Find is $O(m ∗ \alpha(n))$ which is assumed to be $O(m)$.

Note: You don't need to understand the [Inverse Ackermann function](https://en.wikipedia.org/wiki/Ackermann_function), just know that it is a very slow-growing function and is considered to be constant for all practical purposes.

### Suggested Problems
1. [Redundant Connection](https://neetcode.io/problems/redundant-connection/question?list=neetcode150)
2. [Accounts Merge](https://neetcode.io/problems/accounts-merge/question?list=neetcode150)
3. [Number of Connected Components In An Undirected Graph](https://neetcode.io/problems/count-connected-components/question?list=neetcode150)
4. [Longest Consecutive Sequence](https://neetcode.io/problems/longest-consecutive-sequence/question?list=neetcode150)