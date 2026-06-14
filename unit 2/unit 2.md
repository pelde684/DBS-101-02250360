# Unit II: Database Design

## 2.1 Overview of the Design Process

Database design is the process of creating a database structure based on user requirements.

### Steps

* Requirement Analysis
* Conceptual Design
* Logical Design
* Physical Design

### Goal

* Organize data efficiently.
* Reduce redundancy.
* Improve data integrity.



## 2.2 Relational Modeling

Relational modeling represents data using tables called relations.

### Components

* Rows (Tuples)
* Columns (Attributes)
* Tables (Relations)

### Advantages

* Easy to understand.
* Reduces data duplication.
* Supports data integrity.



## 2.3 The Entity-Relationship Model

The ER Model is used to represent data and relationships visually.

### Main Components

#### Entity

An object or thing in the real world.

Example:

* Student
* Teacher

#### Attribute

A property of an entity.

Example:

* Student_ID
* Name

#### Relationship

Association between entities.

Example:

* Student enrolls in Course.


## 2.4 Complex Attributes

Complex attributes are attributes that can be divided into smaller parts.

### Example

Name:

* First Name
* Middle Name
* Last Name

Address:

* Street
* City
* Country

### Types

* Composite Attribute
* Multivalued Attribute



## 2.5 Mapping Cardinalities

Cardinality defines the number of entities related to another entity.

### Types

#### One-to-One (1:1)

One entity is related to only one entity.

Example:

* Person and Passport

#### One-to-Many (1:N)

One entity is related to many entities.

Example:

* Teacher and Students

#### Many-to-One (N:1)

Many entities are related to one entity.

Example:

* Students and Department

#### Many-to-Many (M:N)

Many entities are related to many entities.

Example:

* Students and Courses



## 2.6 Primary Key

A primary key uniquely identifies each record in a table.

### Characteristics

* Unique
* Cannot be NULL
* Identifies each row

### Example

Student Table

 Student_ID           Name  

101                  Sonam 
102                  Pema  

Student_ID is the primary key.



## 2.7 Removing Redundant Attributes in Entity Sets

Redundant attributes store unnecessary duplicate information.

### Problems

* Wastes storage space.
* Causes inconsistency.
* Increases maintenance effort.

### Solution

Store only essential attributes and avoid duplication.


## 2.8 Reducing E-R Diagrams to Relational Schemas

ER diagrams are converted into relational tables.

### Rules

#### Strong Entity

Create a table with its attributes.

#### Weak Entity

Create a separate table including the primary key of the owner entity.

#### Relationship

Represent relationships using foreign keys.

### Purpose

To implement the ER design in a relational database.



## 2.9 Extended E-R Features

Extended ER (EER) model adds more advanced concepts.

### Specialization

Divides an entity into subclasses.

Example:

* Employee

  * Manager
  * Engineer

### Generalization

Combines similar entities into a higher-level entity.

### Inheritance

Subclasses inherit attributes from the parent entity.



## 2.10 Entity-Relationship Design Issues

### Common Issues

#### Choosing Entity Sets

Determine which objects should be entities.

#### Choosing Attributes

Select meaningful attributes only.

#### Choosing Relationships

Identify correct relationships among entities.

#### Redundancy

Avoid storing duplicate information.



## 2.11 Alternative Notations for Modeling Data

Different notations can represent database designs.

### Examples

* ER Diagrams
![alt text](image-1.png)
### Purpose

To visually represent data structures and relationships.



## 2.12 Other Aspects of Database Design

### Data Integrity

Ensures accuracy and consistency of data.

### Security

Protects data from unauthorized access.

### Performance

Improves efficiency of database operations.

### Scalability

Allows database growth without major redesign.



## 2.13 Atomicity, Consistency, Isolation and Durability (ACID)

ACID properties ensure reliable database transactions.

### Atomicity

A transaction is completed fully or not at all.

### Consistency

A transaction keeps the database in a valid state.

### Isolation

Transactions do not interfere with each other.

### Durability

Committed changes remain permanently stored.

### Example

When money is transferred from one account to another:

* The amount is deducted and added successfully (Atomicity).
* Account balances remain correct (Consistency).
* Other transactions cannot interfere (Isolation).
* Changes remain saved even after a system failure (Durability).


### Symbols and its meaning
![alt text](image-2.png)