# Unit I: Introduction to Database Systems

## 1.1 View of Data

Data refers to raw facts and figures that can be processed to produce meaningful information.

### Levels of Data Abstraction

#### 1. Physical Level

* Describes how data is stored in storage devices.
* Concerned with file structures and storage methods.

#### 2. Logical Level

* Describes what data is stored and the relationships among data.
* Used by database administrators and developers.

#### 3. View Level

* Highest level of abstraction.
* Shows only relevant data to specific users.
* Hides unnecessary details for security and simplicity.

### Data Models

A data model is a collection of concepts used to describe the structure of a database.

Examples:

* Relational Model
* Entity-Relationship (ER) Model
* Object-Oriented Model



## 1.2 Purpose of Database Systems

Database systems are designed to manage large amounts of information efficiently.

### Objectives

* Store data systematically.
* Reduce data redundancy.
* Ensure data consistency.
* Provide data security.
* Enable data sharing among multiple users.
* Support data backup and recovery.

### Problems with File-Based Systems

* Data duplication
* Data inconsistency
* Difficulty in accessing data
* Lack of security
* Data isolation



## 1.3 History of Database Systems

### 1960s – File Processing Systems

* Data stored in separate files.
* Difficult to manage and maintain.

### 1970s – Hierarchical and Network Models

* Organized data using tree and network structures.

### 1970s–1980s – Relational Databases

* Introduced by **Edgar F. Codd**.
* Data stored in tables (relations).
* Became the most widely used database model.

### 1990s – Object-Oriented Databases

* Combined database capabilities with object-oriented programming concepts.

### 2000s – Distributed and Web Databases

* Supported internet-based applications.

### Present Day

* Cloud databases
* Big Data technologies
* NoSQL databases
* Artificial Intelligence integration

---

## 1.4 Database-System Applications

Database systems are used in many real-world applications.

### Banking

* Customer accounts
* Transactions
* Loan management

### Education

* Student records
* Examination systems
* Course registration

### Healthcare

* Patient information
* Medical records
* Appointment scheduling

### E-Commerce

* Product catalogs
* Orders and payments
* Customer management

### Telecommunications

* Call records
* Billing systems

### Government

* Census data
* Tax records
* National identity systems



## 1.5 Database Languages

Database languages are used to create, manage, and manipulate databases.

### 1. Data Definition Language (DDL)

Used to define database structures.

Commands:

* CREATE
* ALTER
* DROP
* TRUNCATE

Example:

sql
CREATE TABLE Student (
    ID INT,
    Name VARCHAR(50)
);


### 2. Data Manipulation Language (DML)

Used to modify data.

Commands:

* INSERT
* UPDATE
* DELETE

Example:

sql
INSERT INTO Student VALUES (1, 'Pelden');


### 3. Data Query Language (DQL)

Used to retrieve data.

Command:

* SELECT

Example:

sql
SELECT * FROM Student;


### 4. Data Control Language (DCL)

Used for access control.

Commands:

* GRANT
* REVOKE

### 5. Transaction Control Language (TCL)

Used to manage transactions.

Commands:

* COMMIT
* ROLLBACK
* SAVEPOINT


## 1.6 Database Design

Database design is the process of creating a database structure that meets user requirements.

### Steps in Database Design

#### 1. Requirement Analysis

* Gather user needs and requirements.

#### 2. Conceptual Design

* Create an ER Diagram.
* Identify entities, attributes, and relationships.

#### 3. Logical Design

* Convert ER model into relational tables.

#### 4. Physical Design

* Decide storage structures and indexing methods.

### Goals of Good Database Design

* Minimize redundancy.
* Improve data integrity.
* Enhance performance.
* Simplify maintenance.



## 1.7 Database Engine

A database engine is the core software component responsible for storing, retrieving, and managing data.

### Functions

* Data storage
* Query processing
* Transaction management
* Concurrency control
* Recovery management

### Components

#### Storage Manager

* Manages physical storage of data.

#### Query Processor

* Interprets and executes SQL queries.

#### Transaction Manager

* Maintains database consistency during transactions.

## Examples

* MySQL InnoDB Engine
* PostgreSQL Engine
* Oracle Database Engine



## 1.8 Database and Application Architecture

Database architecture defines how applications interact with databases.

## 1-Tier Architecture

* User directly accesses the database.
* Suitable for local applications.

## 2-Tier Architecture

* Client communicates directly with the database server.
* Common in desktop applications.

**Structure:**


Client → Database Server


### 3-Tier Architecture

Includes a middle application server.

#Structure:


Client → Application Server → Database Server


### Advantages of 3-Tier Architecture

 Better security
 Improved scalability
 Easier maintenance

## 1.9 Database Users and Administrators

### Database Users

#### 1. Naive Users

* Use predefined applications.
* Example: ATM users.

#### 2. Application Programmers

* Develop database applications.

#### 3. Sophisticated Users

* Write complex queries directly.

#### 4. Specialized Users

* Develop special-purpose database applications.

### Database Administrator (DBA)

A DBA is responsible for managing and maintaining the database system.

### Responsibilities of DBA

* Database design
* Security management
* Backup and recovery
* Performance tuning
* User authorization
* Monitoring database operations

### Importance of DBA

* Ensures data availability.
* Maintains security and integrity.
* Improves database performance.



