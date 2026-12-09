We have already seen a variation of the two pointers technique when we learned about the sliding window, which also involves two pointers.

The main idea is to have a `L` (left) pointer and a `R` pointer, both starting at some indices of the array. They don't always have to start at the beginning of the array, as is common in the sliding window technique. The `L` and `R` pointers can start at any index of the array.

## Concept

We will start the `L` pointer at 00 and `R` pointer at `arr.length - 1` and increment either the `L`, or decrement `R` or both depending on the conditions given in the problem. This repeats until the pointers meet each other.

## Palindrome Example

> Q: Check if an array is palindrome.

A palindrome is a sequence that reads the same backwards as forwards. We can employ our two pointer implementation mentioned above.

If we have a string `word` and start our left pointer at the index `0` and our right pointer at index `word.length - 1`, every character at every `L` must match with every character at `R`.

```javascript
function isPalindrome(word) {
    let L = 0, R = word.length - 1;
    while (L < R) {
        if (word.charAt(L) != word.charAt(R)) {
            return false;
        }       
        L++;
        R--;
    }
    return true;
}
```

The time complexity of this technique is O(n)O(n) where nn is the length of the input array. This is because we only visit each character once.

## Target Sum Example

> Q: Given a sorted input array, return the two indices of two elements which sums up to the target value. Assume there's exactly one solution.

The trivial approach here would be to iterate over every single pair of integers. However, this is a O(n2)O(n2) time solution. With the two pointers technique, we can reduce this to O(n)O(n) time.

Since this is a sorted array, we can utilize this information to move our pointers intelligently. Just like before, we can start our `L` and `R` pointers at `0` and `arr.length - 1`, respectively.

We can calculate the sum at every single position of both of our pointers. If the sum is too large, we can decrement out `R` pointer and if the sum is too small, we can increment our `L` pointer.

> The reason we decrement `R` to make the sum smaller is because every number to the left of `arr[R]` is smaller than `arr[R]`. By the same token, every number to the right of `arr[L]` is greater than `arr[L].`  
> You may not be 100% sure this will always work, but the reason it does relies on a math technique known as [proof by contradiction](https://en.wikipedia.org/wiki/Proof_by_contradiction).

```javascript
function targetSum(nums, target) {
    let L = 0, R = nums.length - 1;
    while (L < R) {
        if (nums[L] + nums[R] > target) {
            R--;
        } else if (nums[L] + nums[R] < target) {
            L++;
        } else {
            return [L, R];
        }    
    }
    return null;
}
```

![img](https://imagedelivery.net/CLfkmk9Wzy8_9HRyug4EVA/b13efdb3-c268-45ac-fdd4-13ead6600600/sharpen=1)

## Time Complexity

In both cases the time complexity is O(n)O(n) where nn is the length of the input array. This is because we only visit each element once.


### Suggested problems
1. [Valid Palindrome](https://neetcode.io/problems/is-palindrome/question?list=neetcode150)
2. [Two Sum II Input Array Is Sorted](https://neetcode.io/problems/two-integer-sum-ii/question?list=neetcode150)
3. [Remove Duplicates From Sorted Array](https://neetcode.io/problems/remove-duplicates-from-sorted-array/question?list=neetcode150)
4. [Remove Duplicates From Sorted Array II](https://leetcode.com/problems/remove-duplicates-from-sorted-array-ii/)
5. [Container With Most Water](https://neetcode.io/problems/max-water-container/question?list=neetcode150)
6. [Trapping Rain Water](https://neetcode.io/problems/trapping-rain-water/question?list=neetcode150)
7. 