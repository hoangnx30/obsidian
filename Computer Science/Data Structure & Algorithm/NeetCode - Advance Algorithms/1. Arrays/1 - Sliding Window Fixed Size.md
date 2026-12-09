The idea behind having a fixed sliding window is to **maintain** two pointers that are k apart from each other and fit a certain constraint.

### Suggested problems
1. [Contains Duplicate II](https://neetcode.io/problems/contains-duplicate-ii/question?list=neetcode150)
2. [Number of Sub Arrays of Size K and Avg Greater than or Equal to Threshold](https://neetcode.io/problems/number-of-sub-arrays-of-size-k-and-average-greater-than-or-equal-to-threshold/question?list=neetcode150)

## Motivation

> Q: Given an array, return true if there are two elements within a window of size kk that are equal.

The brute force way of approaching this problem is consider every subaraay of size kk and check if there are any duplicates.

Let's say that we have the array `[1,2,3,2,3,3]`, with `k = 3`.

Using the brute-force approach, our outer loop will loop nn times and our inner loop will repeat kk times, where `k <= n` meaning that in the worst case, we end up with quadratic time complexity, O(n2)O(n2) or O(n∗k)O(n∗k) if we want to be more precise.

```javascript
function closeDuplicatesBruteForce(nums, k) {
    for (let L = 0; L < nums.length; L++) {
        for (let R = L + 1; R < Math.min(nums.length, L + k); R++) {
            if (nums[L] == nums[R]) {
                return true;
            }
        }
    }
    return false;
}
```

## Sliding Window Approach

We can do better with the sliding window. The idea is the same as what we discussed in the previous chapter when we introduced the sliding window variation of Kadane's algorithm. In this case, we must maintain a window of size `k` and within our window.

Hash sets allow us to store unique elements and have an O(1)O(1) lookup, removal and add complexity. If we needed more than just two occurrences, we could use a hash map to store the count of each element, but in this case a set is sufficient.

We can use a set to store elements currently in our window. When our set's size goes beyond `k`, we can remove elements shift the left pointer and remove the element that is no longer in our window.

Since we are adding from the right, if we encounter a number that has already been added, we can return true. Our set's size should never exceed `k`.

```javascript
function closeDuplicates(nums, k) {
    let window = new Set();     //Cur window of size <= k
    let L = 0;

    for (let R = 0; R < nums.length; R++) {
        if (R - L + 1 > k) {
            window.delete(nums[L]);
            L++;
        }
        if (window.has(nums[R])) {
            return true;
        }
        window.add(nums[R]);
    }
    return false;
}
```

![image](https://imagedelivery.net/CLfkmk9Wzy8_9HRyug4EVA/0aa36803-0e5b-4c57-ef92-c042f6f86b00/sharpen=1)

## Time Complexity

### Time

We bring the time complexity down from $O(n^2)$ to $O(n)$ because we only perform a single pass on the array and our hashset allows us to have $O(1)$ lookup.

### Space

The space complexity is $O(k)$ because we are storing at most kk distinct elements in our hashset.