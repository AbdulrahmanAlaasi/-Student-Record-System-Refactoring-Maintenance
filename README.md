# Student Record System: Refactoring & Maintenance

This project focuses on the **Software Maintenance and Evolution** of a Java-based Student Record System. The primary goal was to identify "Code Smells" and apply industry-standard refactoring techniques to transform legacy-style code into a maintainable, modern implementation.

## 🛠️ System Overview
[cite_start]The application is a management tool for students, courses, and grades using in-memory data structures like `ArrayList` and `HashMap`[cite: 45, 54].



## 🔍 Identified Code Smells
Prior to refactoring, the following weaknesses were documented:
- [cite_start]**God Class:** All logic was centralized in a single class with too many responsibilities[cite: 121].
- [cite_start]**Primitive Obsession:** Excessive reliance on primitives for data that required more robust types[cite: 125].
- [cite_start]**Feature Envy:** High coupling where methods in the main class were overly dependent on the internal fields of data classes[cite: 125, 510].
- [cite_start]**Duplicate Logic:** Repeated patterns across management modules and menu systems[cite: 318].

## 🚀 Refactoring with jSparrow
[cite_start]Using the **jSparrow** static analysis tool, the following refactorings were implemented to improve code quality without altering core functionality[cite: 1078, 1082]:

- [cite_start]**Immutability:** Applied the `final` modifier to fields and local variables to improve clarity and safety[cite: 135].
- [cite_start]**Lambda Expressions:** Replaced verbose anonymous classes with modern Lambda functions (e.g., in `removeIf` operations)[cite: 135, 1080].
- [cite_start]**Modern Syntax:** Used the **Diamond Operator** to reduce verbosity in generic declarations[cite: 135].
- [cite_start]**Logic Simplification:** Utilized `putIfAbsent()` and ternary operators to streamline complex conditional blocks[cite: 135, 194].
- [cite_start]**Clean Output:** Refactored manual string concatenation into `String.format()` for better maintainability[cite: 135, 1080].

## 📂 Key Components
- [cite_start]`StudentRecordSystem.java`: The core engine featuring refactored management and reporting logic[cite: 1076].
- [cite_start]`Student`, `Course`, `Grade`: Clean data classes with encapsulated fields and accessor methods[cite: 88, 1013, 1054].

## 📈 Impact
[cite_start]The refactored file demonstrates significantly improved readability and follows modern Java best practices, making it easier for future developers to extend the system with features like persistent storage or a GUI[cite: 1078, 129].
