# Experiment 10: PL/SQL – Triggers

## AIM
To write and execute PL/SQL trigger programs for automating actions in response to specific table events like INSERT, UPDATE, or DELETE.

---

## THEORY

A **trigger** is a stored PL/SQL block that is automatically executed or fired when a specified event occurs on a table or view. Triggers can be used for enforcing business rules, auditing changes, or automatic updates.

### Types of Triggers:
- **Before Trigger**: Executes before the operation (INSERT, UPDATE, DELETE).
- **After Trigger**: Executes after the operation.
- **Row-level Trigger**: Executes for each affected row.
- **Statement-level Trigger**: Executes once for the triggering statement.

**Basic Syntax:**
```sql
CREATE OR REPLACE TRIGGER trigger_name
BEFORE|AFTER INSERT|UPDATE|DELETE ON table_name
[FOR EACH ROW]
BEGIN
   -- trigger logic
END;
```

## 1. Write a trigger to log every insertion into a table.
**Steps:**
- Create two tables: `employees` (for storing data) and `employee_log` (for logging the inserts).
- Write an **AFTER INSERT** trigger on the `employees` table to log the new data into the `employee_log` table.
### Code:
```
-- TABLE SETUP
CREATE TABLE employees10 (
    emp_id NUMBER(5) PRIMARY KEY,
    emp_name VARCHAR2(50),
    designation VARCHAR2(50),
    salary NUMBER(10,2)
);

CREATE TABLE employee_log10 (
    emp_id NUMBER(5),
    emp_name VARCHAR2(50),
    action VARCHAR2(20),
    log_time TIMESTAMP DEFAULT SYSTIMESTAMP
);

-- INSERT TABLE VALUES
INSERT INTO employees10 VALUES (101, 'Arun Kumar', 'Manager', 65000);
INSERT INTO employees10 VALUES (102, 'Priya Sharma', 'Developer', 48000);
INSERT INTO employees10 VALUES (103, 'Rahul Verma', 'Analyst', 40000);

COMMIT;

-- CREATE TRIGGER
CREATE OR REPLACE TRIGGER trg_employee_insert_log
AFTER INSERT ON employees10
FOR EACH ROW
BEGIN
    INSERT INTO employee_log10
    (emp_id, emp_name, action)
    VALUES
    (:NEW.emp_id, :NEW.emp_name, 'INSERTED');
END;
/

-- TEST THE TRIGGER
INSERT INTO employees10
VALUES (104, 'Sneha Reddy', 'Tester', 35000);

COMMIT;

-- DISPLAY OUTPUT
SELECT * FROM employees10;
SELECT * FROM employee_log10;
```

**Expected Output:**
- A new entry is added to the `employee_log` table each time a new record is inserted into the `employees` table.
<img width="470" height="165" alt="image" src="https://github.com/user-attachments/assets/41cc2149-a830-4ace-b896-b7b66cb13893" />


---

## 2. Write a trigger to prevent deletion of records from a sensitive table.
**Steps:**
- Write a **BEFORE DELETE** trigger on the `sensitive_data` table.
- Use `RAISE_APPLICATION_ERROR` to prevent deletion and issue a custom error message.
### Code:
```
-- CREATE TABLE
CREATE TABLE sensitive_data10 (
    data_id NUMBER(5) PRIMARY KEY,
    data_value VARCHAR2(50)
);

-- INSERT VALUES
INSERT INTO sensitive_data10 VALUES (1, 'Account Number 1001');
INSERT INTO sensitive_data10 VALUES (2, 'Account Number 1002');
INSERT INTO sensitive_data10 VALUES (3, 'Account Number 1003');

COMMIT;

-- DISPLAY TABLE
SELECT * FROM sensitive_data10;

-- CREATE TRIGGER
CREATE OR REPLACE TRIGGER trg_prevent_delete
BEFORE DELETE ON sensitive_data10
FOR EACH ROW
BEGIN
    RAISE_APPLICATION_ERROR(
        -20001,
        'ERROR: Deletion not allowed on this table.'
    );
END;
/

-- TEST TRIGGER
DELETE FROM sensitive_data10
WHERE data_id = 1;

-- DISPLAY TABLE AFTER DELETE ATTEMPT
SELECT * FROM sensitive_data10;
```
**Expected Output:**
- If an attempt is made to delete a record from `sensitive_data`, an error message is raised, e.g., `ERROR: Deletion not allowed on this table.`
<img width="230" height="136" alt="image" src="https://github.com/user-attachments/assets/66e62cb8-4b31-43fa-9bf6-de8ae43a99c1" />

---

## 3. Write a trigger to automatically update a `last_modified` timestamp.
**Steps:**
- Add a `last_modified` column to the `products` table.
- Write a **BEFORE UPDATE** trigger on the `products` table to set the `last_modified` column to the current timestamp whenever an update occurs.
### Code:
```
-- 1. CREATE PRODUCTS TABLE
CREATE TABLE products10 (
    product_id NUMBER(5) PRIMARY KEY,
    product_name VARCHAR2(50),
    price NUMBER(10,2),
    last_modified TIMESTAMP
);

-- 2. INSERT TABLE VALUES
INSERT INTO products10 VALUES (1, 'Laptop', 50000, NULL);
INSERT INTO products10 VALUES (2, 'Mobile', 20000, NULL);
INSERT INTO products10 VALUES (3, 'Tablet', 15000, NULL);

COMMIT;

-- 3. DISPLAY TABLE BEFORE UPDATE
SELECT * FROM products10;

-- 4. CREATE BEFORE UPDATE TRIGGER
CREATE OR REPLACE TRIGGER trg_update_last_modified
BEFORE UPDATE ON products10
FOR EACH ROW
BEGIN
    :NEW.last_modified := SYSTIMESTAMP;
END;
/

-- 5. UPDATE PRODUCT DETAILS
UPDATE products10
SET price = 55000
WHERE product_id = 1;

COMMIT;

-- 6. DISPLAY TABLE AFTER UPDATE
SELECT * FROM products10;
```
**Expected Output:**
- The `last_modified` column in the `products` table is updated automatically to the current date and time when any record is updated.
<img width="467" height="157" alt="image" src="https://github.com/user-attachments/assets/b44146bd-5d01-487a-b0bd-f20e2b0ad74c" />

