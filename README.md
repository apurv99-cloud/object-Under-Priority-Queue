# PriorityQueue with Custom Objects in Java

This project demonstrates how to use Java's PriorityQueue with custom objects
by implementing the Comparable interface.

## Concept Used
- PriorityQueue
- Comparable Interface
- Object Comparison
- Min-Heap behavior

## Problem Statement
Store Student objects in a PriorityQueue and retrieve them in ascending order
based on their rank.

## Implementation Details
- Student class implements Comparable<Student>
- compareTo() is overridden using Integer.compare()
- PriorityQueue automatically maintains ordering

## Output
Students are printed in increasing order of rank.

## Time Complexity
- Insertion: O(log n)
- Removal: O(log n)

## Key Learning
PriorityQueue does not sort elements completely.
It only guarantees that the highest-priority element is always at the head.
