# Data Structures & Algorithms in C

Core data structures and algorithms implemented from scratch in C (with a couple of C++ variants), written to understand how they work under the hood: memory layout, pointers and time complexity. Each folder has notes and diagrams alongside the code.

## Contents

| Topic | Implementations |
|---|---|
| [Linked lists](linked-lists/) | Singly, doubly and circular linked lists |
| [Stacks](stacks-and-queues/stack/) | Fixed array, dynamic array, linked list (C++) and deque-based (C++) |
| [Queues](stacks-and-queues/queues/) | Linear, circular and linked-list queues |
| [Deques](stacks-and-queues/deque/) | Circular array and linked-list deques |
| [Trees](trees/) | Binary tree (DFS traversals, level-order/BFS, search), binary search tree, n-ary tree |
| [Graphs](graphs/) | Adjacency matrix, adjacency list and edge list representations |
| [Binary search](binary_search/) | Recursive binary search on a sorted array |
| [Bit manipulation](bit-manipulation/) | Exercises with masks, shifts and bitwise operators |

See also [FIFO vs LIFO](stacks-and-queues/fifo-vs-lifo.md) for a short comparison of queue and stack behaviour.

## Build and run

Each file is self-contained, and most include a `main` with a small demo:

```bash
gcc -Wall -o bst trees/binary_search_tree.c && ./bst
clang++ -std=c++17 -o stack stacks-and-queues/stack/deque_stack.cpp && ./stack
```
