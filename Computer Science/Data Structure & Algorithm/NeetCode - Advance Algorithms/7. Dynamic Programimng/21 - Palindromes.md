
# Palindromes

Surprisingly, palindrome problems can also be solved with dynamic programming. Although the pattern by which they are solved is not the typical DFS/memoization/bottom-up approach. The best way to demonstrate this is through an example.

Suppose we are faced with the following question:

> Q: Given a string S, return the length of the longest palindromic substring within S.

A palindrome is a sequence of characters that read the same backwards as forwards. Think "racecar", or "aba". So, by definition, a palindromic substring is a contiguous part of a string that is a palindrome.

We discussed how to determine whether a string is a palindrome in the two pointers lesson. However, here we are faced with a variation, i.e. finding the length of the longest palindromic substring.

## Brute Force Approach

The brute force way of approaching this is to go through every possible substring and determine if it is a palindrome using the two pointer approach. If nn is the number of characters in our string, and the number of substrings that each character can form increases in a linear fashion to nn, we will have n2n2 substrings in total. Then, given these n2n2 substrings, and the longest substring being of length nn, the total time complexity comes to O(n3)O(n3).

## Dynamic Programming Approach

If we compare the first and the last character and they are equal, the sub-problem is the determining whether the inner string, excluding the characters at index `0` and `length - 1`, is a palindrome. If the inner string is a palindrome and so are the outer-most characters, we know the entire substring is a palindrome.

### Odd length substrings

Dynamic programming approach to this problem tells us that we should solve a sub-problem first, and then expand out. Given the string `s = 'abaab'`, we can start from the middle and expand outwards. However, this will only give us palindromic substrings with `a` as the middle character. This does not guarantee that we will get the longest palindromic substring, and in the case of `s`, this approach fails because the longest palindromic substring is `baab` which is not formed by expanding out from `a`, at the 2nd index.

> The visual below shows all the substrings where `a` at index 2 is the middle character.

![hello](https://imagedelivery.net/CLfkmk9Wzy8_9HRyug4EVA/6a202ae9-0a60-475e-2cc0-bf7cddd5b800/sharpen=1)

Since it is not guaranteed that picking the middle character will produce the longest palindromic substring, the only way is pick each character, and expand out using a left and a right pointer. To do this, we can run a for loop over our string, and for each iteration, set the left and the right pointer starting position to the current character. Then, as long as our left and right are not out of bounds, and the character at left matches character at right, we can decrement left and increment right (this is the expanding out part). We can then take the difference of our left and right pointer and add 11 to be inclusive of all elements. This is shown in the visual and the code below:

![hello](https://imagedelivery.net/CLfkmk9Wzy8_9HRyug4EVA/1ab6c964-43d9-448f-6739-5426a11f8d00/sharpen=1)

```javascript
// Time: O(n^2), Space: O(n)
function longest(s) {
    let length = 0;

    for (let i = 0; i < s.length; i++) {
        // odd length
        let l = i, r = i;
        while (l >= 0 && r < s.length && s.charAt(l) == s.charAt(r)) {
            if (r - l + 1 > length) {
                length = r - l + 1;
            }
            l--;
            r++;
        }
    }
    return length;
}
```

Do you notice a slight error though? The longest palindromic substring is of length 33 but we can clearly see that is should be `baab` - length 4, which our algorithm failed to account for. You might have also noticed that all our palindromes above are of odd length. This is because our starting substring is of length 11 and when we expand from left and right, we are adding 22 to our length. Of course, sum of an even and odd number is always odd, which results in giving us the longest palindromic substring of **odd** length.

### Even length substrings

To ensure we get the longest palindromic substring, whether even or odd, we need to start with an initial substring of even length. This way, we will have taken into account substrings with even lengths as well. To calculate the longest palindromic substring, we can return `max(odd, even)`. In the visual below, we start with `ab` and try to expand outwards. Since `ab` is not a palindrome, we will never enter the while loop. When we get to `aa`, expanding outwards will give us `baab` before our right pointer goes out of bounds. This is the longest palindromic substring of length 44.

![hello](https://imagedelivery.net/CLfkmk9Wzy8_9HRyug4EVA/4fe914de-c9b0-438f-7038-6bf854e92600/sharpen=1)

Our final code will look like the following.

```javascript
// Time: O(n^2), Space: O(n)
function longest(s) {
    let length = 0;

    for (let i = 0; i < s.length; i++) {
        // odd length
        let l = i, r = i;
        while (l >= 0 && r < s.length && s.charAt(l) == s.charAt(r)) {
            if (r - l + 1 > length) {
                length = r - l + 1;
            }
            l--;
            r++;
        }

        // even length
        l = i;
        r = i + 1;
        while (l >= 0 && r < s.length && s.charAt(l) == s.charAt(r)) {
            if (r - l + 1 > length) {
                length = r - l + 1;
            }
            l--;
            r++;
        }
    }
    return length;
}
```

Collapse

Or, a refactored version with a helper function, providing cleaner code.

```javascript
// Same solution, without duplicate code.
// Time: O(n^2), Space: O(n)
function longest2(s) {
    let length = 0;
    for (let i = 0; i < s.length; i++) {
        // odd length
        length = Math.max(length, helper(s, i, i));
        
        // even length
        length = Math.max(length, helper(s, i, i + 1)); 
    }
    return length;
}

function helper(s, l, r) {
    let maxLength = 0;
    while (l >= 0 && r < s.length && s.charAt(l) == s.charAt(r)) {
        if (r - l + 1 > maxLength) {
            maxLength = r - l + 1;
        }
        l--;
        r++;
    }
    return maxLength;
}
```

## Time Space Complexity

The dynamic programming solution brings our O(n3)O(n3) time complexity to O(n2)O(n2) because we have nn characters and to form a substring of each character is also nn.

## Closing Notes

The refactored version of the code has been added for the sake of completeness as it strives to save writing duplicate code. In an actual interview, it might be better to ask the interviewer if they would prefer a helper function be written or not. The most important part is getting the algorithm correct and communicating your thoughts.

## Suggested Problems
1. [Longest Palindromic Substring](https://neetcode.io/problems/longest-palindromic-substring/question?list=neetcode150)
2. [Palindromic Substrings](https://neetcode.io/problems/palindromic-substrings/question?list=neetcode150)
3. [Longest Palindromic Subsequence](https://neetcode.io/problems/longest-palindromic-subsequence/question?list=neetcode150)