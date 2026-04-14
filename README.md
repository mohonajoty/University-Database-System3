# University-Database-System3

This SQL project demonstrates the basic concepts of relational database management using Structured Query Language (SQL). The University Join Lab system manages data of departments, students, courses, and enrollments. It ensures data accuracy and proper relationships between tables using different constraints and SQL operations.

Key Principles of Database Design

The project follows important database design rules:

Data Integrity
Uses primary keys and foreign keys to keep data accurate and consistent.

Data Validation
Applies rules like NOT NULL, UNIQUE, and CHECK to avoid invalid data (such as negative credit or marks outside 0–100).

Relationship Management
Builds relationships between tables using foreign keys:
DEPARTMENT ↔ STUDENT
DEPARTMENT ↔ COURSE
STUDENT ↔ ENROLLMENT ↔ COURSE

Controlled Data Access
Uses SQL queries (SELECT, JOIN, WHERE) to retrieve and manage data properly.

Structured Design
Maintains a clean and organized relational database structure.

Program Demonstration Steps

The execution of this project shows important database operations:

● Four tables (DEPARTMENT, STUDENT, COURSE, ENROLLMENT) are created.

● Sample data is inserted into all tables carefully.

● INNER JOIN is used to combine data from multiple tables.

● LEFT JOIN is used to show all records, even if no match exists.

● GROUP BY is used to count students and courses.

● Aggregate functions (COUNT, AVG, MIN, MAX) are used to analyze marks.

● HAVING is used to filter grouped data.

● WHERE and LIKE are used to search and filter specific data.

● Sorting and limiting (ORDER BY, LIMIT) are used to show top results.

● All constraints ensure valid and reliable data in the database.

Conclusion

This project helps to understand how to design a relational database, connect multiple tables, and retrieve useful information using SQL queries. It improves logical thinking and practical skills in database management.
