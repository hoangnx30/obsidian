# Unbounded Knapsack

Sometimes, the question might follow a slight variation of the 0/1 knapsack problem.

## A Slight Variation from 0 / 1 Knapsack

In the previous article, we were only allowed to include each item at most once. With the unbounded knapsack, we have no limit on how many times we can include an item. As such, we are faced with the following question.

> Q: Given a list of N items, and a backpack with a limited capacity, return the maximum total profit that can be contained in the backpack. The i-th item's profit is profit[i] and its weight is weight[i]. Assume you can have an _unlimited number_ of each item available.

Again, we are trying to maximize our total profit by choosing items such that our capacity remains >=0. Since we can include a given item multiple times, our decision tree's height will end up being mm, where mm is the total capacity. This is different compared to the 0/1 where the height of our decision tree was nn, where nn was the length of the `profit` and `weight` array.

Same as before, at any given item, we can choose to include it or exclude it. The difference here is that when we include an item, we can **keep** on including it until we no longer have the capacity for it. Here is a decision tree visualized. Can you spot the difference?

![hello](https://imagedelivery.net/CLfkmk9Wzy8_9HRyug4EVA/c2c9eb80-4d4b-489c-081c-1fa01fbf7900/sharpen=1)

Notice that in the left subtree, we choose to include the first item twice. Similarly, in the right subtree, we have initially chosen to exclude the first item. Then, we can make a choice to include the second item or exclude it. Notice that once we skip over an item, we cannot include it again. Notice that the maximum profit we can get is 1818, where we choose to include 77 twice and 44 once. It is encouraged that you draw the rest of the decision tree yourself.

This, however, is just one way to visualize the decision tree. There is also another way to visualize this, although that requires looping. This would look like the visual below. For the sake of brevity, only the left subtree has been included but it is enough for you to get the gist of what is going on. When `C=3`, we have the option to include `weight[0]` again, or `weight[1], weight[2], weight[3]`. The reason we are able to include `weight[0]` again is because we did not skip it initially and we have an unlimited amount.

![hello](https://imagedelivery.net/CLfkmk9Wzy8_9HRyug4EVA/54b85c75-612f-4bfc-f352-beb743574500/sharpen=1)

> We mentioned before that the height of this tree will be O(2c)/O(2m)O(2c)/O(2m) in the worst case. This makes sense because if we have an item with weight of 11 and we kept choosing that item, our decision tree would look like the following.

![hello](https://imagedelivery.net/CLfkmk9Wzy8_9HRyug4EVA/d19a18f2-84fc-444a-c75d-9e0c49bed800/sharpen=1)

### A deeper dive

To understand a little bit more about why this algorithm works, let's go into a little more detail. Recall that with dynamic programming, it is all about breaking a problem into sub-problems. In the original problem, we have four items to choose from and we could choose each item an infinite number of times. Among all those possibilities, we were trying to maximize the profit. In the original left sub-tree, we were trying to include all possibilities where there was at least one occurrence of the first item. Then, from that left subtree, if we choose to go left again, we would have included another occurrence of the first item. If we choose to go right however, we would have skipped the first item and moved on to include the second item.

Because we are only left with three items when we skip the first one, this breaks the problem down further. In the original right-subtree, we have all the possibilities where we include at least one second item. If we keep going to the right, we break the problem down even further where we choose at most one second item. Notice that each time, the number of elements that we can choose from gets smaller, so we have fewer choices to make, until the capacity runs our and there are no more choices to make. This is what the tree denotes.

## Implementation

### Brute-Force

Implementation wise, the 0/1 and unbounded knapsack only differ by 1 line. That is, when we choose to include item `i`, we don't need to skip item `i` by doing `i+1` because we can include it unlimited number of times.

```javascript
// Brute force Solution
// Time: O(2^n), Space: O(n)
// Where n is the number of items.
function dfs(profit,  weight, capacity) {
    return dfsHelper(0, profit, weight, capacity);
}

function dfsHelper(i, profit, weight, capacity) {
    if (i == profit.length) {
        return 0;
    }

    // Skip item i
    let maxProfit = dfsHelper(i + 1, profit, weight, capacity);

    // Include item i
    let newCap = capacity - weight[i];
    if (newCap >= 0) {
        let p = profit[i] + dfsHelper(i, profit, weight, newCap);
        // Compute the max
        maxProfit = Math.max(maxProfit, p);
    }
    return maxProfit;
}
```

> It should also be noted that we are passing `newCap` instead of `capacity` in the recursive calls, which hasn't changed from the previous chapter. This is because the capacity changes at every step.

Even though our capacity changed, we still have access to all of the elements in our `profit` and `weight` array.

### Memoization

> Shown below is the memoization solution, which, again differs by the same line discussed above.

```javascript
// Memoization Solution
// Time: O(n * m), Space: O(n * m)
// Where n is the number of items & m is the capacity.
function memoization(profit, weight, capacity) {
    // A 2d array, with N rows and M + 1 columns, init with -1's
    let N = profit.length, M = capacity;
    let cache = new Array()
    for (let row = 0; row < N; row++) {
        cache.push(new Array(M + 1).fill(-1));
    }
    return memoHelper(0, profit, weight, capacity, cache);
}

function memoHelper(i, profit, weight, capacity, cache) {
    if (i == profit.length) {
        return 0;
    }
    if (cache[i][capacity] != -1) {
        return cache[i][capacity];
    }
    
    // Skip item i
    cache[i][capacity] = memoHelper(i + 1, profit, weight, capacity, cache);

    // Include item i
    let newCap = capacity - weight[i];
    if (newCap >= 0) {
        let p = profit[i] + memoHelper(i, profit, weight, newCap, cache);
        // Compute the max
        cache[i][capacity] = Math.max(cache[i][capacity], p);  
    }
    
    return cache[i][capacity];
}
```



### Bottom-Up Dynamic Programming

The true dynamic programming approach would be the bottom-up approach.The solution to which stays the same as 0/1 bottom-up approach, except we change one line of code, i.e. `include = profit[i] + dp[i][c - weight[i]]`. Notice that it is very subtle - we changed `dp[i-1]` to `dp[i]`.

Because the time complexity is O(n∗m)O(n∗m), the solution space is very similar, where we have an n∗mn∗m grid, nn being number of items and mm being the capacity. The bottom-right cell is going to be our answer, i.e. the last row and the last column. But, how do we arrive at the answer for each cell? Basically, we only need access to the current row and the previous row every time we perform a calculation. If we don't have enough capacity, we can use `dp[i-1][c]`'s value to fill that cell, where `dp` represents our solution space.

Conversely, if we choose to include that item, we will have `include = profit[i] + dp[i][c - weight[i]]`, which will take the profit of the current item and add it to the value at `dp[i][c-weight[i]]`. In this case, we are not moving diagonally up.

```javascript
// Dynamic Programming Solution
// Time: O(n * m), Space: O(n * m)
// Where n is the number of items & m is the capacity.
function dp(profit, weight, capacity) {
    let N = profit.length, M = capacity;
    let dp = new Array();
    for (let row = 0; row < N; row++) {
        dp.push(new Array(M + 1).fill(0));
    }
    

    // Fill the first column and row to reduce edge cases
    for (let i = 0; i < N; i++) {
        dp[i][0] = 0;
    }
    for (let c = 0; c <= M; c++) {
        if (weight[0] <= c) {
            dp[0][c] = (Math.floor(c / weight[0])) * profit[0];
        } 
    }

    for (let i = 1; i < N; i++) {
        for (let c = 1; c <= M; c++) {
            let skip = dp[i-1][c];
            let include = 0;
            if (c - weight[i] >= 0) {
                include = profit[i] + dp[i][c - weight[i]];
            }
            dp[i][c] = Math.max(include, skip);
        }
    }
    return dp[N-1][M];
}
```

Collapse

And, the optimized solution for space.

```javascript
// Memory optimized Dynamic Programming Solution
// Time: O(n * m), Space: O(m)
function optimizedDp(profit, weight, capacity) {
    let N = profit.length, M = capacity;
    let dp = new Array(M+1).fill(0);

    for (let i = 1; i < N; i++) {
        let curRow = new Array(M+1).fill(0);
        for (let c = 1; c <= M; c++) {
            let skip = dp[c];
            let include = 0;
            if (c - weight[i] >= 0) {
                include = profit[i] + curRow[c - weight[i]];
            }
            curRow[c] =  Math.max(include, skip);
        }
        dp = curRow;
    }
    return dp[M];
}
```

This is what our solution would look like visualized, with all the values filled in the grid.

![hello](https://imagedelivery.net/CLfkmk9Wzy8_9HRyug4EVA/ac8331f1-de2e-41c8-b8b7-5cff06f2c200/sharpen=1)

## Time Space Complexity

The time complexity of the optimized solution is $O(n∗m)$ where $n$ is the number of items and mm is the capacity.

The space taken is $O(m)$ because the length of our row can only be as long as the capacity.

## Suggested Problems
1. [Coin Change](https://neetcode.io/problems/coin-change/question?list=neetcode150)
2. [Minimum Cost For Tickets](https://neetcode.io/problems/minimum-cost-for-tickets/question?list=neetcode150)
3. [Coin Change II](https://neetcode.io/problems/coin-change-ii/question?list=neetcode150)