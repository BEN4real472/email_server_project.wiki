# Data Structures and Algorithms

## Hash Map (User and mailbox lookup)
- Purpose: store and retrieve users/mailboxes efficiently
- Expected performance: O(1) average-case for insert/lookup/delete
- Collision strategy: separate chaining (robust under dynamic load)

## Queue (Outbound delivery)
- Purpose: FIFO delivery of messages
- Expected performance: O(1) enqueue/dequeue (linked-list / deque style)

## Sorting (Inbox ordering)
- Merge Sort chosen for inbox/contact sorting
- Performance: O(n log n) best/average/worst case
- Bubble Sort rejected due to O(n^2) average/worst-case performance
