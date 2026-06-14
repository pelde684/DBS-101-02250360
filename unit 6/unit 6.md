# Unit VI: Indexing and Query Processing

## 6.1 Basic Concepts of Indexing

Indexing is a technique used in databases to speed up the retrieval of data. It works similarly to the index of a book, where information can be located quickly without reading every page. Without an index, the database has to scan the entire table to find the required data, which can be time-consuming for large datasets.

For example, if a student table contains thousands of records, searching for a particular student using an index on the StudentID column will be much faster than searching through every row.

### Example
![alt text](image.png)

## 6.2 Indexing Structures

Indexing structures are data structures used to organize and store indexes efficiently. They help the database locate records quickly.

The most common indexing structures are:

* B-Tree Index
* B+ Tree Index
* Hash Index

### B-Tree Index

A B-Tree stores keys in a balanced tree structure, allowing efficient searching, insertion, and deletion operations.

### Hash Index

A hash index uses a hash function to determine where data is stored. It is very efficient for exact-match searches.

### Example


StudentID
     |
     v
  B+ Tree
     |
     v
 Data Records




## 6.3 Ordered and Unordered Indices

Indexes can be classified as ordered or unordered depending on how the data is organized.

### Ordered Index

In an ordered index, index entries are sorted according to the search key values.

Example:

| StudentID |
| --------- |
| 101       |
| 102       |
| 103       |
| 104       |

Searching becomes faster because the entries are stored in sorted order.

### Unordered Index

In an unordered index, entries are not arranged in any specific order.

Example:

| StudentID |
| --------- |
| 103       |
| 101       |
| 104       |
| 102       |

Searching may require more time compared to an ordered index.



## 6.4 Indexing of Temporal and Spatial Data

Some databases store special types of data such as temporal data and spatial data.

### Temporal Data

Temporal data includes information related to time, such as employee salary history or transaction records.

Example:

| EmployeeID | Salary | StartDate  | EndDate    |
| ---------- | ------ | ---------- | ---------- |
| 1          | 30000  | 2024-01-01 | 2025-12-31 |

Indexes can be created on date columns to improve query performance.

### Spatial Data

Spatial data represents geographical information such as maps, coordinates, and locations.

Examples include:

* GPS coordinates
* Maps
* Geographic Information Systems (GIS)

Special spatial indexes such as R-Trees are commonly used.



## 6.5 Indexing for Search

Indexes significantly improve search performance by reducing the number of records that must be examined.

For example, consider a student table containing thousands of records. If an index exists on the Name column, searching for a student by name becomes much faster.

### Example

![alt text](image-1.png)
### Benefits of Search Indexing

* Faster searching
* Improved query performance
* Reduced disk access
* Better scalability



## 6.6 Query Processing and Optimization

Query processing refers to the steps taken by a database management system to execute an SQL query. Query optimization is the process of selecting the most efficient method to execute that query.

The main objective is to reduce execution time and resource usage.

### Steps in Query Processing

1. Parsing the query
2. Translating the query into an internal form
3. Optimizing the query
4. Executing the query
5. Returning the result



## 6.6.1 Measures of Query Cost

The efficiency of a query is measured using query cost. A lower query cost generally indicates better performance.

Factors affecting query cost include:

* Disk I/O operations
* CPU processing time
* Memory usage
* Network communication cost

For example, a query that scans an entire table will usually have a higher cost than a query that uses an index.

### Example

![alt text](image-2.png)

Using an index on StudentID reduces the query cost.



## 6.6.2 Evaluation of Expressions

Expression evaluation refers to the process of executing relational algebra operations and SQL statements.

Common operations include:

* Selection
* Projection
* Join
* Aggregation
* Sorting

### Example

![alt text](image-3.png)
The database evaluates the condition and returns only matching records.



## 6.6.3 Choice of Evaluation Plans

A database may have multiple ways to execute the same query. These alternatives are known as evaluation plans.

The query optimizer chooses the plan with the lowest estimated cost.

### Example

Query:

![alt text](image-4.png)





### Advantages

* Faster query execution
* Better resource utilization
* Improved database performance




