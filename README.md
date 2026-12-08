# University Course Registration System

A console-based University Course Registration System implemented in Java. This project models the many-to-many relationship between students and courses using an **orthogonal multi-linked list** architecture and supports transaction rollback/re-application via a dual-stack **Undo/Redo** mechanism.

---

## Features

- **Student & Course Management:** Add, remove, query, and display students and courses with duplicate prevention.
- **Orthogonal Multi-Linked List Enrollment:** Links each student to their enrolled courses (`sc` pointers) and each course to its enrolled students (`next` pointers) within a shared `Node` structure, maintaining ascending ID order upon insertion.
- **Business Rule Validation:**
  - Maximum capacity of **30 students** per course (`isFullCourse`).
  - Maximum load of **7 courses** per student.
  - "Normal Student" status verification for students enrolled in **2 to 7 courses** (`isNormalStudent`).
- **Cascading Deletions:** Removing a student or course automatically cleans up all associated enrollment links across both dimensions.
- **Undo / Redo System:** Uses two `java.util.Stack<Action>` instances (`undostack` and `redostack`) to reverse or re-execute enrollment and removal operations.

---

## Data Structure Architecture

Each enrollment record is represented by a single `Node(sID, cID)` that participates in two intersecting singly linked lists:

- **Horizontal (`next`):** Connects all students enrolled in a specific `course` (sorted by `sID`).
- **Vertical (`sc`):** Connects all courses taken by a specific `student` (sorted by `cID`).

```text
Course Head (cID: 101) ──next──> Node(sID: 1, cID: 101) ──next──> Node(sID: 2, cID: 101)
                                        │
                                       sc
                                        ▼
Student Head (sID: 1)  ──sc───> Node(sID: 1, cID: 101) ──sc───> Node(sID: 1, cID: 102)
