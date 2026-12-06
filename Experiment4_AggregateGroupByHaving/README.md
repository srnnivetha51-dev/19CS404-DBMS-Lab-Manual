# Experiment 4: Aggregate Functions, Group By and Having Clause

## AIM
To study and implement aggregate functions, GROUP BY, and HAVING clause with suitable examples.

## THEORY

### Aggregate Functions
These perform calculations on a set of values and return a single value.

- **MIN()** – Smallest value  
- **MAX()** – Largest value  
- **COUNT()** – Number of rows  
- **SUM()** – Total of values  
- **AVG()** – Average of values

**Syntax:**
```sql
SELECT AGG_FUNC(column_name) FROM table_name WHERE condition;
```
### GROUP BY
Groups records with the same values in specified columns.
**Syntax:**
```sql
SELECT column_name, AGG_FUNC(column_name)
FROM table_name
GROUP BY column_name;
```
### HAVING
Filters the grouped records based on aggregate conditions.
**Syntax:**
```sql
SELECT column_name, AGG_FUNC(column_name)
FROM table_name
GROUP BY column_name
HAVING condition;
```

**Question 1**
What is the average dosage prescribed for each medication?

```
select medication, avg(cast(Dosage as float)) as AvgDosage
FROM Prescriptions
group by Medication;

```

**Output:**
<img width="1325" height="551" alt="image" src="https://github.com/user-attachments/assets/7b5986c5-6daa-4bb7-9977-f0f291edf91d" />



**Question 2**
What is the total number of medications prescribed for each patient?

```
Select PatientID, Count(Medication) as TotalMedications
From Prescriptions
group by PatientID;
```

**Output:**
<img width="1317" height="548" alt="image" src="https://github.com/user-attachments/assets/0eb1555c-6a8e-4070-a6bd-b589bec4232a" />





**Question 3**
What is the most common diagnosis among patients?

```
select Diagnosis, Count(*) as DiagnosisCount
From MedicalRecords
group by Diagnosis
order by DiagnosisCount Desc
Limit 1;
```

**Output:**
<img width="1317" height="256" alt="image" src="https://github.com/user-attachments/assets/5de353a1-ae72-4adc-b2f1-68f739ba898b" />



**Question 4**
Write a SQL query to find the maximum purchase amount.

```
select Max(purch_amt) as MAXIMUM
From orders;
```

**Output:**

<img width="1317" height="257" alt="image" src="https://github.com/user-attachments/assets/c6de6bda-7583-45a1-b746-d95f960b0ad5" />


**Question 5**

Write a SQL query to find the shortest email address in the customer table?
```
select name, email, length(email) as min_email_length
from customer
order by length(email) asc
limit 1;
```

**Output:**
<img width="1322" height="265" alt="image" src="https://github.com/user-attachments/assets/ceebb142-4667-423b-af63-94eba6ca3bff" />



**Question 6**

Write a SQL query to find Who has the highest income among employee living in California?
```
select name, max(income)
from employee
where city = 'California';
```

**Output:**
<img width="1317" height="251" alt="image" src="https://github.com/user-attachments/assets/0a075ed2-676f-4a74-b207-d1b967b71ee7" />



**Question 7**
Write a SQL query to find the average length of names for people living in Chennai?

```
select avg(Length(name)) as avg_name_length
from customer
where city='Chennai';
```

**Output:**
<img width="1307" height="257" alt="image" src="https://github.com/user-attachments/assets/6a03715b-7b77-4b37-af51-e222467d567d" />



**Question 8**
Write the SQL query that accomplishes the grouping of data by joining date (jdate), calculates the average work hours for each date, and excludes dates where the average work hour is not less than 10.

```
select jdate, AVG(workhour)
from employee1
group by jdate
Having Avg(workhour)<10;
```

**Output:**

<img width="1321" height="267" alt="image" src="https://github.com/user-attachments/assets/b1d05d0d-3691-4a1b-b0a7-5881c349ce13" />

**Question 9**

Write the SQL query that achieves the grouping of data by age intervals using the expression (age/5)5, calculates the total salary sum for each group, and excludes groups where the total salary sum is not greater than 5000.
```
select (age/5)*5 as age_group, SUM(salary)
from customer1
group by (age/5)
having sum(salary)>5000;
```

**Output:**


<img width="1317" height="285" alt="image" src="https://github.com/user-attachments/assets/5f2d9857-99ff-4680-b5f7-edf01e24c3e2" />

**Question 10**

Write the SQL query to find how many patients have more than 3 medical records?.
```
select PatientID, Count(*) as TotalRecords
From MedicalRecords
Group by PatientID
having count(*)>3;
```

**Output:**

<img width="1315" height="271" alt="image" src="https://github.com/user-attachments/assets/7c952042-aafa-47ce-973e-e4dde2cc6828" />



## RESULT
Thus, the SQL queries to implement aggregate functions, GROUP BY, and HAVING clause have been executed successfully.
