# DSA-ABA — Data Structures & Algorithms Project

Activity-Based Assessment (ABA) implementation of core Data Structures and Algorithms in C.

## Team Members

| Name | USN |
| :--- | :--- |
| **ADITHYA S R** | `4BD25CS003` |
| **ADITYA C UMARANI** | `4BD25CS004` |
| **ADITYA GOBBUR** | `4BD25CS005` |
| **BADAL KASHYAP** | `4BD25CS024` |

## Problem List

| # | Topic | Problem Name | Directory |
| :-: | :--- | :--- | :--- |
| 01 | Stacks & Queues | Infix to Postfix Conversion | [`01_infix_to_postfix`](./01_stack_queue/01_infix_to_postfix) |
| 02 | Stacks & Queues | Circular Queue | [`02_circular_queue`](./01_stack_queue/02_circular_queue) |
| 03 | Binary Trees | Level-Order Creation & Traversals | [`03_binary_tree_level_order`](./02_trees/03_binary_tree_level_order) |
| 04 | Binary Trees | Binary Tree Utilities | [`04_binary_tree_utilities`](./02_trees/04_binary_tree_utilities) |
| 05 | Threaded Trees | Right-Threaded Binary Search Tree | [`05_right_threaded_bst`](./03_threaded_trees/05_right_threaded_bst) |
| 06 | Threaded Trees | Double-Threaded Binary Search Tree | [`06_double_threaded_bst`](./03_threaded_trees/06_double_threaded_bst) |
| 07 | Binary Search Trees | BST Operations (Search & Traversals) | [`07_bst_operations`](./04_bst/07_bst_operations) |
| 08 | Binary Search Trees | BST Deletion & Lowest Common Ancestor | [`08_bst_deletion_lca`](./04_bst/08_bst_deletion_lca) |
| 09 | Graphs | Adjacency Matrix, DFS & BFS | [`09_adjacency_matrix_dfs_bfs`](./05_graphs/09_adjacency_matrix_dfs_bfs) |
| 10 | Graphs | Dijkstra's Shortest Path (Cities) | [`10_dijkstra_cities`](./05_graphs/10_dijkstra_cities) |
| 11 | Hashing | Linear Probing (Employee Records) | [`11_employee_linear_probing`](./06_hashing/11_employee_linear_probing) |
| 12 | Hashing | Separate Chaining (Student Records) | [`12_student_chaining`](./06_hashing/12_student_chaining) |
| 13 | Leftist Trees | Leftist Min-Heap | [`13_leftist_heap`](./07_leftist_trees/13_leftist_heap) |
| 14 | Leftist Trees | Task Scheduler using Leftist Tree | [`14_task_scheduler_leftist`](./07_leftist_trees/14_task_scheduler_leftist) |

## Usage

Each problem folder contains `main.c`, `input.txt`, `output.txt`, and its own `README.md`.

Run all programs:
```bash
./run_all.sh
```

Or compile and run an individual program:
```bash
gcc main.c -o main && ./main < input.txt
```
