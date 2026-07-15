# 31209_2025_Johnette_LearnersLink
# LearnersLink

## Project Overview

**LearnersLink** is an Oracle Database project developed to manage tutoring services within a university environment.

The purpose of this system is to provide a structured platform where students can connect with tutors, request tutoring sessions, manage courses, track payments, and provide feedback.

This project demonstrates the use of Oracle SQL and PL/SQL concepts, including database design, relational modeling, procedures, functions, packages, triggers, and exception handling.

---

# Business Problem
# Students often require additional academic support outside regular lectures to fully understand challenging courses. However, finding qualified peer tutors and organizing tutoring sessions is often difficult and unstructured.

## Project Overview

The **LearnersLink** is an Oracle Database project developed to manage tutoring services within a university environment.

The purpose of this system is to provide a structured platform where students can connect with tutors, request tutoring sessions, manage courses, track payments, and provide feedback.

This project demonstrates the use of **Oracle SQL and PL/SQL** concepts, including database design, relational modeling, procedures, functions, packages, triggers, and exception handling.

---

# Business Problem

Students often experience difficulties finding available tutors, organizing tutoring sessions, and receiving academic support in a structured way.

Tutors also require a system to manage their availability, track tutoring sessions, and maintain student records.

The absence of a centralized system creates challenges in managing tutoring activities efficiently.

## Proposed Solution

The Student Tutoring Platform Database System provides a centralized database solution that:

- Stores student and tutor information
- Manages tutoring sessions
- Organizes courses
- Tracks payments
- Collects student feedback
- Maintains data consistency through database rules

---

# Project Objectives

The main objectives of this project are:

- Design a relational database system for a tutoring platform
- Implement database tables and relationships using Oracle SQL
- Apply constraints to maintain data integrity
- Develop PL/SQL programs for database operations
- Automate business rules using triggers
- Test and validate database functionality

---

# Technologies Used

| Technology | Purpose |
|---|---|
| Oracle Database 21c | Database management system |
| SQL Developer / SQL Plus | Database development environment |
| PL/SQL | Database programming language |
| GitHub | Project documentation and version control |

---

# Database Design

The database was designed using an Entity Relationship Diagram (ERD).

The design process included:

1. Identifying system requirements
2. Identifying entities and relationships
3. Creating the ER Diagram
4. Converting entities into relational tables
5. Defining primary and foreign keys
6. Applying database constraints

## Proposed Solution

LearnersLink provides a centralized database solution that:

- Stores student and tutor information
- Manages tutoring sessions
- Organizes courses
- Tracks payments
- Collects student feedback
- Maintains data consistency through database rules

# Database Tables

The system contains the following main tables:

## Students

Stores information about students using the tutoring platform.

Attributes include:

- Student ID
- Full Name
- Email
- Phone Number
- Faculty
- Year of Study

---

## Tutors

Stores information about students who provide tutoring services.

Attributes include:

- Tutor ID
- Student ID
- Specialization
- Availability

---

## Courses

Stores academic courses available for tutoring.

---

## Tutoring Sessions

Stores information about scheduled tutoring sessions.

Includes:

- Session ID
- Student ID
- Tutor ID
- Course ID
- Date
- Duration

---

## Feedback

Stores student feedback after tutoring sessions.

---

## Payments

Tracks payments made for tutoring services.

---

## Additional Tables

Other supporting tables include:

- BookingRequests
- TutorAvailability
- Notifications
- Administrators

---

# Entity Relationships

The main relationships include:

- One student can request multiple tutoring sessions.
- One tutor can provide multiple tutoring sessions.
- Courses are connected to tutoring sessions.
- Students provide feedback after completed sessions.
- Payments are associated with tutoring services.

Primary keys and foreign keys were implemented to maintain database integrity.

---
LearnersLink

│
├── SQL_Scripts
│   ├── create_tables.sql
│   ├── insert_data.sql
│   └── queries.sql
│
├── PL_SQL
│   ├── TUTORPACKAGE.sql
│   ├── procedures.sql
│   ├── functions.sql
│   └── triggers.sql
│
├── Documentation
│   ├── ER_Diagram.png
│   └── Project_Report.pdf
│
├── Screenshots
│   ├── database_tables.png
│   ├── package_execution.png
│   └── trigger_testing.png
│
└── README.md

# SQL Implementation

The SQL implementation includes:

- Creating database tables
- Defining constraints
- Creating primary keys
- Creating foreign keys
- Inserting sample data
- Writing queries for data retrieval and analysis

---

# PL/SQL Implementation

PL/SQL was used to improve database functionality.

Implemented features include:

## Procedures

Used to perform database operations such as managing tutoring activities.

Examples:

- Adding tutoring sessions
- Updating records
- Processing operations

---

## Functions

Used to return calculated or processed values from database operations.

---

## Packages

A PL/SQL package named:

`TUTORPACKAGE`

was created to organize tutoring-related procedures and functions.

Benefits:

- Better code organization
- Easier maintenance
- Improved database management

---

## Triggers

Triggers were implemented to automatically enforce business rules.

Examples:

- Restricting unauthorized changes
- Maintaining consistency
- Applying security rules

---

# Exception Handling

Exception handling was used to manage errors during database execution.

