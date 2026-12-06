# Experiment 9: PL/SQL – Procedures and Functions

## AIM
To understand and implement procedures and functions in PL/SQL for performing various operations such as calculations, decision-making, and looping.

---

## THEORY

PL/SQL (Procedural Language/SQL) extends SQL by adding procedural constructs like variables, conditions, loops, procedures, and functions. Procedures and functions are subprograms that help modularize the code and improve reusability.

### **Procedure**
A PL/SQL **procedure** is a subprogram that performs a specific action. It does not return a value directly but can return values using `OUT` parameters.

**Syntax:**
```sql
CREATE OR REPLACE PROCEDURE procedure_name (parameters)
IS
BEGIN
   -- statements
END;
```

To call the procedure

```sql
EXEC procedure_name(arguments);
```

### **Function**
A PL/SQL **function** is a subprogram that returns a single value using the RETURN keyword.

```sql
CREATE OR REPLACE FUNCTION function_name (parameters)
RETURN datatype
IS
BEGIN
   -- statements
   RETURN value;
END;
```

To call the function:

```sql
SELECT function_name(arguments) FROM DUAL;
```

Key Differences:

-A procedure does not return a value, whereas a function must return a value.
-Functions can be called from SQL queries, procedures cannot (in most cases).

## 1. Write a PL/SQL Procedure to Find the Square of a Number

### Steps:
- Create a procedure named `find_square`.
- Declare a parameter to accept a number.
- Inside the procedure, compute the square of the input number.
- Use `DBMS_OUTPUT.PUT_LINE` to display the result.
- Call the procedure with a number as input.
### Code:
```
CREATE OR REPLACE PROCEDURE find_square(a NUMBER)
IS
    s NUMBER;
BEGIN
    s := a * a;
    DBMS_OUTPUT.PUT_LINE('Square of ' || a || ' is ' || s);
END;
/
EXEC find_square(6);

```
**Expected Output:**  
Square of 6 is 36
<img width="951" height="718" alt="image" src="https://github.com/user-attachments/assets/05fa26a3-bb63-4adc-b71e-2e3e8d61b1fc" />

<img width="951" height="718" alt="image" src="https://github.com/user-attachments/assets/9f143f3c-94c7-4263-8511-331d91e952bc" />

---

## 2. Write a PL/SQL Function to Return the Factorial of a Number

### Steps:
- Create a function named `get_factorial`.
- Declare a parameter to accept a number.
- Use a loop to calculate the factorial.
- Return the result using the `RETURN` statement.
- Call the function using a `SELECT` statement or in an anonymous block.
### Code:
```
CREATE OR REPLACE FUNCTION get_factorial(n NUMBER)
RETURN NUMBER
IS
    f NUMBER := 1;
BEGIN
    FOR i IN 1..n LOOP
        f := f * i;
    END LOOP;

    RETURN f;
END;
/
SELECT get_factorial(5) FROM DUAL;
```
**Expected Output:**  
Factorial of 5 is 120
<img width="949" height="718" alt="image" src="https://github.com/user-attachments/assets/c40d895c-7a57-4f3f-8a77-cd4d7bb6c006" />
<img width="949" height="718" alt="image" src="https://github.com/user-attachments/assets/f8f9b4e4-f82c-438c-93b7-6204f3f28fd4" />

---

## 3. Write a PL/SQL Procedure to Check Whether a Number is Even or Odd

### Steps:
- Create a procedure named `check_even_odd`.
- Accept an input parameter.
- Use the `MOD` function to check if the number is divisible by 2.
- Display whether it is Even or Odd using `DBMS_OUTPUT.PUT_LINE`.

### Code:
```
CREATE OR REPLACE PROCEDURE check_even_odd(n NUMBER)
IS
BEGIN
    IF MOD(n, 2) = 0 THEN
        DBMS_OUTPUT.PUT_LINE(n || ' is Even');
    ELSE
        DBMS_OUTPUT.PUT_LINE(n || ' is Odd');
    END IF;
END;
/
EXEC check_even_odd(12);
```
**Expected Output:**  
12 is Even
<img width="939" height="729" alt="image" src="https://github.com/user-attachments/assets/ef390144-7ab0-4bb9-ac94-10e4641f0014" />
<img width="939" height="729" alt="image" src="https://github.com/user-attachments/assets/a519c052-99e7-49da-a621-4fec3cf5b51e" />

---

## 4. Write a PL/SQL Function to Return the Reverse of a Number

### Steps:
- Create a function named `reverse_number`.
- Accept an input number as parameter.
- Use a loop to reverse the digits of the number.
- Return the reversed number.
- Call the function and display the output.
### Code:
```
CREATE OR REPLACE FUNCTION reverse_number(n NUMBER)
RETURN NUMBER
IS
    r NUMBER := 0;
    d NUMBER;
    temp NUMBER := n;
BEGIN
    WHILE temp > 0 LOOP
        d := MOD(temp, 10);
        r := r * 10 + d;
        temp := TRUNC(temp / 10);
    END LOOP;

    RETURN r;
END;
/
SELECT reverse_number(1234) FROM DUAL;
```
**Expected Output:**  
Reversed number of 1234 is 4321
<img width="981" height="723" alt="image" src="https://github.com/user-attachments/assets/97e79ef1-4114-4645-864b-41559b527563" />
<img width="981" height="723" alt="image" src="https://github.com/user-attachments/assets/394ccb72-189c-4d32-9831-d006364611e5" />

---

## 5. Write a PL/SQL Procedure to Display the Multiplication Table of a Number

### Steps:
- Create a procedure named `print_table`.
- Accept an input number.
- Use a loop from 1 to 10 to multiply the input number.
- Display the multiplication results using `DBMS_OUTPUT.PUT_LINE`.
### Code:
```
CREATE OR REPLACE PROCEDURE print_table(n NUMBER)
IS
BEGIN
    FOR i IN 1..10 LOOP
        DBMS_OUTPUT.PUT_LINE(n || ' x ' || i || ' = ' || (n * i));
    END LOOP;
END;
/
EXEC print_table(5);
```
**Expected Output:**  
Multiplication table of 5:  
5 x 1 = 5  
5 x 2 = 10  
5 x 3 = 15  
...  
5 x 10 = 50
<img width="984" height="709" alt="image" src="https://github.com/user-attachments/assets/167e840d-fe8b-40b6-a5d9-2d39d90f2d96" />
<img width="984" height="709" alt="image" src="https://github.com/user-attachments/assets/b6733739-8e7d-4a6a-bcfd-c8c794e82212" />

## RESULT
Thus, the PL/SQL programs using procedures and functions were written, compiled, and executed successfully.
