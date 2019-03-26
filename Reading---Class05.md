Quiz - Linked Lists:

1. What is the difference between a singly and doubly linked list?
- A: Singly linked lists travel in one direction since each node only has a reference to the next node in the list. Doubly linked lists can travel in both directions as each node will have a reference to the previous and next node.

2. What is the best type of method to traverse a linked list?
- A: A while loop

3. How do we know when we've traversed to the last node in a linked list?
- A: The last node in a linked list will have a next reference of null.

4. Describe the process of adding a node to a linked list.
- A: If we want to add a node to the beginning of the list, we must instantiate a new Node object.  This node object's next should reference the current head node. Next, the head node for the linked list should be set to the new node we just created.