By now, we have familiarized ourselves with Linked Lists. We know that singly linked lists contain `next` pointers and doubly linked lists build on that and have a reference to the previous node with a `prev` pointer.

### Concept

We can use the above information to implement a Linked List version of the two pointer technique that we already discussed in the arrays chapter.

The idea here is very similar, except we are not moving the pointers towards each other, per se. Rather, we can have both of the pointers start at the same location or even different locations and then move the pointers at different speeds.

Usually there is a `fast` pointer and a `slow` pointer. The `fast` pointer moves twice as fast as the `slow` pointer.

### Examples using Fast and Slow Pointers

Let's look at a few examples to demonstrate this technique.

> Q: Find the middle of a linked list.

The brute-force approach would be to iterate through the entire linked list, and using a variable, say `length`, keep track of the length. We can then run a for loop until `length / 2` and when we exit our for loop, we would have reached the middle.

This solution works and is also efficient, but there is a more elegant approach.

1. We have two pointers start at the head of the linked list, one `fast` and one `slow`.
2. Our `fast` pointer moves twice as fast as the `slow` pointer.
3. By the time the `fast` pointer gets to the end, the `slow` pointer would be at the middle of the linked list.

This makes sense because if the slow pointer is traveling at half the speed of the `fast` pointer, and the `fast` pointer has reached the end, then the slow pointer must be in the middle.

```javascript
function middleOfList(head) {
    let slow = head, fast = head;
    while (fast != null && fast.next != null) {
        slow = slow.next;
        fast = fast.next.next;
    }
    return slow;
}
```

The time complexity of the above is O(n)O(n) where nn is the length of the Linked List, with O(1)O(1) space.

#### Odd Length List

For odd length linked lists, we can start both pointers at the same location.

