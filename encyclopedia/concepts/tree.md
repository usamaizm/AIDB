# Tree

**Category:** hierarchical / relationship structure  
**Status:** exploring

## Summary

A tree is a hierarchical structure of nodes connected by parent-child
relationships, branching outward from a single root. Each node except the
root has exactly one parent, and there are no cycles.

## Why it matters

Trees are a natural way to organise knowledge that genuinely nests:
categories within categories, documents within collections, or a task
broken down into subtasks.

Examples:
- category hierarchy
- document outline
- directory structure
- task decomposition

## Core idea

A tree is a restricted form of [graph](graph.md): it keeps hierarchy and
ancestry explicit and easy to traverse, at the cost of giving every node
exactly one parent. Where a concept belongs in several places at once, a
graph or [diamond lattice](diamond-lattice.md) fits better than forcing a
single canonical parent.

## Related concepts

- [graph](graph.md)
- [diamond-lattice](diamond-lattice.md)
- [list](list.md)
- [document](document.md)

## Open question

When should AIDB present a hierarchy as a tree, and when is the tree only
one view over an underlying graph?
