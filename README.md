# ✅ Java Swing To-Do App

## 📌 Objective
A simple **Java Swing** desktop application to manage a to-do list with **Add** and **Delete** functionality.  
This project demonstrates **Java GUI programming** using `JFrame`, `JButton`, `JTextField`, and `JList`.

## 🛠 Tools Used
- Java (JDK 17+ recommended)
- IntelliJ IDEA Community Edition / Eclipse / VS Code
- Swing (Java built-in GUI library)

## 📂 Project Structure
ToDoApp.java


## 🚀 Features
- Add tasks using a text field and **"Add Task"** button.
- Delete selected tasks using the **"Delete Task"** button.
- Scrollable task list (`JScrollPane` for long lists).
- Input validation for empty text or no selection.
- Simple and clean UI.

## 📜 Class Overview
### **ToDoApp**
- `taskInput` → `JTextField` to enter a task.
- `taskList` → `JList` to display tasks.
- `taskListModel` → `DefaultListModel` to store tasks.
- `addButton` → Adds a new task to the list.
- `deleteButton` → Removes the selected task from the list.

## 🖥 How to Run

### **1. Compile the Program**
javac ToDoApp.java
Run the Program
java ToDoApp

Sample Output (GUI)
When you run the program, a Swing window will appear:
Enter a task in the text field → Click Add Task → Task appears in the list.
Select a task from the list → Click Delete Task → Task is removed.

```bash
javac ToDoApp.java
