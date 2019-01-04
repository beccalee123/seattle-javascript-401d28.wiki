# What is a stack?
A stack is a data structure that consists of Nodes. Each references the next, but does NOT reference the previous.

## Common terminology:
- Push: items put into the stack are pushed
- Pop: nodes or items that are removed from the stack are popped
- Top: the top of the stack
- Peek: when you peek, you view the top node in the stack. If it's empty and you don't peek, you'll get a `NullReferenceException` if you try to pop

## In and Out
Follows FILO/LIFO

# What is a queue?
A queue is a data structure that allows elements to be inserted from one end (rear, aka tail), and deleted from the other end (front, aka head)

## Common terminology:
- Enqueue: nodes or items added to the queue
- Dequeue: nodes or items removed from the queue
- Front: the first node of the queue
- Rear: the last node of the queue
- Peek: when you peek, you view the top node in the stack. If it's empty and you don't peek, you'll get a `NullReferenceException` if you try to pop

## In and Out:
Follows FIFO/LILO


Resource: https://codefellows.github.io/common_curriculum/data_structures_and_algorithms/Code_401/class-10/resources/stacks_and_queues.html