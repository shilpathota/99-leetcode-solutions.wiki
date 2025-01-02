# Insert into Sorted Circular Linked List

## LEet code Link - https://leetcode.com/problems/insert-into-a-sorted-circular-linked-list/description/

## Complexity - Medium

## Description
Given a Circular Linked List node, which is sorted in non-descending order, write a function to insert a value insertVal into the list such that it remains a sorted circular list. The given node can be a reference to any single node in the list and may not necessarily be the smallest value in the circular list.

If there are multiple suitable places for insertion, you may choose any place to insert the new value. After the insertion, the circular list should remain sorted.

If the list is empty (i.e., the given node is null), you should create a new single circular list and return the reference to that single node. Otherwise, you should return the originally given node.

 

#### Example 1:

<img src="https://assets.leetcode.com/uploads/2019/01/19/example_1_before_65p.jpg" />

```
Input: head = [3,4,1], insertVal = 2
Output: [3,4,1,2]
Explanation: In the figure above, there is a sorted circular list of three elements. You are given a reference to the node with value 3, and we need to insert 2 into the list. The new node should be inserted between node 1 and node 3. After the insertion, the list should look like this, and we should still return node 3.
```
<img src="https://assets.leetcode.com/uploads/2019/01/19/example_1_after_65p.jpg" />

#### Example 2:
```
Input: head = [], insertVal = 1
Output: [1]
Explanation: The list is empty (given head is null). We create a new single circular list and return the reference to that single node.
```
#### Example 3:
```
Input: head = [1], insertVal = 0
Output: [1,0]
``` 

#### Constraints:
```
The number of nodes in the list is in the range [0, 5 * 104].
-106 <= Node.val, insertVal <= 106
```

## Solution
First of all, let us define the skeleton of two-pointers iteration algorithm as follows:

As we mentioned in the intuition, we loop over the linked list with two pointers (i.e. prev and curr) step by step. The termination condition of the loop is that we get back to the starting point of the two pointers (i.e. prev == head)

During the loop, at each step, we check if the current place bounded by the two pointers is the right place to insert the new value.

If not, we move both pointers one step forwards.

Now, the tricky part of this problem is to sort out different cases that our algorithm should deal with within the loop, and then design a concise logic to handle them sound and properly. Here we break it down into three general cases.

Case 1). The value of new node sits between the minimal and maximal values of the current list. As a result, it should be inserted within the list.

<img src="https://leetcode.com/problems/insert-into-a-sorted-circular-linked-list/Figures/708/708_case_1.png" />

As we can see from the above example, the new value (6) sits between the minimal and maximal values of the list (i.e. 1 and 9). No matter where we start from (in this example we start from the node {3}), the new node would end up being inserted between the nodes {5} and {7}.

The condition is to find the place that meets the constraint of {prev.val <= insertVal <= curr.val}.

Case 2). The value of new node goes beyond the minimal and maximal values of the current list, either less than the minimal value or greater than the maximal value. In either case, the new node should be added right after the tail node (i.e. the node with the maximal value of the list).

<img src = "https://leetcode.com/problems/insert-into-a-sorted-circular-linked-list/Figures/708/708_case_2_1.png" />

<img src="https://leetcode.com/problems/insert-into-a-sorted-circular-linked-list/Figures/708/708_case_2_2.png" />

Firstly, we should locate the position of the tail node, by finding a descending order between the adjacent, i.e. the condition of {prev.val > curr.val}, since the nodes are sorted in ascending order, the tail node would have the greatest value of all nodes.

Furthermore, we check if the new value goes beyond the values of tail and head nodes, which are pointed by the prev and curr pointers respectively.

The Case 2.1 corresponds to the condition where the value to be inserted is greater than or equal to the one of tail node, i.e. {insertVal >= prev.val}.

The Case 2.2 corresponds to the condition where the value to be inserted is less than or equal to the head node, i.e. {insertVal <= curr.val}.

Once we locate the tail and head nodes, we basically extend the original list by inserting the value in between the tail and head nodes, i.e. in between the prev and curr pointers, the same operation as in the Case 1.

Case 3). Finally, there is one case that does not fall into any of the above two cases. This is the case where the list contains uniform values.

Though not explicitly stated in the problem description, our sorted list can contain some duplicate values. And in the extreme case, the entire list has only one single unique value.

<img src="https://leetcode.com/problems/insert-into-a-sorted-circular-linked-list/Figures/708/708_case_3.png" />

In this case, we would end up looping through the list and getting back to the starting point.

The followup action is just to add the new node after any node in the list, regardless the value to be inserted. Since we are back to the starting point, we might as well add the new node right after the starting point (our entrance node).

Note that, we cannot skip the iteration though, since we have to iterate through the list to determine if our list contains a single unique value.

The above three cases cover the scenarios within and after our iteration loop. There is however one minor corner case we still need to deal with, where we have an empty list. This, we could easily handle before the loop.

```java
/*
// Definition for a Node.
class Node {
    public int val;
    public Node next;

    public Node() {}

    public Node(int _val) {
        val = _val;
    }

    public Node(int _val, Node _next) {
        val = _val;
        next = _next;
    }
};
*/

class Solution {
    public Node insert(Node head, int insertVal) {
        if(head == null){
            Node newnode = new Node(insertVal);
            newnode.next=newnode;
            return newnode;
        } 
        Node prev = head;
        Node curr = head.next;
        boolean toInsert  = false;
        do{
            if(prev.val<=insertVal && insertVal <=curr.val){
                toInsert = true;
            }
            else if(prev.val>curr.val){
                if(insertVal >=prev.val || insertVal <=curr.val){
                    toInsert = true;
                }
            }
            if(toInsert){
                prev.next = new Node(insertVal,curr);
                return head;
            }
            prev= curr;
            curr=curr.next;
        }while(prev!=head);
        prev.next = new Node(insertVal,curr);
        return head;
    }
}
```
#### Complexity
Time Complexity: O(N) where N is the size of list. In the worst case, we would iterate through the entire list.

Space Complexity: O(1). It is a constant space solution.
