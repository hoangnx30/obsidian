We can take a **permutation** of a set of elements by creating an ordered arrangement of those elements.

For example, a permutation from the set ${1,2,3}$ could be

$\{1,2,3\}$ or $\{1,3,2\}$ or $\{2,1,3\}$

Notice that the order of the elements is important in permutations. Unlike with combinations, we want to use all of the elements from the given set.

## Generate Permutations

> Q: Given a distinct list of integers, return all possible distinct permutations of them.

The image below demonstrates how we can generate permutations for all numbers where the list given is `[1,2,3,4]`. We are given four elements, thus each permutation will be of size 44.

- For the first element, we can choose any of the **four** elements.
- For the second element, we can choose any of the **three** remaining elements.
- For the third element, we can choose any of the **two** remaining elements.
- Finally, for the last element, we can choose the **single** remaining element.

![img](https://imagedelivery.net/CLfkmk9Wzy8_9HRyug4EVA/e7247320-b76e-43f8-2a20-b10e7e769f00/sharpen=1)

The total number of permutations we can generate is $4.3.2.1=4!=24$. In general, the number of permutations we can generate is n!n! where $n$ is the number of elements in the list.

We are going to implement two solutions, recursive and iterative.

## Recursive Solution

There are multiple ways to generate permutations. We will discuss a solution that can be implemented both recursively and iteratively.

Let's think of how the problem can be broken down into subproblems.

1. We want all permutations of $\{1,2,3\}$.
2. We can generate permutations without including the $1$. This would be $\{2,3\}$ and $\{3,2\}$.
3. To include $1$ we can then insert $1$ at each index of $\{2,3\}$ and $\{3,2\}$.
4. The resulting permutations would be $\{1,2,3\}$, $\{2,1,3\}$ $\{2,3,1\}$ and $\{1,3,2\}$, $\{3,1,2\}$, $\{3,2,1\}$.

The above approach can be applied recursively.

1. We first recursively call the `helper` function to generate all permutations _without_ including the element at index `i`.
2. We then use nested loops to insert the element at index `i` in to each position in each permutation that was generated.

```javascript
// Time: O(n^2 * n!)
function permutationRecursive(nums) {
    return helper(0, nums);
}

function helper(i, nums) {
    if (i == nums.length) {
        return [[]];
    }
    let resPerms = [];
    let perms = helper(i + 1, nums);
    for (let p of perms) {
        for (let j = 0; j < p.length + 1; j++) {
            let pCopy = [...p];
            pCopy.splice(j, 0, nums[i]);
            resPerms.push(pCopy);
        }
    }
    return resPerms; 
}
```

![img](https://imagedelivery.net/CLfkmk9Wzy8_9HRyug4EVA/43bbd153-07dd-4ccf-a588-1934c6fdf400/sharpen=1)

## Iterative Solution

In the iterative solution, instead of performing the recursive call, we will just loop through nums, `for n in nums`. Toward the end of each `perms` loop, we can update our `perms` to be `nextPerms` so that we are not creating the same copy at each iteration.

```javascript
// Time: O(n^2 * n!)
function permutationsIterative(nums) {
    let perms = new Array();
    perms.push(new Array());

    for (let n of nums) {
        let nextPerms = new Array();
        for (let p of perms) {
            for (let i = 0; i < p.length + 1; i++) {
                let pCopy = [...p];
                pCopy.concat(p);
                pCopy.splice(i, 0, n);
                nextPerms.push(pCopy);
            }  
        }
        perms = nextPerms;
    }
    return perms;
}
```

> A visualization of how we build up the iterative solution. The different colors are used to denote that at each iteration, we have a new copy of `p` and that we are not using the same copy throughout.

![img](https://imagedelivery.net/CLfkmk9Wzy8_9HRyug4EVA/25f55629-12b9-4743-575d-bc5bee0b0300/sharpen=1)

## Time Space Complexity

If the number of elements we are provided is $n$, then at each element, we have n!n! permutations. However, inside each for loop, in both the solutions, we have have another for loop that runs from $0$ to each permutation's length, which is $n$ because we are using all of the elements. $n.n=n2$. As a result, we get $n2.n!$, which results in $O(n2.n!)$.

### Suggested Problems
1. [Permutations](https://neetcode.io/problems/permutations/question?list=neetcode150)
2. [Permutations II](https://neetcode.io/problems/permutations-ii/question?list=neetcode150)