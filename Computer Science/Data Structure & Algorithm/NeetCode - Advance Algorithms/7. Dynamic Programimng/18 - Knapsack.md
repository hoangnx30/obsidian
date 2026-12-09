## The idea

Suppose we are given a bag/knapsack with a fixed capacity, along with some items' weights and profits we reap by choosing to put that item in the bag. We want to maximize the profit while also ensuring that our backpack doesn't run out of space. The reason this algorithm is called 0/1 is because at each point, we can either choose to include an item or not include it - a binary decision.

> Q: Given a list of N items, and a backpack with a limited capacity, return the maximum total profit that can be contained in the backpack. The i-th item's profit is profit[i] and its weight is weight[i]. Assume you can only add each item to the bag at most once.

Your first instinct might just be to be greedy and pick the items with the most profit. However, we might not get the maximum profit this way because capacity might become a bottle neck, e.g. the items with the highest profits might be the heaviest. So, given `profit = [4,4,7,1]` and `weight = [5,2,3,1]`, we can choose to include or exclude each item. Following the same pattern from our beginners course, we can construct a decision tree, as shown below. CC represents the capacity of our bag at any given point, the numbers in red represent the weight and the numbers in blue represent the total profit.

![hello](https://imagedelivery.net/CLfkmk9Wzy8_9HRyug4EVA/5ad61292-95f3-44d3-7943-67547e677c00/sharpen=1)

Looking at the visual above, you might be able to tell that we get the highest profit when we skip the first item but include all of the other items, i.e. which gives a total profit of 12.

> In the next article, we will go into more detail as to how the decision tree works in detail, but for now, this is enough.

## Implementation

When we start thinking about the code implementation, our base case will be when `i == len(profit)`. This makes sense because if we exhaust all items, there isn't anything to return. Then, as mentioned previously, we can either skip the item or include the item. If we skip the item, we don't have to worry about capacity overflow, or the profit.

In the case that we choose to include the item, we must calculate the new capacity **and** _only_ include the item if including this item will not result in a capacity overflow. We can then calculate the profit by going down that branch in the decision tree, the recursive call to which will be called with the new, updated capacity each time. Since we want to maximize our profit, we can take the maximum of two profits calculated, i.e. if our `maxProfit` was gained by skipping `i` or including `i`.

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
        let p = profit[i] + dfsHelper(i + 1, profit, weight, newCap);
        // Compute the max
        maxProfit = Math.max(maxProfit, p);
    }
    return maxProfit;
}
```

The time complexity of the code above is 2n2n. We know that 2n2n has the potential to be really large so there is bound to be some duplicate work. Recall from fibonacci that we calculated `F(2)` multiple times. You might have already figured out that we can use memoization to optimize this! We can actually take this code and optimize it so that we bring it to O(n ∗ m)O(n ∗ m) complexity where mm is the capacity we have been given.

We can make use of a cache so that we don't have to recalculate values, we can just use the cache to retrieve the

In the `memoization` function, `cache` represents our 2D grid where we initialize all values to -1. We will use this later to help with our base case.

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
        let p = profit[i] + memoHelper(i + 1, profit, weight, newCap, cache);
        // Compute the max
        cache[i][capacity] = Math.max(cache[i][capacity], p);  
    }
    
    return cache[i][capacity];
}
```

Collapse

You might be thinking that there is not much difference between the memoization solution and the brute force approach. You would be correct. In the memoization solution, our input parameters are going to be `i` and `capacity`, and to retrieve the profit associated with an item, `items` represents our rows and `capacity` represents our columns. We can initially fill all of our rows as −1−1, which denotes that they have not been visited yet.

In our `memoHelper` function, we have two base cases. One, if our item reaches the limit of our capacity, we can return 00. Two, if our cache already contains a value at `cache[i][capacity]`, and that value is not −1−1, we can return the value stored in the cache - profit has already been calculated for that position. If your interviewer is content with this solution, you can leave it at that. However, sometimes the interviewer may ask for a bottom-up solution, which may be referred to as the "true" dynamic programming solution.

### Bottom-up dynamic programming approach

In this case, we are going to have 9 columns and 4 rows, representing our solution space. Each row represents each item and each column represents the capacity available. Now, assuming that all of the items have a positive weight, we cannot include any items at in the 0th column, simply because every item's weight exceeds the capacity of 00 - we just don't have enough space. Again, similar to the memoization solution, we can choose to include or skip this item. If we choose to skip this item, its value will be the same as `i-1`st row. In other words, the value on the left.

- If we are at a row and column where the weight of the item (depicted by the row), exceeds the capacity (depicted by the column), we derive its value by `dp[i-1][c]`, which denotes going one row up.
- If we are at a row and column where the capacity is enough to contain the item, we derive that cell's value by taking the profit associated with that item, and adding it to `dp[i-1][c-weight[i]]`, which denotes going one row up, and `c-weight[i]` positions to the left, where `c` is the current capacity and `weight[i]` is the current item's weight. This denotes moving up diagonally.

In the end, we can return the value in the bottom right cell. This is what that would look like visualized.

![hello](https://imagedelivery.net/CLfkmk9Wzy8_9HRyug4EVA/83a96328-6379-4a43-47d7-7cc5d241da00/sharpen=1)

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
            dp[0][c] = profit[0];
        } 
    }

    for (let i = 1; i < N; i++) {
        for (let c = 1; c <= M; c++) {
            let skip = dp[i-1][c];
            let include = 0;
            if (c - weight[i] >= 0) {
                include = profit[i] + dp[i-1][c - weight[i]];
            }
            dp[i][c] = Math.max(include, skip);
        }
    }
    return dp[N-1][M];
}
```

Collapse

### A Slight Memory Optimization

Notice in the previous solution that we are keeping an entire grid in memory the entire time. The reality is however, we only need two rows in memory at a time. The current row that we are trying to fill and the row above. This is what the optimized solution would look like.

```javascript
// Memory optimized Dynamic Programming Solution
// Time: O(n * m), Space: O(m)
function optimizedDp(profit, weight, capacity) {
    let N = profit.length, M = capacity;
    let dp = new Array(M+1).fill(0);

    // Fill the first row to reduce edge cases
    for (let c = 0; c <= M; c++) {
        if (weight[0] <= c) {
            dp[c] = profit[0];
        } 
    }

    for (let i = 1; i < N; i++) {
        let curRow = new Array(M+1).fill(0);
        for (let c = 1; c <= M; c++) {
            let skip = dp[c];
            let include = 0;
            if (c - weight[i] >= 0) {
                include = profit[i] + dp[c - weight[i]];
            }
            curRow[c] =  Math.max(include, skip);
        }
        dp = curRow;
    }
    return dp[M];
}
```

Collapse

## Time Space Complexity

As mentioned before, the bottom-up approach reduces the time complexity down to O(n ∗ m)O(n ∗ m) where nn is the number of items and mm is the capacity of our knapsack. This is a big improvement from the O(2n)O(2n) solution.

## Closing Notes

Dynamic programming questions can be extremely difficult at first and requires lots of practice. Looking at code is not enough, but rather solving the problems by yourself is what makes the biggest difference.

## Suggested Problems
1. [Partition Equal Subset Sum](https://neetcode.io/problems/partition-equal-subset-sum/question?list=neetcode150)
2. [Target Sum](https://neetcode.io/problems/target-sum/question?list=neetcode150)
3. [Ones and Zeroes](https://neetcode.io/problems/ones-and-zeroes/question?list=neetcode150)
4. [Last Stone Weight II](https://neetcode.io/problems/last-stone-weight-ii/question?list=neetcode150)