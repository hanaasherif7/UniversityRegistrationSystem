# 🎓 University Course Registration System

A console-based University Course Registration System implemented in Java. This project demonstrates the use of custom **Multi-Linked Lists** (Sparse Matrix representation) and **Stacks** to manage students, courses, enrollments, and Undo/Redo operations efficiently.

---

## 📋 Table of Contents
- [Features](#-features)
- [Data Structures & Architecture](#-data-structures--architecture)
- [Business Rules & Constraints](#-business-rules--constraints)
- [Getting Started](#-getting-started)
- [Menu Options](#-menu-options)
- [Project Structure](#-project-structure)

---

## ✨ Features

* **Student & Course Management:** Add and remove students or courses dynamically. Removing a student or course automatically cleans up all associated enrollment records.
* **Sorted Enrollments:** Enrollments are automatically inserted in ascending order by ID, ensuring instant sorted retrieval without extra sorting overhead.
* **Bidirectional Lookup:** 
  * View all courses a specific student is enrolled in.
  * View all students enrolled in a specific course.
* **Validation & Status Checks:**
  * Check if a course has reached maximum capacity.
  * Check if a student has a standard ("Normal") course load.
  * Track the most recently added student and course.
* **Undo / Redo Support:** Revert or re-apply enrollment and removal actions using a dual-stack history mechanism.

---

## 🏗️ Data Structures & Architecture

This system avoids built-in Java Collections for its core entities, relying instead on custom pointer-based structures:

1. **Custom Multi-Linked List (`Node`, `student`, `course`):**
   * **Student List:** A singly linked list (`next` pointers) storing all registered students.
   * **Course List:** A singly linked list (`next` pointers) storing all available courses.
   * **Enrollment Intersection Nodes:** Each enrollment creates a `Node(sID, cID)` that bridges both lists:
     * `sc` pointer links to the next course for that specific student.
     * `next` pointer links to the next student in that specific course.
2. **Dual Stack (`stack`, `Action`):**
   * Uses `undostack` and `redostack` (`java.util.Stack`) to record `Action` objects (`enroll` or `remove`), allowing users to step backward and forward through registration changes.

---

## 📏 Business Rules & Constraints

* **Unique IDs:** Duplicate Student IDs or Course IDs are rejected.
* **Course Capacity:** A single course can hold a maximum of **30 students** (`isFullCourse`).
* **Student Course Load:** 
  * A student can enroll in a maximum of **7 courses**.
  * A **"Normal" student** is defined as having between **2 and 7** active course enrollments (`isNormalStudent`).

---

## 🚀 Getting Started

### Prerequisites
* **Java Development Kit (JDK)** 8 or higher installed on your machine.

### Compilation & Execution

1. **Clone the repository:**
   ```bash
   git clone https://github.com/your-username/university-registration-system.git
   cd university-registration-system
   ```

2. **Compile the Java file:**
   Make sure the file is placed inside a directory named `project` to match `package project;`.
   ```bash
   javac project/Project.java
   ```

3. **Run the application:**
   ```bash
   java project.Project
   ```

---

## 🖥️ Menu Options

When you run the application, you will be greeted with an interactive CLI menu:

| Option | Action | Description |
| :---: | :--- | :--- |
| **1** | Add Student | Register a new student by ID |
| **2** | Add Course | Create a new course by ID |
| **3** | Remove Student | Delete a student and remove them from all enrolled courses |
| **4** | Remove Course | Delete a course and unenroll all associated students |
| **5** | Enroll Student | Enroll a student in a course (maintains sorted order) |
| **6** | Remove Enrollment | Drop a student from a specific course |
| **7** | List Courses by Student | Display all courses a student is taking |
| **8** | List Students by Course | Display all students enrolled in a course |
| **9** | Get Last Student Added | Retrieve the ID of the most recently added student |
| **10** | Get Last Course Added | Retrieve the ID of the most recently added course |
| **11** | Is Normal Student | Check if a student is enrolled in 2–7 courses |
| **12** | Is Full Course | Check if a course has reached the 30-student limit |
| **13** | Sort Students by Course ID | List enrolled students sorted by Student ID |
| **14** | Sort Courses by Student ID | List enrolled courses sorted by Course ID |
| **15** | UNDO | Revert the last enrollment or drop action |
| **16** | REDO | Re-apply the last undone action |
| **17** | EXIT | Close the application |

---

## 📂 Project Structure

```text
├── project/
│   └── Project.java    # Contains Node, student, course, Registration, Action, stack, and main Project classes
└── README.md           # Project documentation
```