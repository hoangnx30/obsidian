The recursive approach for performing DFS is trivial. So sometimes the interviewer may ask you to code up the iterative solution, which can be a lot trickier. It is good to know in situations like these.

Recursion makes use of a stack under the hood. In the iterative version, we will declare our own stack(s) to perform the same operations.

## Implementation

If we declare our own stacks, we can intelligently push to the stack, taking into consideration the order in which we need to print/pop our nodes. Recall that there are three ways main ways to traverse a tree:

1. Inorder
2. Preorder
3. Postorder

### Inorder

Recall that inorder traversal involves visiting:

1. The left child (including it's entire subtree).
2. Then visiting the current node.
3. And finally visiting the right child (including its entire subtree).

We will declare a `curr` pointer, which will point to the current node that we are processing. Once our `curr` pointer points at a node, we will add it to the stack. After this, we will update our `curr` pointer to be `curr.left`. If our `curr` points to `null`, we can pop from the `stack`, print the node's value and traverse the right subtree.

```javascript
function inorder(root) {
    let stack = [];
    let curr = root;

    while (curr != null || stack.length != 0) {
        if (curr != null) {
            stack.push(curr);
            curr = curr.left;
        } else {
            curr = stack.pop();
            console.log(curr.val);
            curr = curr.right;
        }
    }  
}
```

![img](https://imagedelivery.net/CLfkmk9Wzy8_9HRyug4EVA/630a2832-9363-42fc-b49a-07274360bd00/sharpen=1)

### Preorder

Recall that preorder traversal involves visiting:

1. Visiting the current node.
2. Then visiting the left subtree.
3. And finally visiting the right subtree.

To implement this iterative, we will still loop through the left pointers of the tree. However, we will print the value of the node before traversing the left pointer. We will also push the right pointer to the stack before traversing the left pointer, rather than inserting the current node.

This way, we can print the current node before traversing the left subtree, and then traverse the right subtree.

```javascript
function preorder(root) {
    let stack = [];
    let curr = root;

    while (curr != null || stack.length != 0) {
        if (curr != null) {
            console.log(curr.val);
            if (curr.right != null) {
                stack.push(curr.right);
            }
            curr = curr.left;
        } else {
            curr = stack.pop();
        }
    }
}
```

![img](https://imagedelivery.net/CLfkmk9Wzy8_9HRyug4EVA/2a9b99c3-5d7f-4e77-b7d9-c008a2481200/sharpen=1)

### Postorder

Postorder traversal deals with traversing the left child, right child and then the root. This one is more complicated than the previous two.

We will be making use of two stacks. In this case, we will have a `visit` stack and another stack called `stack`.

The `visit` and `stack` stacks will always be the same size. The `stack` stack will be used to store the nodes we are currently processing, while the `visit` stack will be used to keep track of whether we have previously visited the cooresponding node in `stack` or not.

We can then run a while loop, i.e. `while stack is not null` (since our `visited` and `stack` is the exact same size). Using this, we will pop from our `stack` and `visited`. If our `curr` is not `null`, we check if we have visited it.

```javascript
function postorder(root) {
    let stack = [root];
    let visit = [false];

    while (stack.length != 0) {
        let curr = stack.pop();
        let visited = visit.pop();
        if (curr != null) {
            if (visited) {
                console.log(curr.val);
            } else {
                stack.push(curr);
                visit.push(true);
                stack.push(curr.right);
                visit.push(false);
                stack.push(curr.left);
                visit.push(false);
            }
        }
    }
}
```

![img](https://imagedelivery.net/CLfkmk9Wzy8_9HRyug4EVA/86bbabf3-602d-444c-441b-575098980100/sharpen=1)

## Time and Space Complexity

### Time

If $n$ is the number of nodes, and we are doing $O(1)$ work at each node, then the time complexity is $O(n)$. This is also be referred to as $O(h)$ where hh is the height of the tree.

### Space

The space complexity is $O(n)$ where in the worst case, we have all of the nodes in the stack.

### Suggested Problems
1. [Binary Search Tree Iterator](https://neetcode.io/problems/binary-search-tree-iterator/question?list=neetcode150)
2. [Binary Tree Preorder Traversal](https://neetcode.io/problems/binary-tree-preorder-traversal/question?list=neetcode150)
3. [Binary Tree Postorder Traversal](https://neetcode.io/problems/binary-tree-postorder-traversal/question?list=neetcode150)