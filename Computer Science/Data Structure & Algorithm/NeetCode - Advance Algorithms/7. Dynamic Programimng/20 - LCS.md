# Longest Common Subsequence (LCS)

Longest Common Subsequence is one of the most famous dynamic programming algorithms that has a lot of different variations. The prompt here is pretty basic:

> Q: Given two strings s1 and s2, find the length of the longest common subsequence between the two strings.

Before we move on to solving this question, let's take a look at what a subsequence is in the first place.

## What is a Subsequence?

A subsequence is a subset of a given set where the relative order of the characters/elements is maintained. Given `s1 = ADCB` and `s2 = ABC`, `AC` is a subsequence while `CA` is not. The subsequence need not be contiguous - as long as the relative order of the elements is maintained.

> A subsequence is different to a subarray or a substring, both of which need to be contiguous. For example, `ADC` would be considered a subarray/substring of `s1` because the elements are "touching" each other.

### Brute Force Solution

If `s1 = ADCB` and `s2 = ABC`, it is not difficult to figure out that the longest common subsequence between `s1` and `s2` is `AB`. However, figuring this out algorithmically is the challenge.

In the brute force approach, we can initialize two pointers, `i1` and `i2`, starting at index 00 and compare each character in `s1` and `s2`. If the characters at the 00th index are equal, we can break our problem down to a sub-problem and move to the 11st index. At the 11st index where `s1[1] = D` and `s2[1] = B`, we have a mismatch of characters. We cannot include both of the characters - if we increment `i2`, we will be looking for `D` in `s2` and if we increment `i1`, we will be looking for `B` in `s1`.

However, we don't know which one will result in the LCS, so we can explore both routes in our recursion tree. At this point, we have two decisions to make. When we increment `i1` only, we would be comparing `CB` and `BC` from `s1` and `s2` respectively. Conversely, if we increment `i2` only, we would be comparing `DCB` to `C`, in `s1` and `s2`, respectively. In both cases however, the LCS will be the same, i.e. `AC`. We keep repeating this until we hit our base case, which is when `i1 == s1.length` or `i2 == s2.length`. This means we have exhausted one of or both the pointers and we can return 00.

Ultimately, when we find a match, we can increase the length of our subsequence and increment both the `i1` and `i2` pointers. When we don't find a match, we have a choice to increment either the pointers but we try both. We can visualize this in the form of a decision tree below:

