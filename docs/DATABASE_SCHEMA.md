# Database Schema

## Introduction
This database schema is designed to manage data for the Sistem Informasi Madrasah.

## Tables

### 1. Students
- **Description**: Contains information about students.
- **Columns**:
  - `student_id`: INT, Primary Key, Unique identifier for each student.
  - `name`: VARCHAR(100), Name of the student.
  - `age`: INT, Age of the student.
  - `class_id`: INT, Foreign Key, References the Classes table.

### 2. Teachers
- **Description**: Contains information about teachers.
- **Columns**:
  - `teacher_id`: INT, Primary Key, Unique identifier for each teacher.
  - `name`: VARCHAR(100), Name of the teacher.
  - `subject`: VARCHAR(100), Subject taught by the teacher.

### 3. Classes
- **Description**: Contains information about classes.
- **Columns**:
  - `class_id`: INT, Primary Key, Unique identifier for each class.
  - `class_name`: VARCHAR(50), Name of the class.
  - `teacher_id`: INT, Foreign Key, References the Teachers table.

## Relationships
- **Students** belong to **Classes**.
- **Classes** are taught by **Teachers**.

## Normalization Level
The database is in the 3rd Normal Form (3NF).