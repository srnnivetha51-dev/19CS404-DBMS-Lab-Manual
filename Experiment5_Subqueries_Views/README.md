# Experiment 5: Subqueries and Views

## AIM
To study and implement subqueries and views.

## THEORY

### Subqueries
A subquery is a query inside another SQL query and is embedded in:
- WHERE clause
- HAVING clause
- FROM clause

**Types:**
- **Single-row subquery**:
  Sub queries can also return more than one value. Such results should be made use along with the operators in and any.
- **Multiple-row subquery**:
  Here more than one subquery is used. These multiple sub queries are combined by means of ‘and’ & ‘or’ keywords.
- **Correlated subquery**:
  A subquery is evaluated once for the entire parent statement whereas a correlated Sub query is evaluated once per row processed by the parent statement.

**Example:**
```sql
SELECT * FROM employees
WHERE salary > (SELECT AVG(salary) FROM employees);
```
### Views
A view is a virtual table based on the result of an SQL SELECT query.
**Create View:**
```sql
CREATE VIEW view_name AS
SELECT column1, column2 FROM table_name WHERE condition;
```
**Drop View:**
```sql
DROP VIEW view_name;
```

**Question 1**

Write a SQL query to retrieve all columns from the CUSTOMERS table for customers whose salary is LESS than $2500.

```
select ID, Name, AGE, ADDRESS, SALARY
from customers
where salary < 2500;
```

**Output:**

<img width="1352" height="736" alt="image" src="https://github.com/user-attachments/assets/880af65e-d5dc-49a1-9018-739ce2bc1094" />


**Question 2**

From the following tables write a SQL query to count the number of customers with grades above the average in New York City. Return grade and count.

```
SELECT grade, COUNT(*)
FROM customer
GROUP BY grade
HAVING grade > (
    SELECT AVG(grade)
    FROM customer
    WHERE city = 'New York'
);

```

**Output:**
<img width="1333" height="656" alt="image" src="https://github.com/user-attachments/assets/e90434ec-bd7c-4839-8763-a395db46d994" />


**Question 3**

From the following tables write a SQL query to find the order values greater than the average order value of 10th October 2012. Return ord_no, purch_amt, ord_date, customer_id, salesman_id.

```
SELECT 
    ord_no, 
    purch_amt, 
    ord_date, 
    customer_id, 
    salesman_id
FROM 
    ORDERS
WHERE 
    purch_amt > (
        SELECT AVG(purch_amt) 
        FROM ORDERS 
        WHERE ord_date = '2012-10-10'
    );


```

**Output:**
<img width="1346" height="736" alt="image" src="https://github.com/user-attachments/assets/790eb781-f25d-4dd9-b5db-8e3516965d6e" />


**Question 4**

From the following tables write a SQL query to find salespeople who had more than one customer. Return salesman_id and name.

```
SELECT 
    s.salesman_id, 
    s.name
FROM 
    salesman s
JOIN 
    customer c ON s.salesman_id = c.salesman_id
GROUP BY 
    s.salesman_id, 
    s.name
HAVING 
    COUNT(c.customer_id) > 1;
```

**Output:**

<img width="1350" height="747" alt="image" src="https://github.com/user-attachments/assets/6ba13b78-341b-429d-9364-32fa21a00018" />


**Question 5**

Write a SQL query to Retrieve the medications with dosages equal to the lowest dosage
```
SELECT medication_id, medication_name, dosage
FROM Medications
WHERE dosage = (SELECT MIN(dosage) FROM Medications);
```

**Output:**

<img width="1346" height="691" alt="image" src="https://github.com/user-attachments/assets/39ccc418-c857-4f5d-a6b0-64618f4c023f" />


**Question 6**

Write a SQL query to Retrieve the names and cities of customers who have the same city as customers with IDs 3 and 7

```
SELECT name, city
FROM customer
WHERE city IN (
    SELECT city
    FROM customer
    WHERE id IN (3, 7)
);
```

**Output:**

<img width="1345" height="733" alt="image" src="https://github.com/user-attachments/assets/4b34c831-75ac-49ab-a6a6-9b4f8720b0b7" />


**Question 7**

Write a SQL query to List departments with names longer than the average length

```
SELECT 
    department_id, 
    department_name
FROM 
    Departments
WHERE 
    LENGTH(department_name) > (
        SELECT AVG(LENGTH(department_name)) 
        FROM Departments
    );
```

**Output:**

<img width="1343" height="692" alt="image" src="https://github.com/user-attachments/assets/c35d1767-5f91-4d93-88a0-b30403a95c75" />


**Question 8**

Write a SQL query to retrieve all columns from the CUSTOMERS table for customers whose AGE is LESS than $30
```
SELECT * 
FROM CUSTOMERS 
WHERE AGE < 30;

```

**Output:**
<img width="1346" height="822" alt="image" src="https://github.com/user-attachments/assets/8a4cf17c-4074-4711-8e21-37ebde73b037" />



**Question 9**

Write a SQL query to Retrieve the names of customers who have a phone number that is not shared with any other customer.

```
SELECT name
FROM customer
WHERE phone IN (
    SELECT phone
    FROM customer
    WHERE phone IS NOT NULL
    GROUP BY phone
    HAVING COUNT(*) = 1
);


```

**Output:**
<img width="1343" height="732" alt="image" src="https://github.com/user-attachments/assets/97da6661-32de-434e-83ee-958096de72cf" />



**Question 10**

Write a SQL query to retrieve all columns from the CUSTOMERS table for customers whose Address as Delhi
```
SELECT *
FROM CUSTOMERS
WHERE ADDRESS = 'Delhi';


```

**Output:**

<img width="1338" height="652" alt="image" src="https://github.com/user-attachments/assets/74f0e07a-41d9-4b86-9667-3c8ac9a1c5bc" />



## RESULT
Thus, the SQL queries to implement subqueries and views have been executed successfully.
