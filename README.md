# 🎓 Student Management System (Java + MySQL)



---

## 🚀 Features
- ➕ Add Student (Name, Age, Grade)
- 📋 View All Students
- ✏️ Update Student (by ID)
- ❌ Delete Student (by ID)
- 🔍 Search Student (by Name)
- 🚪 Exit the Program

---

## ⚙️ Requirements
- Java JDK 8 or later  
- MySQL Server (running locally or remote)  
- MySQL JDBC Driver (Connector/J) added to your project  

---

## 🛠️ Database Setup
1. Open MySQL and create a database:

```sql
CREATE DATABASE studentdb;

2. Update your DBConnection.java file with your own credentials:

private static final String URL = "jdbc:mysql://localhost:3306/studentdb";
private static final String USER = "root";          // your MySQL username
private static final String PASSWORD = "password";  // your MySQL password

3. The program will automatically create the students table if it does not exist
CREATE TABLE IF NOT EXISTS students (
    id INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(50) NOT NULL,
    age INT NOT NULL,
    grade VARCHAR(5) NOT NULL
);

PROJECT STRUCTURE

.
├── DBConnection.java   # Handles DB connection (JDBC)
├── StudentDAO.java     # Data Access Object with CRUD methods
├── StudentApp.java     # Main console application
└── README.md           # Documentation

EXAMPLE
=== Student Management System ===
1. Add Student
2. View Students
3. Update Student
4. Delete Student
5. Search Student by Name
6. Exit
Choose an option: 1
Enter name: John
Enter age: 20
Enter grade: A
 Student added successfully!