Examples of errors encountered:

## ORA-00955

**Error:**
Object name already exists.

**Solution:**
Reviewed existing objects and corrected naming conflicts.

---

## ORA-02291

**Error:**
Integrity constraint violation.

**Solution:**
Corrected foreign key references and ensured parent records existed before inserting related records.

---

## ORA-20001

**Error:**
Changes are not allowed during weekdays.

**Cause:**
A security trigger restricted database changes.

**Solution:**
Reviewed and corrected trigger logic.

---

# Testing

The database system was tested through:

- Table creation verification
- Data insertion testing
- Relationship testing
- Procedure execution
- Package testing
- Trigger testing
- Constraint validation

---

# Project Structure


Students often experience difficulties finding available tutors, organizing tutoring sessions, and receiving academic support in a structured way.

Tutors also require a system to manage their availability, track tutoring sessions, and maintain student records.

The absence of a centralized system creates challenges in managing tutoring activities efficiently.

## Proposed Solution

The Student Tutoring Platform Database System provides a centralized database solution that:

- Stores student and tutor information
- Manages tutoring sessions
- Organizes courses
- Tracks payments
- Collects student feedback
- Maintains data consistency through database rules

---

# Project Objectives

The main objectives of this project are:

- Design a relational database system for a tutoring platform
- Implement database tables and relationships using Oracle SQL
- Apply constraints to maintain data integrity
- Develop PL/SQL programs for database operations
- Automate business rules using triggers
- Test and validate database functionality

---

# Technologies Used

| Technology | Purpose |
|---|---|
| Oracle Database 21c | Database management system |
| SQL Developer / SQL Plus | Database development environment |
| PL/SQL | Database programming language |
| GitHub | Project documentation and version control |

---

# Database Design

The database was designed using an Entity Relationship Diagram (ERD).

The design process included:

1. Identifying system requirements
2. Identifying entities and relationships
3. Creating the ER Diagram
4. Converting entities into relational tables
5. Defining primary and foreign keys
6. Applying database constraints

---

# Database Tables

The system contains the following main tables:

## Students

Stores information about students using the tutoring platform.

Attributes include:

- Student ID
- Full Name
- Email
- Phone Number
- Faculty
- Year of Study

---

## Tutors

Stores information about students who provide tutoring services.

Attributes include:

- Tutor ID
- Student ID
- Specialization
- Availability

---

## Courses

Stores academic courses available for tutoring.

---

## Tutoring Sessions

Stores information about scheduled tutoring sessions.

Includes:

- Session ID
- Student ID
- Tutor ID
- Course ID
- Date
- Duration

---

## Feedback

Stores student feedback after tutoring sessions.

---

## Payments

Tracks payments made for tutoring services.

---

## Additional Tables

Other supporting tables include:

- BookingRequests
- TutorAvailability
- Notifications
- Administrators

---

# Entity Relationships

The main relationships include:

- One student can request multiple tutoring sessions.
- One tutor can provide multiple tutoring sessions.
- Courses are connected to tutoring sessions.
- Students provide feedback after completed sessions.
- Payments are associated with tutoring services.

Primary keys and foreign keys were implemented to maintain database integrity.

---

# SQL Implementation

The SQL implementation includes:

- Creating database tables
- Defining constraints
- Creating primary keys
- Creating foreign keys
- Inserting sample data
- Writing queries for data retrieval and analysis

---

# PL/SQL Implementation

PL/SQL was used to improve database functionality.

Implemented features include:

## Procedures

Used to perform database operations such as managing tutoring activities.

Examples:

- Adding tutoring sessions
- Updating records
- Processing operations

---

## Functions

Used to return calculated or processed values from database operations.

---

## Packages

A PL/SQL package named:

`TUTORPACKAGE`

was created to organize tutoring-related procedures and functions.

Benefits:

- Better code organization
- Easier maintenance
- Improved database management

---

## Triggers

Triggers were implemented to automatically enforce business rules.

Examples:

- Restricting unauthorized changes
- Maintaining consistency
- Applying security rules

---

# Exception Handling

Exception handling was used to manage errors during database execution.

Examples of errors encountered:

## ORA-00955

**Error:**
Object name already exists.

**Solution:**
Reviewed existing objects and corrected naming conflicts.

---

## ORA-02291

**Error:**
Integrity constraint violation.

**Solution:**
Corrected foreign key references and ensured parent records existed before inserting related records.

---

## ORA-20001

**Error:**
Changes are not allowed during weekdays.

**Cause:**
A security trigger restricted database changes.

**Solution:**
Reviewed and corrected trigger logic.

---

# Testing

The database system was tested through:

- Table creation verification
- Data insertion testing
- Relationship testing
- Procedure execution
- Package testing
- Trigger testing
- Constraint validation

# Conclusion

LearnersLink demonstrates how Oracle SQL and PL/SQL can be used to develop a structured database solution for a real-world academic support system.

The project successfully integrates database design, programming logic, automation, and security mechanisms to support efficient tutoring management.

By implementing relational database principles, PL/SQL programming, packages, procedures, functions, and triggers, LearnersLink provides a scalable and reliable platform that improves how students and tutors interact within a university environment.

---

# Project Structure