![hello](https://imagedelivery.net/CLfkmk9Wzy8_9HRyug4EVA/823e36c9-d1ce-449b-08f4-33ce1e48fe00/sharpen=1)

For the code, we can have our `dfs` function to which we pass in `s1` and `s2`. However, since we are making use of `i1` and `i2` pointer, we can use `dfsHelper` as a helper method. When we call `dfsHelper`, our `i1` and `i2` will be passed as 00. Of course, these will be incremented in our recursive calls. We define our base case and move on to the two decisions we can make. If `s1[i1] == s2[i2]`, we go down the path where we increment both `i1` and `i2` and add 11 to whatever answer we get.

If we don't find a match, we explore both paths where we increment `i1` and `i2` and take the maximum length.

```javascript
// Time: O(2^(n + m)), Space: O(n + m)
function dfs(s1, s2) {
    return dfsHelper(s1, s2, 0, 0);
}

function dfsHelper(s1, s2, i1, i2) {
    if (i1 == s1.length || i2 == s2.length) {
        return 0;
    }

    if (s1.charAt(i1) == s2.charAt(i2)) {
        return 1 + dfsHelper(s1, s2, i1 + 1, i2 + 1);
    } else {
        return Math.max(dfsHelper(s1, s2, i1 + 1, i2), 
                            dfsHelper(s1, s2, i1, i2 + 1));
    }
}
```

How do we go from this brute-force solution to the dynamic programming solution? Perhaps even more importantly, how do we even know we can apply memoization to this problem? We observe that there are two variables changing, `i1` and `i2`. We also observed in our decision tree that there are times where we are re-calculating values, which could be stored and retrieved from a cache. Because there are two values changing, this is a cue to using memoization and then eventually, 2D Dynamic Programming.

### Memoization Solution

With the memoization solution, we know that we need a cache to store the values that we have already calculated. Recall that memoization is just optimized recursion so the biggest difference between this code and the recursion solution is caching. We have two functions, `memoization` and `memoHelper`. In our `memoization` function, we initialize an N ∗ MN ∗ M grid, which we fill with $−1$ values, indicating that we have not calculated a value for them yet.

In our `memoHelper`, we pass in an extra parameter, `cache`. We have two base cases: if we exhaust one of our pointers, the length is 00, and if our cache holds value in the pointers that we are at, we can just return that value as we don't need to re-calculate it.

> It should be noted that the order we check these base cases in matters. We must check if we are out of bounds or not before we check the cache. This will prevent us from checking a location in cache that is doesn't exist.

We then have two choices: either our characters match or they don't. If our characters match, we will store them in our cache. We don't return the `cache[i1][i2]` right away because we want to store values in our cache. If we have a mismatch, we will find the max of the two recursive calls where we increment both `i1` and `i2`. At the end, we can return `cache[i1][i2]`. This will be the bottom-right value, which is the LCS.

> We return `cache[i1][i2]` because `i1` and `i2` will have been exhausted when we make it to the return statement.

```javascript
// Time: O(n * m), Space: O(n + m)
function memoization(s1, s2) {
    const N = s1.length, M = s2.length;
    let cache = new Array(N).fill(new Array(M).fill(-1)); 
    return memoHelper(s1, s2, 0, 0, cache);
}

function memoHelper(s1, s2, i1, i2, cache) {
    if (i1 == s1.length || i2 == s2.length) {
        return 0;
    }

    if (cache[i1][i2] != -1) {
        return cache[i1][i2];
    }

    if (s1.charAt(i1) == s2.charAt(i2)) {
        cache[i1][i2] =  1 + memoHelper(s1, s2, i1 + 1, i2 + 1, cache);
    } else {
        cache[i1][i2] =  Math.max(memoHelper(s1, s2, i1 + 1, i2, cache), 
                                memoHelper(s1, s2, i1, i2 + 1, cache));
    }
    return cache[i1][i2];
}
```

![hello](https://imagedelivery.net/CLfkmk9Wzy8_9HRyug4EVA/ac6c918f-e435-433d-2925-a7644d454d00/sharpen=1)

### Bottom-up Approach

Some interviewers might not be satisfied with the memoized solution and might ask for the "true" dynamic programming solution. Recall that in bottom-up solutions, we intelligently make use of the already calculated values in our grid to calculate the new values. This seems simple but it is _**not**_ easy :) . This is because there are edge cases we need to handle that can be easily lead to errors if not handled.

Firstly, we will need to initialize our grid to be of size `N+1 * M+1`. We need this extra column because when we want to access an element diagonally up, we will go out of bounds when we are on the first row. We will then iterate through the grid, if we find a match, we will access the value that exists one row up and one column to the left, i.e. `dp[i][j]`. If our characters don't match, we will take the maximum of the value on the left and the value above.

```javascript
// Time: O(n * m), Space: O(n + m)
function dp(s1, s2) {
    const N = s1.length, M = s2.length;
    let dp = new Array(N+1).fill(new Array(M+1).fill(0));

    for (let i = 0; i < N; i++) {
        for (let j = 0; j < M; j++) {
            if (s1.charAt(i) == s2.charAt(j)) {
                dp[i+1][j+1] =  1 + dp[i][j];
            } else {
                dp[i+1][j+1] =  Math.max(dp[i][j+1], dp[i+1][j]);
            }
        }
    }
    return dp[N][M];
}
```

### Memory Optimized Bottom-up

An optimization to the previous solution would be to only keep two rows in memory at a time. After all, we only need access to the current row and the row above. So, we have two rows, `dp` and `curRow`. This way, we only keep two rows in memory. `dp` denotes our previous row and `curRow` represents our current row. At each iteration, when we finish calculating the value for `curRow`, we assign `dp` to `curRow` and initialize a fresh `curRow` filled with $0$'s.

If we can only have one two rows in memory, we would prefer to choose the string with the smaller length to be the length of the row. So, in this case, we lucked out and picked the smaller of the two strings, which brought our space complexity to $O(m)$. However, in general, we would take `min(s1,s2)`, our space complexity can be brought down to $O(min(n,m))$.

```javascript
// Time: O(n * m), Space: O(m)
function optimizedDp(s1, s2) {
    const N = s1.length, M = s2.length;
    let dp = new Array(M + 1).fill(0);

    for (let i = 0; i < N; i++) {
        let curRow = new Array(M + 1).fill(0);
        for (let j = 0; j < M; j++) {
            if (s1.charAt(i) == s2.charAt(j)) {
                curRow[j+1] = 1 + dp[j];
            } else {
                curRow[j+1] = Math.max(dp[j + 1], curRow[j]);
            }
        }
        dp = curRow;
    }
    return dp[M];
}
```

## Suggested Problems
1. [Longest Common Subsequence](https://neetcode.io/problems/longest-common-subsequence/question?list=neetcode150)
2. [Distinct Subsequences](https://neetcode.io/problems/count-subsequences/question?list=neetcode150)
3. [Edit Distance](https://neetcode.io/problems/edit-distance/question?list=neetcode150)
4. [Interleaving String](https://neetcode.io/problems/interleaving-string/question?list=neetcode150)
5. [Shortest Common Supersequence](https://neetcode.io/problems/shortest-common-supersequence/question?list=neetcode150)