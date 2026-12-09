Another variation of the sliding window technique is the variable size sliding window. This is useful when we don't have a fixed window size and we need to keep expanding our window as long as our window meets a certain constraint.

### Suggested problems
1. [Minimum Size Subarray Sum](https://neetcode.io/problems/minimum-size-subarray-sum/question?list=neetcode150)
2. [Longest Substring Without Repeating Characters](https://neetcode.io/problems/longest-substring-without-duplicates/question?list=neetcode150)
3. [Longest Repeating Character Replacement](https://neetcode.io/problems/longest-repeating-substring-with-replacement/question?list=neetcode150)
4. [Longest Turbulent Subarray](https://neetcode.io/problems/longest-turbulent-subarray/question?list=neetcode150)

## Simple example

> Q: Find the length of the longest subarray with the same value in each position.

Let's apply the sliding window technique to the input array `[4, 2, 2, 3, 3, 3]`.

Again, we can make use of two pointers, `L` and `R`. Our constraint is that we cannot have multiple distinct values in our window. We need to find the longest subarray so we should try to maximize our window while it is valid.

1. We can start at the beginning and keep expanding our window from the right.
2. Once we encounter a new value, we stop expanding our window.
3. We then shrink our window by bringing our `L` pointer to our `R` pointer. We don't need to increment `L` because if we encountered a new value, it must be the case that every value before was a duplicate.
4. We then repeatedly calculate the `length` of our window by taking the maximum of the current length and the maximum length.
5. The length can be calculated by taking the difference between `R` and `L` and adding 1.

```javascript
function longestSubarray(nums) {
    let length = 0;
    let L = 0;

    for (let R = 0; R < nums.length; R++) {
        if (nums[L] != nums[R]) {
            L = R;
        }
        length = Math.max(length, R - L + 1);
    }
    return length;
}
```

![img](https://imagedelivery.net/CLfkmk9Wzy8_9HRyug4EVA/b2c947da-34fa-442c-bf4b-7775d071de00/sharpen=1)

## Classic example

> Q: Find the minimum length subarray, where the sum is greater than or equal to the target. Assume all values are positive.

1. First we need to ensure our window has a sum greater than or equal to the target. We do this by expanding our window from the right.
2. Next we need to minimize the size of our window. We do this by shrinking our window from the left.

```javascript
function shortestSubarray(nums, target) {
    let L = 0, total = 0;
    let length = Infinity;

    for (let R = 0; R < nums.length; R++) {
        total += nums[R];
        while (total >= target) {
            length = Math.min(R - L + 1, length);
            total -= nums[L];
            L++;
        }
    }

    if (length == Infinity) {
        return 0;
    } 
    return length;
}
```

![img](https://imagedelivery.net/CLfkmk9Wzy8_9HRyug4EVA/3a95351b-f81b-44fe-dfd8-f8af68b78d00/sharpen=1)

## Time Complexity

Even though we have nested loops, the time complexity of this approach is O(n)O(n).

The inner loop won't necessarily run nn times at every iteration. In fact, it may not run at all in some iterations. This is what is referred to as amortized analysis. The total number of iterations of the inner loop is nn, same as the outer loop.

Thus, both pointers move at most nn times, making the time complexity O(n)O(n).