# Experiment 6: Joins

## AIM
To study and implement different types of joins.

## THEORY

SQL Joins are used to combine records from two or more tables based on a related column.

### 1. INNER JOIN
Returns records with matching values in both tables.

**Syntax:**
```sql
SELECT columns
FROM table1
INNER JOIN table2
ON table1.column = table2.column;
```

### 2. LEFT JOIN
Returns all records from the left table, and matched records from the right.

**Syntax:**

```sql
SELECT columns
FROM table1
LEFT JOIN table2
ON table1.column = table2.column;
```
### 3. RIGHT JOIN
Returns all records from the right table, and matched records from the left.

**Syntax:**

```sql
SELECT columns
FROM table1
RIGHT JOIN table2
ON table1.column = table2.column;
```
### 4. FULL OUTER JOIN
Returns all records when there is a match in either left or right table.

**Syntax:**

```sql
SELECT columns
FROM table1
FULL OUTER JOIN table2
ON table1.column = table2.column;
```

**Question 1**

<img width="922" height="532" alt="image" src="https://github.com/user-attachments/assets/445185c5-5562-451d-93b1-2e577605f087" />


```
SELECT 
    s.name AS "Salesman",
    c.cust_name,
    c.city
FROM salesman s
JOIN customer c
    ON s.city = c.city;

```

**Output:**

<img width="1288" height="690" alt="image" src="https://github.com/user-attachments/assets/1f2a60ca-3de8-4fc3-b302-4dcd08918d28" />




**Question 2**


<img width="1258" height="142" alt="image" src="https://github.com/user-attachments/assets/106361d4-9dda-4cf1-aff9-dc859b3edd85" />

```
SELECT 
    c.cust_name,
    o.ord_no,
    o.ord_date,
    o.purch_amt
FROM customer c
LEFT JOIN orders o
    ON c.customer_id = o.customer_id;


```

**Output:**


<img width="1285" height="777" alt="image" src="https://github.com/user-attachments/assets/e9881b4a-9ed5-42da-8b6f-2106f5d0054a" />

**Question 3**


<img width="1252" height="513" alt="image" src="https://github.com/user-attachments/assets/8d9b5b0c-be65-458c-8b11-afafa829dad2" />

```
SELECT patients.*
FROM patients
INNER JOIN doctors
ON patients.doctor_id = doctors.doctor_id
WHERE doctors.first_name = 'John'
AND doctors.last_name = 'Smith';
```

**Output:**


<img width="1286" height="441" alt="image" src="https://github.com/user-attachments/assets/0f0b1e39-619c-4fb0-ac36-556dd315ac43" />


**Question 4**


<img width="1277" height="666" alt="image" src="https://github.com/user-attachments/assets/9afa735d-9f50-46b4-baa5-16c5517a6e22" />


```
SELECT orders.ord_no,
       orders.purch_amt,
       customer.cust_name,
       customer.city
FROM orders
INNER JOIN customer
ON orders.customer_id = customer.customer_id
WHERE orders.purch_amt BETWEEN 500 AND 2000;
```

**Output:**

<img width="1285" height="487" alt="image" src="https://github.com/user-attachments/assets/eda628b7-ced2-4e20-b05a-2c7d1818ebcd" />



**Question 5**


<img width="1248" height="442" alt="image" src="https://github.com/user-attachments/assets/4ff666cb-29b5-4a2f-9df1-59d165d1dd1e" />

```
SELECT p.*
FROM patients p
INNER JOIN appointments a
ON p.patient_id = a.patient_id
WHERE a.appointment_date BETWEEN '2024-02-01' AND '2024-02-28';
```

**Output:**


<img width="1288" height="435" alt="image" src="https://github.com/user-attachments/assets/3731904b-616c-4469-9a44-797c83743fe8" />


**Question 6**


<img width="1276" height="517" alt="image" src="https://github.com/user-attachments/assets/c9d50d94-b7f9-45d9-aee0-ec4ba890c02a" />

```
SELECT patients.*,
       doctors.specialization AS doctor_specialization
FROM patients
INNER JOIN doctors
ON patients.doctor_id = doctors.doctor_id;
```

**Output:**


<img width="1287" height="568" alt="image" src="https://github.com/user-attachments/assets/91d4281f-f034-4ab3-811b-47967ec2acbe" />

**Question 7**


<img width="1278" height="127" alt="image" src="https://github.com/user-attachments/assets/164699c7-25bb-49bb-b2e8-fd216fed6c53" />

```
SELECT c.cust_name,
       s.commission
FROM customer c
LEFT JOIN salesman s
ON c.salesman_id = s.salesman_id;
```

**Output:**

<img width="757" height="855" alt="image" src="https://github.com/user-attachments/assets/3b9836b3-a0de-4240-a2f2-9336f942497f" />



**Question 8**

<img width="1186" height="523" alt="image" src="https://github.com/user-attachments/assets/a3b60848-5f34-472a-a5ba-48b0bf3cc993" />


```
SELECT c.cust_name AS "Customer Name",
       c.city,
       s.name AS Salesman,
       s.commission
FROM customer c
INNER JOIN salesman s
ON c.salesman_id = s.salesman_id;

```

**Output:**


<img width="1123" height="782" alt="image" src="https://github.com/user-attachments/assets/30bb7df1-fa37-453d-b26e-ea16ec5ccfc6" />


**Question 9**

<img width="1277" height="593" alt="image" src="https://github.com/user-attachments/assets/cde55c3c-f67b-4272-b42c-2e2e0d4254c4" />


```
SELECT c.cust_name,
       c.city,
       o.ord_no,
       o.ord_date,
       o.purch_amt AS "Order Amount"
FROM customer c
LEFT JOIN orders o
ON c.customer_id = o.customer_id
ORDER BY o.ord_date ASC;

```

**Output:**



<img width="1312" height="696" alt="image" src="https://github.com/user-attachments/assets/f57fc97a-34e4-4cb9-bf4a-0efdffe847d3" />

**Question 10**

<img width="1067" height="780" alt="image" src="https://github.com/user-attachments/assets/8c3f1da2-4395-4116-91eb-aafa8d6214ff" />


```
SELECT o.ord_no,
       o.ord_date,
       o.purch_amt,
       c.cust_name AS "Customer Name",
       c.grade,
       s.name AS Salesman,
       s.commission
FROM orders o
INNER JOIN customer c
ON o.customer_id = c.customer_id
INNER JOIN salesman s
ON o.salesman_id = s.salesman_id;
```

**Output:**

<img width="1307" height="707" alt="image" src="https://github.com/user-attachments/assets/9dcbcd3e-9bdc-4cfe-b888-38152df9dda5" />



## RESULT
Thus, the SQL queries to implement different types of joins have been executed successfully.
