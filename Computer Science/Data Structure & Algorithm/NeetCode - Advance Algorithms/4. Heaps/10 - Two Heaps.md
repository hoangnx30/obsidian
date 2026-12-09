## Concept and Example

Thus far, we have seen how we can solve problems using a single heap. But sometimes the most efficient solution requires us to use two heaps: both a min and max heap.

Let's take a look at a problem that can be solved using the two heaps approach.

Finding the median of a continuous stream of numbers is a good example.

> Q: Implement a Median finder, where new values are _inserted_ into the set, and you have to _getMedian_ from that set.

The naive approach here would be to implement this using a sorted array.

- While we could compute the median in $O(1)$ time, insertion would take $O(n)$ time as we would need to shift elements around to maintain the sorted property.
- Using two heaps allows us to still compute the median in $O(1)$ time, but now we can also insert elements in $O(logn)$ time.

| Data Structure | Insertion | Median |
| -------------- | --------- | ------ |
| Sorted Array   | $O(n)$    | $O(1)$ |
| Two Heaps      | $O(logn)$ | $O(1)$ |

### Two Heaps Approach

We will maintain a **max-heap** and a **min-heap**.

1. In the max-heap, we store the smaller half of values from the stream.
2. Conversely, in the min-heap, we store the larger half of values from the stream.

To ensure each value goes in the correct heap and both heaps are roughly the same size, we might need to shift some elements around.

1. The max-heap will store the smaller half of the values. Thus, the top of the max-heap will be the largest value in the smaller half.
2. The min-heap will store the larger half of the values. Thus, the top of the min-heap will be the smallest value in the larger half.

This would mean that the largest value in our max-heap will be smaller than the smallest value in our min-heap. Thus, the median can be calculated by just retrieving the min and the max values from our respective heaps.

If the number of elements in our array is even, both of our heaps will have an equal number of elements. If we have an odd number of elements, one heap's size will be greater than the other. At any given iteration, the sizes of both heaps should only differ by at most 1 element.

## Examples

### Odd number of elements

If there are an even number of elements in both the heaps, the median is found by averaging the max from the max-heap and the min from the min-heap.

### Even number of elements

If the number of elements in is odd, the median resides in whichever heap has an extra element.

## Implementation

### The initial setup

We will start by initializing two heaps in the `Median` class, `small` and `large`, denoting our max and min heap, respectively.

```javascript
import { MinPriorityQueue, MaxPriorityQueue } from '@datastructures-js/priority-queue';

class Median {

    constructor() {
        this.small = new MaxPriorityQueue({priority: n => n});
        this.large = new MinPriorityQueue({priority: n => n});
    }    
}
```

### Insertion

Insertion can be performed in O(logn)O(logn) time into the heap.

> In some languages, max heaps are not supported natively. We can get the behavior of a max heap by using a comparator. In Python, we can multiply all of the numbers by -1 to get the desired result.

Rather than trying to identify which heap to insert the new element into, we will always insert into the max-heap. It's much easier to just rebalance the heaps after the insertion.

1. Insert the new element into the max-heap.
2. If the max from the max-heap is larger than the min-heap, we will shift it to the min-heap.
3. If the size of the two heaps differ by more than 1, we will transfer elements between the two heaps to ensure the size property.

```javascript
insert(num) {
    // Push to the max heap and swap with min heap if needed.
    this.small.enqueue(num);
    let val;
    if (!this.small.isEmpty() && !this.large.isEmpty()
        && this.small.front().element > this.large.front().element) {
        val = this.small.dequeue().element;
        this.large.enqueue(val);
    }

    // Handle uneven size
    if (this.small.size() > this.large.size() + 1) {
        val = this.small.dequeue().element;
        this.large.enqueue(val);
    }
    if (this.large.size() > this.small.size() + 1) {
        val = this.large.dequeue().element;
        this.small.enqueue(val);
    }
}
```

### Odd number of elements

![img](https://imagedelivery.net/CLfkmk9Wzy8_9HRyug4EVA/303e5a77-8191-4e85-ec6d-e16b55b2d800/sharpen=1)

### Even number of elements

![img](https://imagedelivery.net/CLfkmk9Wzy8_9HRyug4EVA/8fb763f6-c534-4f12-8759-ac4251d60b00/sharpen=1)

### Get Median

If the number of elements is odd, and the `maxHeap` is larger than the `minHeap`, the median is max in the `maxHeap`. If the `minHeap` is larger in size than the `maxHeap`, the median is the min in `minHeap`. If the number of elements is even, the median is the average of min and max from the respective heaps.

```javascript
getMedian() {
    if (this.small.size() > this.large.size()) {
        return this.small.front().element;
    } else if (this.large.size() > this.small.size()) {
        return  this.large.front().element;
    }

    // Even # of elements, return avg of two middle nums
    return (this.small.front().element + this.large.front().element) / 2;
}
```

## Time and Space Complexity

### Time

1. **Insertion**: $O(logn)$
2. **Calculating median**: $O(1)$

### Space

$O(n)$, where $n$ is the number of elements in the stream.

### Suggested Problems
1. [Find Median From Data Stream](https://neetcode.io/problems/find-median-in-a-data-stream/question?list=neetcode150)
2. [IPO](https://neetcode.io/problems/ipo/question?list=neetcode150)