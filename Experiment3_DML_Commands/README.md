# Experiment 3: DML Commands

## AIM
To study and implement DML (Data Manipulation Language) commands.

## THEORY

### 1. INSERT INTO
Used to add records into a relation.
These are three type of INSERT INTO queries which are as
A)Inserting a single record
**Syntax (Single Row):**
```sql
INSERT INTO table_name (field_1, field_2, ...) VALUES (value_1, value_2, ...);
```
**Syntax (Multiple Rows):**
```sql
INSERT INTO table_name (field_1, field_2, ...) VALUES
(value_1, value_2, ...),
(value_3, value_4, ...);
```
**Syntax (Insert from another table):**
```sql
INSERT INTO table_name SELECT * FROM other_table WHERE condition;
```
### 2. UPDATE
Used to modify records in a relation.
Syntax:
```sql
UPDATE table_name SET column1 = value1, column2 = value2 WHERE condition;
```
### 3. DELETE
Used to delete records from a relation.
**Syntax (All rows):**
```sql
DELETE FROM table_name;
```
**Syntax (Specific condition):**
```sql
DELETE FROM table_name WHERE condition;
```
### 4. SELECT
Used to retrieve records from a table.
**Syntax:**
```sql
SELECT column1, column2 FROM table_name WHERE condition;
```
**Question 1**

Update the 'Selling_Price' to add 10% extra margin for all products supplied by the supplier with id 6.
```
Update PRODUCTS
set sell_price=cast(sell_price*1.1 as int)
where supplier_id=6;
```

**Output:**

<img width="1310" height="803" alt="image" src="https://github.com/user-attachments/assets/b68caa2b-c517-44f2-a7ad-2039e10d74bb" />


**Question 2**
Write a SQL statement to change the EMAIL and COMMISSION_PCT column of the following EMPLOYEES table with 'not available' and 0.55 for those employees whose DEPARTMENT_ID is 110.

```
update EMPLOYEES
set EMAIL='not available', COMMISSION_PCT = 0.55
where department_id = 110;

```

**Output:**
<img width="1302" height="667" alt="image" src="https://github.com/user-attachments/assets/bfda6015-cf53-4ff0-9d58-65aed7f17d04" />

**Question 3**
Write a SQL query to Delete customers from 'customer' table where 'AGENT_CODE' is either 'A003' or 'A008'.

```
delete from customer where AGENT_CODE IN ('A003', 'A008');

```

**Output:**
<img width="1323" height="793" alt="image" src="https://github.com/user-attachments/assets/14c5da7a-f932-4247-995f-d4aed9e67344" />



**Question 4**
Write a SQL query to Delete customers with following conditions

'CUST_COUNTRY' is not in a list of specified countries ('UK', 'USA', 'Canada') 'GRADE' is greater than or equal to 3

```
Delete from customer where CUST_COUNTRY NOT IN ('UK','USA','CANADA') and Grade>=3;
```

**Output:**
<img width="1311" height="735" alt="image" src="https://github.com/user-attachments/assets/2f0e2fca-fc26-4310-aef8-cc2766f64464" />


**Question 5**
Write a SQL statement to display name and commission of first 5 salesmen.

```
select name, commission
from salesman
limit 5;

```

**Output:**
<img width="1307" height="736" alt="image" src="https://github.com/user-attachments/assets/3bd0d4c9-c9b9-40c9-9a70-30888d31bee2" />


**Question 6**
Write a SQL query to determine the age group of value1 in the Calculations table as 'Child' if it is less than 13, 'Teen' if it is between 13 and 19, and 'Adult' if it is 20 or older.

```
select id,value1,
case when value1<13 then 'Child'
when value1 between 13 and 19 then 'Teen'
when value1>=20 then 'Adult'
end as age_group
from calculations;
```

**Output:**
<img width="1305" height="665" alt="image" src="https://github.com/user-attachments/assets/716c5c2d-6cd8-41f6-b996-4774a874f1aa" />


**Question 7**
Write a SQL query to calculate the discount amount for each product. Return product_id, original_price, discount_percentage, and discount_amount.

```
select product_id, original_price,discount_percentage,(discount_percentage*original_price) as discount_amount
from products;

```

**Output:**

<img width="1307" height="605" alt="image" src="https://github.com/user-attachments/assets/7bb0ea8d-bf2b-4f49-bb22-b21902addb41" />


**Question 8**

Write a SQL query to calculate the discounted price for products where the discount percentage is greater than 0, and order the results by discounted_price in ascending order. Return product_id, original_price, discount_percentage, and discounted_price.
```
select product_id, original_price, discount_percentage,(original_price*(1-discount_percentage)) as discounted_price
from products
where discount_percentage>0
order by discounted_price asc;

```

**Output:**

<img width="1303" height="615" alt="image" src="https://github.com/user-attachments/assets/4589cc0f-88cf-4050-adec-b4b2381ac0c4" />


**Question 9**
Write a SQL query to find all employees who were hired in the year 2022 from emp table.

```
select *
from emp
where hiredate between '2022-01-01' and '2022-12-31';

```

**Output:**

<img width="1305" height="661" alt="image" src="https://github.com/user-attachments/assets/02b2289d-83a2-46d2-a3d5-6aac516abf72" />


**Question 10**

Write a SQL query to Get the employee names where the first letter of each word is the same.
```
select ename
from emp
where substr(ename,1,1)=substr(ename,instr (ename,' ')+1,1);
```

**Output:**
<img width="1308" height="698" alt="image" src="https://github.com/user-attachments/assets/55c3ce53-95d3-4a7a-979d-8dd6260924fb" />


## RESULT
Thus, the SQL queries to implement DML commands have been executed successfully.
