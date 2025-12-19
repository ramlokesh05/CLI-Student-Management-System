# Student Management System - Command Line Application

A simple and intuitive command-line student management system built with Java and Maven.

## Features

✅ **Add Students** - Register students with ID, name, age, and grade  
✅ **View All Students** - Display all students in a formatted table  
✅ **Search by Name** - Find students by name  
✅ **Update Student** - Modify student information  
✅ **Delete Students** - Remove students by ID  
✅ **Statistics** - View student count and grade distribution  

## Requirements

- Java 17 or higher
- Maven 3.6 or higher
- Windows Command Prompt

## Quick Start

### Option 1: Using Batch File (Easiest)
```cmd
run-cli.bat
```

### Option 2: Using Maven
```cmd
mvn clean compile exec:java
```

### Option 3: Build and Run JAR
```cmd
mvn clean package
java -jar target/student-management-cli-1.0.0.jar
```

## Usage

The application provides an interactive menu with the following options:

**1. Add New Student**
   - Enter student ID (e.g., "S001")
   - Enter name (e.g., "John Doe")
   - Enter age (e.g., 20)
   - Enter grade (e.g., "A")

**2. View All Students**
   - Displays a formatted table of all students
   - Shows student count

**3. Search Student by Name**
   - Find students by name (partial match)
   - Shows matching students

**4. Update Student**
   - Lists all students
   - Update student information by ID

**5. Delete Student**
   - Lists all students
   - Delete by entering the student ID

**6. Exit**
   - Close the application

## Sample Grades

- A (Excellent)
- B (Good)
- C (Average)
- D (Below Average)
- F (Fail)

## Project Structure

```
src/main/java/com/student/
├── Student.java                # Student entity/model
├── StudentService.java         # Business logic layer
└── StudentManagementCLI.java   # Command-line interface
```

## Sample Data

The application includes sample students to demonstrate functionality:
- S001 - John Doe, Age: 20, Grade: A
- S002 - Jane Smith, Age: 21, Grade: B
- S003 - Bob Johnson, Age: 19, Grade: A

## Notes

- All data is stored in-memory (not persistent between runs)
- Student IDs must be unique
- Age must be a positive number
- Grade must be a valid letter grade (A, B, C, D, F)

## Building

To create an executable JAR file:
```cmd
mvn clean package
```

The JAR will be created in `target/expense-tracker-cli-1.0.0.jar`

## License

MIT License - Free to use and modify
# CLI-expense-tracker-
# CLI-Student-Management-System
