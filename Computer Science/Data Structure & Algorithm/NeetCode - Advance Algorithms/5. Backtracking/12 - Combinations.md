## The concept

Combinations are very similar to subsets in that we are choosing elements from a set. The order the elements are placed in also does not matter.

Generally, the main difference is that a combination is a subset of a specific size kk, where kk is a number that is less than or equal to the size of the original set.

## Example using combinations

> Q: Given two integers $n$ and $k$, return all possible combinations of size = k, choosing from values between $1$ and $n$.

Suppose $n=5$ and $k=2$. The question is asking, "How many ways are there to choose unique subsets of size $2$ from a set of numbers that look like "$\{1,2,3,4,5\}$".

The constraint here is that our combinations can only be of size $2$. Recall that changing the order of elements does not result in a _new_ combination, i.e. [2,1][2,1] and [1,2][1,2] only count as 1 unique combination.

For the given example there are 10 combinatinos of size $2$ as follows:

1. [1,2][1,2]
2. [1,3][1,3]
3. [1,4][1,4]
4. [1,5][1,5]
5. [2,3][2,3]
6. [2,4][2,4]
7. [2,5][2,5]
8. [3,4][3,4]
9. [3,5][3,5]
10. [4,5][4,5]

So, how do we go about solving this? There are two approaches.

### 1. Trivial approach

This approach is similar to that of the subsets. We iterate through $1−5$ in our decision tree and make a decision to include or exclude the current number we are on.

We are also restricted by the number of elements we can include in our combination. Since $k=2$, our base case hits when `curComb.length == k`. This is why when we reach [1,2][1,2], we don't need to go any farther.

```javascript
// Given n numbers (1 - n), return all possible combinations
// of size k. (n choose k math problem).
// Time: O(k * 2^n)
function combinations(n, k) {
    let combs = []
    helper(1, [], combs, n, k);
    return combs;
}

function helper(i, curComb, combs, n, k) {
    if (curComb.length == k) {
        combs.push([...curComb]);
        return;
    }
    if (i > n) {
        return;
    }
    // decision to include i
    curComb.push(i);
    helper(i + 1, curComb, combs, n, k);
    curComb.pop();
    
    // decision to NOT include i
    helper(i + 1, curComb, combs, n, k);
}
```

This approach will result in a decision tree with a branching factor of $2$ and a height of nn. We will also need to create a deep copy of each generate combination, which will be of size $k$.

Thus, the overall time complexity is $O(k.2n)$.

You might notice that the above code is very similar to the subsets lesson with some small differences:

1. In our `helper` function, `i` denotes the current number (from $1$ to $n$) we are on.
2. `currComb` represents the current combination.
3. `combs` represents the list of lists which will contain each `currComb`.
4. `k` represents the size of the target combination.
5. Our base case hits when the length of the `currComb` hits `k`. After exploring combinations including each `i`, we backtrack and explore other combinations that exclude `i`. We repeat this until `i == n`.

### 2. Optimized Approach

In the beginning of this chapter, we mentioned that there is a neat mathematical formula to find the number of combinations. The formula is more efficient than $k.2n$ and is as follows: 
$\frac{n!}{k!(n-k)!}$

Also known as $\binom{n}{k}$(pronounced $n$ choose $k$). This notation reads, "How many ways are there to choose kk objects from a set of $n$ elements?" or "N choose K".

In the previous solution there are a lot of wasted steps where we are skipping elements, and this results in a decision tree that is of size $2n$.

We can use a more optimized approach that is O(k∗C(n,k))O(k∗C(n,k)) where C(n,k)C(n,k) is the number of combinations we need to generate.

Instead of choose which elements to include or exclude, we can simply choose which elements to include.

For the first element, we can choose from $1$ to $n$.

For the next element, we can choose any except for the one we just chose.

The easiest way to keep track of this _and_ also eliminate duplicate solutions at the same time is to do this: only choose elements in **ascending order**.

1. Choose from $1$ to $n$.
2. Choose from $x+1$ to $n$ where $x$ is the element we chose in step 1.

This way each combination is always generated in sorted order, which is useful because it means if we generate [1,2][1,2] we will never generate the duplicate [2,1][2,1].

![hello](https://imagedelivery.net/CLfkmk9Wzy8_9HRyug4EVA/eb7bd54a-ad01-49cb-c007-4f2ee2052900/sharpen=1)

Given $n=5$ and $k=2$, we get: $\binom{5}{2} = 10$


```javascript
// Time: O(k * C(n, k))
function combinations2(n, k) {
    let combs = [];
    helper2(1, [], combs, n, k);
    return combs;
}

function helper2(i, curComb, combs, n, k) {
    if (curComb.length == k) {
        combs.push([...curComb]);
        return;
    }
    if (i > n) {
        return;
    }
    for (let j = i; j < n + 1; j++) {
        curComb.push(j);
        helper2(j + 1, curComb, combs, n, k);
        curComb.pop();
    }
}
```

### Suggested Problems
1. [Combinations](https://neetcode.io/problems/combinations/question?list=neetcode150)
2. [Combination Sum](https://neetcode.io/problems/combination-target-sum/question?list=neetcode150)
3. [Letter Combinations of a Phone Number](https://neetcode.io/problems/combinations-of-a-phone-number/question?list=neetcode150)