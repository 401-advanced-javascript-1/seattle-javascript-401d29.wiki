Stacks are an important concept to understand. They are similar to linked lists, however follow either the 'First in last out' or 'Last in first out' rules. The top node of the stack is analogous to the head of a linked list. There are 4 common functions used to manipulate stacks. These are similar to the array functions:

- Push: pushes a new stack element to the top of the set. The new node must have a next value of the current top node.
- Pop: removes a node from the top of a stack. The new top node must be assigned the property "top".
- Peek: enables you to "peek" at the top node of a stack. This is typically done before popping the top node.

Queues are similar to stacks, however new nodes are added to the end, rather than the start, similar to getting in line. Methods for queues are:

- Enqueue: adds a new node to the end of the queue. The new node's next must reference the current end node, and the end node's next must be updated from null.
- Dequeue: removes the node at the beginning of the queue and sets it's next value to null. The second node must be set to front.  
- Peek: enables viewing of the front node of the queue. This should be done before dequeueing a node from the queue.