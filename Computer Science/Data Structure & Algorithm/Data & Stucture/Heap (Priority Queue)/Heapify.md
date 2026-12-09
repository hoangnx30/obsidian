
Recall that to build a binary search tree with $n$ elements, the time complexity is $O(n logn)$, because each insertion takes $O(log n)$ time and there are nn elements to insert.

If we build our heap of size nn by pushing each element one-by-one, this would also run in $O(n log n)$ time. But there is actually a more efficient algorithm known as **heapify**, which allows us to perform this operation in $O(n)$ time.

## Implementation

To build a heap we must satisfy the heap structure and order properties.

The structure property is trivial to satisfy because we can initialize an empty array and append elements to it. The order property is a bit more complex.

The order property states that the parent node must be less than or equal to its children. We can accomplish this by percolating each element down the tree until it reaches the correct position. Since the leaf nodes cannot be shifted any lower, we can skip the last level of the tree.

```javascript
heapify(arr) {
    // 0-th position is moved to the end
    arr.push(arr[0]);

    this.heap = arr;
    let cur = Math.floor((this.heap.length- 1) / 2);
    while (cur > 0) {
        // Percolate Down
        let i = cur;
        while (2 * i < this.heap.length) {
            if (2 * i + 1 < this.heap.length &&
            this.heap[2 * i + 1] < this.heap[2 * i] &&
            this.heap[i] > this.heap[2 * i + 1]) {
                // Swap right child
                let tmp = this.heap[i];
                this.heap[i] = this.heap[2 * i + 1];
                this.heap[2 * i + 1] = tmp;
                i = 2 * i + 1;
            } else if (this.heap[i] > this.heap[2 * i]) {
                // Swap left child
                let tmp = this.heap[i];
                this.heap[i] = this.heap[2 * i];
                this.heap[2 * i]  = tmp;
                i = 2 * i;
            } else {
                break;
            }
        }
        cur--;
    }
    return;
}
```

Expand

1. We calculate the index of the first non-leaf node, which is n22n​, where nn is the number of elements in the heap.
2. Starting from the first non-leaf node, we will percolate down, the exact same way we did in the `pop()` function.
3. After each iteration, we are going to decrement the index by 11 so we can perform percolate down on the next non-leaf node.
4. We will continue this process until we reach the root node.

The visual below demonstrates `heapify()` being performed on all nodes starting from index 44. The nodes in the blue rectangles are leaf nodes.

![heapify](https://imagedelivery.net/CLfkmk9Wzy8_9HRyug4EVA/ef4e44b2-100b-4f72-b18d-e244ad759500/sharpen=1)

### Max Heap Heapify

## Time Complexity

Given that there are nn nodes in a binary tree, there are roughly $n / 2$ leaf nodes and $n / 2$ non-leaf nodes.

We only percolate down the non-leaf nodes

In the example, the nodes on the 22nd level need to percolate down one level, and the nodes on the 11st level are percolating down two levels, with the root node having to percolate down all the levels. So while the number of nodes is halving each time, the number of levels needed to be percolated increases. There is a very neat mathematical summation that is formed when we add all the work together, which simplifies to O(n)O(n).

We will not be discussing the proof behind this since it is highly mathematical and it's unlikely that you will be asked to prove it in an interview.

If you are interested in learning the proof behind why there are roughly n / 2n / 2 leaf nodes, these 5 slides from [Virginia Tech](https://courses.cs.vt.edu/~cs3114/Fall09/wmcquain/Notes/T03a.BinaryTreeTheorems.pdf) are valuable.

| Operation   | Big-O Time |
| ----------- | ---------- |
| Get Min/Max | $O(1)$     |
| Push        | $O(logn)$  |
| Pop         | $O(logn)$  |
| Heapify     | $O(n)$     |
### Problem
1. [Last Stone Weight](https://neetcode.io/problems/last-stone-weight/question?list=neetcode150)
2. [K Closest Points to Origin](https://neetcode.io/problems/k-closest-points-to-origin/question?list=neetcode150)
3. [Kth Largest Element In An Array](https://neetcode.io/problems/kth-largest-element-in-an-array/question?list=neetcode150)

#heap #priority-queue #data-structure 