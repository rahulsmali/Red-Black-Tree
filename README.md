# Red-Black Tree Implementation in C

## Overview

This project implements a **Red-Black Tree**, a self-balancing Binary Search Tree (BST) that maintains balance through color properties and rotations. The tree guarantees efficient search, insertion, and deletion operations with a time complexity of **O(log n)**.

## Features

- Insert nodes into the Red-Black Tree
- Delete nodes from the Red-Black Tree
- Search for a key
- Inorder Traversal
- Preorder Traversal
- Postorder Traversal
- Automatic balancing using:
  - Left Rotation
  - Right Rotation
  - Recoloring

## Red-Black Tree Properties

A Red-Black Tree follows these rules:

1. Every node is either Red or Black.
2. The root node is always Black.
3. All leaf nodes (NIL nodes) are Black.
4. If a node is Red, both its children must be Black.
5. Every path from a node to its descendant NIL nodes contains the same number of Black nodes.

These properties ensure the tree remains approximately balanced.

## Project Structure

```
RedBlackTree/
│
├── red_black_tree.c
├── red_black_tree.h
├── main.c
└── README.md
```

## Compilation

Using GCC:

```bash
gcc main.c red_black_tree.c -o rbt
```

## Execution

```bash
./rbt
```

## Example

### Input

```text
Insert: 10
Insert: 20
Insert: 30
Insert: 15
```

### Output

```text
Inorder Traversal:
10 15 20 30
```

## Time Complexity

| Operation | Complexity |
|------------|------------|
| Search | O(log n) |
| Insert | O(log n) |
| Delete | O(log n) |
| Traversal | O(n) |

## Applications

- Database indexing
- Memory management
- Compiler implementations
- Associative containers (Map, Set)
- Operating systems scheduling

## Technologies Used

- C Programming
- Data Structures
- Algorithms

## Learning Outcomes

Through this project, I gained experience in:

- Self-balancing binary search trees
- Tree rotations
- Dynamic memory management
- Algorithm optimization
- Data structure implementation in C

## Author

**Rahul Suresh Mali**

- B.Tech Mechatronics Engineering
- Embedded Systems & Software Development Enthusiast

## License

This project is open-source and available under the MIT License.