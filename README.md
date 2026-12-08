# Nearest Common Ancestor

A small project for studying recursion on binary trees and finding the nearest common ancestor of two nodes.

## About

The nearest common ancestor (LCA) of two nodes in a binary tree is the lowest node that has both nodes in its subtree.

This repository is intended to explore a recursive solution to that problem.

## How It Works

Starting from the root of the binary tree, the solution can be implemented recursively:

1. Return the current node if it is either target node.
2. Search recursively in the left subtree.
3. Search recursively in the right subtree.
4. Return the current node if both searches find a target.
5. Return whichever search result is not `null`.

## Example

For a binary tree:

```text
        3
       / \
      5   1
     / \ / \
    6  2 0  8
      / \
     7   4
```

The nearest common ancestor of nodes `5` and `1` is `3`, while the nearest common ancestor of nodes `5` and `4` is `5`.

## Complexity

The recursive approach visits the relevant nodes in the tree:

- **Time complexity:** `O(n)`, where `n` is the number of nodes.
- **Auxiliary space complexity:** `O(h)`, where `h` is the tree height, for the recursion stack.