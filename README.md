<div align="center">

# Student Performance Management System

A menu-driven C++ console app for managing student records and performance stats, built from scratch on a singly linked list.

`C++17` · `CLI` · `Singly Linked List` · `0% AI`

</div>

---

Linked lists look simple on a whiteboard until you actually wire up dynamic memory, pointer traversal, and node deletion inside a working app. I built this solo in pure C++17—no AI, no boilerplate—to get real hands-on practice with OOP and manual data structures instead of just reading about them.

Everything runs from a clean terminal menu so you can manage records, pull quick stats, and find the class topper in a few keystrokes.

### What it does

- **Student CRUD:** Add new student records, look up students by ID, update existing entries, and delete nodes cleanly.
- **Performance view:** Display individual or full class records directly in the console.
- **Class insights:** Automatically identifies the class topper and computes overall performance statistics.

### Build & run

Requires a C++17 compiler (compiled cleanly with strict warning flags).

```bash
git clone [https://github.com/Cran7ax/student-performance-management.git](https://github.com/Cran7ax/student-performance-management.git)
cd student-performance-management

g++ -std=c++17 -Wall -Wextra -Wpedantic "Student Performance Management System.cpp" -o student_manager
./student_manager        # Windows: student_manager.exe
```

<details>
<summary><strong>Under the hood & structure</strong></summary>

```text
student-performance-management/
└── Student Performance Management System.cpp   # OOP classes, linked list ops & CLI menu
```

**Core concepts implemented:**
- **Object-Oriented Programming:** Encapsulated classes and objects handling student records and list state.
- **Singly Linked List:** Manual node insertion, ID lookup, in-place updates, and pointer relinking on deletion.
- **Dynamic Memory & Traversal:** Heap-allocated nodes traversed and managed directly with raw pointers.
- **Strict Compilation:** Built against `-std=c++17 -Wall -Wextra -Wpedantic` to catch edge cases early.

*Scope note: Records currently live in memory for the duration of the session and reset when the program exits.*

</details>

### Still on the list

- File persistence so student records survive restarts
- Sorting views (by ID, grade, or rank)
- Splitting the monolith into separate header and source files 👀

---

<div align="center">
  <sub>Built from scratch in C++17 · No AI, raw pointers, and zero segfaults (mostly) 🥀</sub>
</div>
