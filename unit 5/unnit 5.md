# Unit V: Relational Database Design

## 5.1 Features of Good Relational Designs

A good relational database design helps store data efficiently and accurately. It reduces unnecessary duplication of data and makes the database easier to maintain. A well-designed database also prevents common problems such as update anomalies, insertion anomalies, and deletion anomalies.

For example, if student information is repeated in multiple rows, updating a student's name would require changes in many places. By separating data into related tables, redundancy can be minimized and consistency can be maintained.



## 5.2 Decomposition Using Functional Dependencies

Decomposition is the process of breaking a large table into smaller tables without losing important information. Functional dependencies help determine how this decomposition should be performed.

For instance, if a Student ID uniquely determines a student's name and department, the table can be split into separate relations while preserving the relationship between the data.

### Example


SID → Name, Department


This indicates that the Student ID determines the student's name and department.


## 5.3 Normal Forms

Normalization is a technique used to organize data in a database and reduce redundancy. It helps improve data consistency and database performance.

The most commonly used normal forms are:

* First Normal Form (1NF)
* Second Normal Form (2NF)
* Third Normal Form (3NF)
* Boyce-Codd Normal Form (BCNF)

For example, a table containing multiple subjects in one field violates 1NF because the values are not atomic.

### Before Normalization

| SID | Name  | Subjects |
| --- | ----- | -------- |
| 1   | Sonam | DBMS, AI |

### After 1NF

| SID | Name  | Subject |
| --- | ----- | ------- |
| 1   | Sonam | DBMS    |
| 1   | Sonam | AI      |



## 5.4 Functional Dependency Theory

Functional dependency is a relationship between attributes in a database. It describes how one attribute determines another.

For example:


StudentID → StudentName


This means that each Student ID is associated with only one student name.

Functional dependencies are important because they form the basis for normalization and database design.



## 5.5 Algorithms for Decomposition Using Functional Dependencies

Several algorithms are used to decompose relations based on functional dependencies. The main goals are to ensure that:

* No information is lost during decomposition.
* Functional dependencies are preserved.

Consider the relation:


R(A, B, C)

A → B
B → C


This relation can be decomposed into:


R1(A, B)

R2(B, C)


This decomposition helps eliminate redundancy while maintaining relationships among attributes.



## 5.6 Decomposition Using Multivalued Dependencies

A multivalued dependency occurs when one attribute determines multiple independent values.

For example, a student may have multiple hobbies and multiple skills.


Student →→ Hobby

Student →→ Skill


Instead of storing all information in a single table, separate tables can be created for hobbies and skills. This reduces redundancy and improves data organization.



## 5.7 More Normal Forms

After BCNF, additional normal forms such as Fourth Normal Form (4NF) and Fifth Normal Form (5NF) can be applied.

### Fourth Normal Form (4NF)

4NF removes multivalued dependencies from a relation.

### Fifth Normal Form (5NF)

5NF deals with join dependencies and ensures that information can be reconstructed without redundancy.

Although these normal forms are less commonly used in small databases, they are important in complex database systems.



## 5.8 Atomic Domains and First Normal Form

An atomic domain means that every attribute contains only a single value. Attributes should not contain multiple values in a single field.

### Non-Atomic Example

| SID | Phone Numbers      |
| --- | ------------------ |
| 1   | 17111111, 17222222 |

### Atomic Example

| SID | Phone Number |
| --- | ------------ |
| 1   | 17111111     |
| 1   | 17222222     |

First Normal Form (1NF) requires all attribute values to be atomic and eliminates repeating groups.



## 5.9 Database-Design Process

Database design is a systematic process used to create an effective database structure.

The main steps include:

1. Collecting requirements from users.
2. Creating an Entity-Relationship (ER) diagram.
3. Converting the ER diagram into relational tables.
4. Applying normalization techniques.
5. Implementing the database.

A well-planned design ensures efficiency, accuracy, and scalability.



## 5.10 Modelling Temporal Data

Temporal data refers to information that changes over time. Temporal databases keep track of historical and current data.

For example, an employee's salary may change over the years. Instead of replacing old values, the database stores the salary along with the period during which it was valid.

| EmpID | Salary | Start Date | End Date   |
| ----- | ------ | ---------- | ---------- |
| 1     | 30000  | 2024-01-01 | 2025-12-31 |
| 1     | 35000  | 2026-01-01 | NULL       |

Temporal data is widely used in payroll systems, banking applications, healthcare systems, and auditing processes.