![image](https://imagedelivery.net/CLfkmk9Wzy8_9HRyug4EVA/8bd0d1eb-afad-4560-c760-46bf8568ac00/sharpen=1)

#### Even Length List

For even length linked lists, the middle can be one of two nodes, just like there are two numbers when you want to find the median of a list of numbers. We can pick either one of of the nodes to be the middle. In the visual below, picking `3` means `fast` and `slow` both start at `head`.

However, picking `2` means `fast` starts at `slow.next`, which makes sense because if `fast` starts ahead of `slow`, it exhausts itself faster.

![image](https://imagedelivery.net/CLfkmk9Wzy8_9HRyug4EVA/943710e2-1510-4071-fb5c-9758fa222100/sharpen=1)

> What happens if the while loop only checks for existence of `fast` and not `fast.next`? We will get an error. This is because by the time the fast pointer reaches the last node in the linked list, `fast.next == null`, which means that when we try and execute `fast = fast.next.next` in the while block, we are executing `null.next`, which does not actually exist!

### Cycle Detection

Using the concept above, we can also detect cycles in our linked lists.

If our linked list has a cycle, our fast pointer will eventually catch up to the slow pointer as it will never become `null`.

This is also referred to as Floyd's Tortoise and Hare algorithm. Imagine that you have a tortoise and a hare start at the same position on a circular running track. The hare moves twice as fast as the tortoise. Since the field is circular, the hare will pass by the tortoise at some point.

This is the idea behind using fast and slow pointers in cycle detection. We start our `slow` and our `fast` pointer at the head of the linked list. If our `slow` and the `fast` pointer meet, we know that there is a cycle.

#### Detect Cycle

> Q: Determine if a Linked List has a cycle.

You might have realized that this is similar to detecting duplicates in an array. Basically, if we encounter a node we have already seen, then we must have a cycle.

We could easily use a hashset to detect a cycle. We would store all our nodes (the object reference, not the value since multiple nodes can have the same values) in our set and check for each node's existence.

```javascript
function hasCycle(head) {
    const visited = new Set();
    while (head !== null) {
        if (visited.has(head)) {
            return true; // Cycle found
        }
        visited.add(head);
        head = head.next;
    }
    return false; // No cycle
}
```

While this will work, this solution uses O(n)O(n) space due to the hash set. We can solve this problem with less space using the `fast` and `slow` pointer technique.

The idea is that if there is indeed a cycle, our fast pointer will eventually meet our slow pointer. They will always meet and the fast pointer won't skip over the slow pointer because at each iteration, the fast pointer gets one position closer to the slow pointer.

```javascript
function hasCycle(head) {
    let slow = head, fast = head;
    while (fast != null && fast.next != null) {
        slow = slow.next;
        fast = fast.next.next;
        if (slow == fast) {
            return true;
        }
    }
    return false;
}
```

![image](https://imagedelivery.net/CLfkmk9Wzy8_9HRyug4EVA/9a01bace-4b54-4091-b6ea-e0d6bfd3f800/sharpen=1)

#### Get Head of Cycle

> Q: Determine if a Linked List has a cycle and return the head.

The tricky part about this problem is finding where the cycle starts. Sure, we can use our fast and slow pointers to detect a cycle, but the node at which the slow and fast meet might not necessarily be the node where the cycle starts.

The way to solve this problem is to initialize another slow pointer, call it `slow2`, that points to the head of the linked list once our initial slow and fast pointers have intersected. If `C` is the node where the cycle starts, then the distance from `slow` to `C` and the distance from `slow2` to `C` must be equal.

So, when `slow2` and `slow` meet, we are guaranteed to have arrived at `C`. This technique is simple to implement but not trivial to come up with. You would generally not be expected to come up with this in an interview.

```javascript
function cycleStart(head) {
    let slow = head, fast = head;
    while (fast != null && fast.next != null) {
        slow = slow.next;
        fast = fast.next.next;
        if (slow == fast) {
            break;
        }
    }
    if (fast == null || fast.next == null) {
        return null;
    }
    let slow2 = head;
    while (slow != slow2) {
        slow = slow.next;
        slow2 = slow2.next;
    }
    return slow;
}
```

Thee time complexity of the above is O(n)O(n) where nn is the length of the Linked List, with O(1)O(1) space.

![image](https://imagedelivery.net/CLfkmk9Wzy8_9HRyug4EVA/7ac41b86-462f-4e47-5eaf-03a845802200/sharpen=1)

#### Mathematical Proof of Floyd's Tortoise and Hare

1.1. Let the distance between the head node and the node at which the cycle starts be denoted by $P$.

2.2. Let the length of the cycle be denoted by $C$.

3.3. Let the distance from the node at which `slow` and `fast` intersect to the node at which the cycle begins, be denoted by $X$.

Using this information, we can derive that the distance between the start of the cycle and the node at which `fast` and `slow` intersect is $C−X$.

We know that 2∗slow=fast2∗slow=fast. Using the information above, let's rewrite this equation in terms of the $C,X,PC,X,P$, we get the following.

> **Step 1**: Rewrite in terms of C,X,PC,X,P

$2(P+C−X)=P+C+C−X$

> **Step 2**: Expand the brackets

$2P+2C−2X=P+2C−X$

> **Step 3:** Now, we can bring like terms to the left side, which results in the following

$P−X=0$

> **Step 4:** Isolate P

$P=X$

So if $P=X$, it must be the case that `slow` and `slow2` are equally as far from the node where the cycle starts, due to the definition of $Point$ $1$ and $2$ above.

### Suggested problems
1. [Middle of the Linked List](https://neetcode.io/problems/middle-of-the-linked-list/question?list=neetcode150)
2. [Maximum Twin Sum Of A Linked List](https://neetcode.io/problems/maximum-twin-sum-of-a-linked-list/question?list=neetcode150)
3. [Linked List Cycle](https://neetcode.io/problems/linked-list-cycle-detection/question?list=neetcode150)
4. [Find The Duplicate Number](https://neetcode.io/problems/find-duplicate-integer/question?list=neetcode150)