---

## 4. Write a trigger to keep track of the number of updates made to a table.
**Steps:**
- Create an `audit_log` table with a counter column.
- Write an **AFTER UPDATE** trigger on the `customer_orders` table to increment the counter in the `audit_log` table every time a record is updated.
### Code:
```
-- 1. CREATE CUSTOMER_ORDERS TABLE
CREATE TABLE customer_orders10 (
    order_id NUMBER(5) PRIMARY KEY,
    customer_name VARCHAR2(50),
    order_amount NUMBER(10,2)
);

-- 2. INSERT TABLE VALUES
INSERT INTO customer_orders10 VALUES (101, 'Arun', 5000);
INSERT INTO customer_orders10 VALUES (102, 'Priya', 3000);
INSERT INTO customer_orders10 VALUES (103, 'Rahul', 7000);

COMMIT;

-- 3. CREATE AUDIT_LOG TABLE
CREATE TABLE audit_log10 (
    log_id NUMBER(5) PRIMARY KEY,
    update_count NUMBER(5)
);

-- 4. INSERT INITIAL COUNTER VALUE
INSERT INTO audit_log10 VALUES (1, 0);

COMMIT;

-- 5. DISPLAY TABLES BEFORE UPDATE
SELECT * FROM customer_orders10;
SELECT * FROM audit_log10;

-- 6. CREATE AFTER UPDATE TRIGGER
CREATE OR REPLACE TRIGGER trg_count_updates
AFTER UPDATE ON customer_orders10
FOR EACH ROW
BEGIN
    UPDATE audit_log10
    SET update_count = update_count + 1
    WHERE log_id = 1;
END;
/

-- 7. UPDATE CUSTOMER ORDER RECORDS
UPDATE customer_orders10
SET order_amount = 6000
WHERE order_id = 101;

UPDATE customer_orders10
SET order_amount = 4000
WHERE order_id = 102;

UPDATE customer_orders10
SET order_amount = 8000
WHERE order_id = 103;

COMMIT;

-- 8. DISPLAY TABLES AFTER UPDATE
SELECT * FROM customer_orders10;
SELECT * FROM audit_log10;
```
**Expected Output:**
- The `audit_log` table will maintain a count of how many updates have been made to the `customer_orders` table.
<img width="469" height="156" alt="image" src="https://github.com/user-attachments/assets/20721d9d-a353-463e-92eb-711458c9559f" />


---

## 5. Write a trigger that checks a condition before allowing insertion into a table.
**Steps:**
- Write a **BEFORE INSERT** trigger on the `employees` table to check if the inserted salary meets a specific condition (e.g., salary must be greater than 3000).
- If the condition is not met, raise an error to prevent the insert.
### Code:
```
-- 1. CREATE EMPLOYEES TABLE
CREATE TABLE employees10 (
    employee_id NUMBER(5) PRIMARY KEY,
    employee_name VARCHAR2(50),
    salary NUMBER(10,2)
);

-- 2. INSERT INITIAL TABLE VALUES
INSERT INTO employees10 VALUES (101, 'Arun', 5000);
INSERT INTO employees10 VALUES (102, 'Priya', 6000);
INSERT INTO employees10 VALUES (103, 'Rahul', 4500);

COMMIT;

-- 3. DISPLAY EMPLOYEES TABLE
SELECT * FROM employees10;

-- 4. CREATE BEFORE INSERT TRIGGER
CREATE OR REPLACE TRIGGER trg_check_salary
BEFORE INSERT ON employees10
FOR EACH ROW
BEGIN
    IF :NEW.salary < 3000 THEN
        RAISE_APPLICATION_ERROR(
            -20001,
            'ERROR: Salary below minimum threshold.'
        );
    END IF;
END;
/

-- 5. INSERT VALID EMPLOYEE
INSERT INTO employees10
VALUES (104, 'Kumar', 7000);

COMMIT;

-- 6. DISPLAY TABLE AFTER VALID INSERT
SELECT * FROM employees10;

-- 7. TRY TO INSERT EMPLOYEE WITH LOW SALARY
INSERT INTO employees10
VALUES (105, 'Ravi', 2000);

-- 8. DISPLAY TABLE AFTER INVALID INSERT ATTEMPT
SELECT * FROM employees10;
```
**Expected Output:**
- If the inserted salary in the `employees` table is below the condition (e.g., salary < 3000), the insert operation is blocked, and an error message is raised, such as: `ERROR: Salary below minimum threshold.`
<img width="470" height="164" alt="image" src="https://github.com/user-attachments/assets/a530e2bf-3cd3-4cd8-9580-05255e0e5350" />

## RESULT
Thus, the PL/SQL trigger programs were written and executed successfully.
