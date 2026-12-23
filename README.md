
# Student Management System

## Project Overview

The **Student Management System** is a console-based Python application developed to manage student records. It allows users to add, view, search, update, and delete student information.

The application uses Python dictionaries to store student records and file handling to save and load data from a text file. This helps preserve student information even after the program is closed.

## Project Objectives

- Develop a basic student record management application using Python.
- Understand how to perform CRUD operations.
- Practice using Python functions, dictionaries, loops, and conditional statements.
- Implement file handling to store and retrieve student data.

## Features

1. **Add Student:** Add a new student using roll number, name, and marks.
2. **View Students:** Display all available student records.
3. **Search Student:** Find a student using their roll number.
4. **Update Marks:** Update the marks of an existing student.
5. **Delete Student:** Remove a student record using their roll number.
6. **Save and Load Data:** Store student records in a text file and load them when the application starts.

## Technologies Used

- Python 3
- Jupyter Notebook
- File Handling

## Python Concepts Used

- Variables and Data Types
- Dictionaries
- Functions
- Loops
- Conditional Statements
- File Handling
- Exception Handling

## Student Information

The application manages the following student details:

| Field | Description |
|---|---|
| Roll Number | Unique identification number of a student |
| Name | Student's name |
| Marks | Student's marks |

## Project Structure

```text
Student-Management-System/
│
├── Python-Student Management System.ipynb
├── students.txt
└── README.md
```

## How to Run the Project

1. Download or clone this repository.
2. Make sure Python 3 and Jupyter Notebook are installed.
3. Open Jupyter Notebook.
4. Open `Python-Student Management System.ipynb`.
5. Run the application code cell.
6. Select an option from the displayed menu to manage student records.

## Application Menu

```text
Student Management System

1. Add Student
2. View Students
3. Search Student
4. Update Marks
5. Delete Student
6. Exit
```

## Data Storage

The application uses a text file named `students.txt` to store student records.

- `save_data()` saves the student dictionary into the text file.
- `load_data()` reads the stored records when the application starts.
- Student data is saved when the user selects the Exit option.

This allows the application to retain student records between program executions.

## Future Improvements

- Add more student details, such as email and course.
- Implement input validation.
- Prevent duplicate roll numbers.
- Integrate a MySQL or SQLite database.
- Develop a graphical user interface (GUI).

## Conclusion

This project provides practical experience in Python programming and basic record management. It demonstrates how dictionaries, functions, conditional statements, loops, and file handling can be used to build a simple student management application.
