# Heaps Push and Pop

With heaps we can read the minimum or maximum value in constant time, $O(1)$ by simply reading the element at the first position.

However, pushing and popping from a heap is more complicated, but can still be accomplished efficiently with a time complexity of O(log n)O(log n).

## Push

Taking the same binary heap from before: `[14,19,16,21,26,19,68,65,30,null,null,null,null,null,null]`, let's say we wish to push `17`. We also need to make sure that we maintain our structure and order property.

Since a binary heap is a complete binary tree, and we are required to fill nodes in a contigious fashion, pushing `17` should happen at the 1010th index. However, this might violate the min heap property.

This can be resolved by bubbling or percolating the element up the tree until it reaches the correct position.

1. We start by comparing `17` with its parent, which is `26`.
2. We must ensure that all the descentants of every node are greater than the node itself. Since `17` is less than `26`, we swap the two.
3. We then compare `17` with its new parent, which is `19`.
4. Since `17` is less than `19`, we swap the two.
5. Lastly, we compare `17` with its new parent, which is `14`.
6. Since `17` is greater than `14`, we stop the percolation (also known as bubbling or shifting) process.

The resulting min-heap would look like the following.

![dsa-heaps-pushandpop](https://imagedelivery.net/CLfkmk9Wzy8_9HRyug4EVA/62bed605-429f-4c70-6eeb-5d88328c7300/sharpen=1)

```javascript
push(val) {
    this.heap.push(val);
    let i = this.heap.length - 1;

    // Percolate up
    while (i > 1 && this.heap[i] < this.heap[Math.floor(i / 2)]) {
        let tmp = this.heap[i];
        this.heap[i] = this.heap[Math.floor(i / 2)];
        this.heap[Math.floor(i / 2)] = tmp;
        i = Math.floor(i / 2);
    }
}
```

> The "//" indicates taking the floor of the resulting answer so we can round down, e.g. 5.55.5 becomes 55 since indices are whole numbers.

Since we know the tree will always be balanced, the time complexity of the push operation is $O(log n)$.

### Max Heap Push

---

## Pop

Recall that when we pop from a heap, we are removing the value with the highest priority.

### The obvious way

Popping from a heap is more complicated than the push operation. One way that you might have already thought about is pop the root node and replace it with `min(left_child, right_child)`. The issue here is that while the order property is intact, we have violated the structure property. Taking the tree from before, popping `14`, and swapping it with `16` - `min(left_child, right_child)` would require `19` to replace `16`. Now, level 22 has a missing node i.e `19` is missing a left child.

### The correct way

The correct solution is very clever.

1. We read the root element since it is the element we wish to pop.
2. Next, we take the right-most node of the last level and swap it with the root node.
3. We have now maintained the structure property, but the order property is violated.
4. To fix the order property, we have to make sure that `30` finds its place.
5. To do so, we will continously swap `30` with `min(left_child, right_child)` until it reaches the correct position, i.e. both of it's children are greater than or equal to `30`.
6. We swap `30` with `16`, then `19` with `30`. The resulting tree will look like the following.

![dsa-heaps-pushandpop](https://imagedelivery.net/CLfkmk9Wzy8_9HRyug4EVA/23b73f5b-7048-42eb-f149-f36ff861ed00/sharpen=1)

```javascript
pop() {
    if (this.heap.length == 1) {
        // Normally we would throw an exception if heap is empty.
        return -1;
    }
    if (this.heap.length == 2) {
        return this.heap.pop();
    }

    let res = this.heap[1];
    // Move last value to root
    this.heap[1] = this.heap.pop();
    let i = 1;
    // Percolate down
    while(2 * i < this.heap.length) {
        if (2*i + 1 < heap.length &&
        this.heap[2 * i + 1] < this.heap[2 * i] &&
        this.heap[i] > this.heap[2 * i + 1]) {
            // Swap right child
            let tmp = this.heap[i];
            this.heap[i]= this.heap[2 * i + 1];
            this.heap[2 * i + 1] = tmp;
            i = 2 * i + 1;
        } else if (this.heap[i] > this.heap[2 * i]) {
            // Swap left child
            let tmp = this.heap[i];
            this.heap[i] = this.heap[2 * i];
            this.heap[2 * i] = tmp;
            i = 2 * i;
        } else {
            break;
        }
    }
    return res;
}
```

Expand

The pseudocode shown above might seem daunting at first so let's go over it. If our `heap` is empty, there is nothing to pop, hence the `return null`. Our heap also could have just one node, in which case, we will just pop that node and don't need to make any adjustments. If the above two statements have not executed, it must be the case that we have children, meaning we need to perform a swap.

We store our `14` into a variable called `res` so that we don't lose it. Then we can replace `30` to be at the root node.

Our while loop runs as long as we have a left child and we determine this by making sure `2 * i` is not out of bounds. Then, there are three cases we concern ourselves with:

1. The node has no children
2. The node _**only**_ has a left child
3. The node has two children

> When considering a binary heap, it is not possible to have only a right child because then it no longer is a complete binary tree and violates the structure property.

Because we are guaranteed to have a left child in the while loop, we need to now check if the node also has a right child, which we check by `2 * i + 1`. We also make sure that the current node is greater than its children because of the order property. We replace the node with the minimum of its two children.

If no right child exists and the current node's value is greater than its left child, we swap it with the left child.

If none of the above cases exectue, then it must be the case that our node is in the proper position already, satisfying both the order and the structural property.

### Max Heap Pop

## Closing Notes

The time complexity of the operations discussed so far can be summarized by the following table.

| Operation   | Big-O Time |
| ----------- | ---------- |
| Get Min/Max | $O(1)$     |
| Push        | $O(logn)$  |
| Pop         | $O(logn)$  |
### Problem
1. [Kth Largest Element In a Stream](https://neetcode.io/problems/kth-largest-integer-in-a-stream/question?list=neetcode150)

#heap #priority-queue #data-structure 