# **EXPERIMENT 9: PL/SQL – PROCEDURES AND FUNCTIONS**

## **AIM**

To understand and implement procedures and functions in PL/SQL for performing various operations such as calculations, decision-making, and looping.

## **THEORY**

PL/SQL (Procedural Language/SQL) extends SQL by adding procedural constructs like variables, conditions, loops, procedures, and functions.

Procedures and functions are subprograms that help to divide programs into smaller modules and improve code reusability.

### **1. Procedure**

A PL/SQL procedure is a subprogram that performs a specific action. It does not return a value directly but can return values using OUT parameters.

**Syntax:**

```
CREATE OR REPLACE PROCEDURE procedure_name(parameters)
IS
BEGIN
    -- Statements
END;
/
```

**To call the procedure:**

```
EXEC procedure_name(arguments);
```

### **2. Function**

A PL/SQL function is a subprogram that returns a single value using the RETURN keyword.

**Syntax:**

```
CREATE OR REPLACE FUNCTION function_name(parameters)
RETURN datatype
IS
BEGIN
    -- Statements
    RETURN value;
END;
/
```

**To call the function:**

```
SELECT function_name(arguments) FROM DUAL;
```

### **Difference Between Procedure and Function**

| Procedure                             | Function                               |
| ------------------------------------- | -------------------------------------- |
| Does not return a value directly.     | Must return a value.                   |
| Uses OUT parameters to return values. | Uses RETURN statement.                 |
| Mainly performs an action.            | Mainly calculates and returns a value. |
| Called using EXEC.                    | Can be called using SELECT.            |

## **QUESTION 1: WRITE A PL/SQL PROCEDURE TO FIND THE SQUARE OF A NUMBER**

**Program:**

```
CREATE OR REPLACE PROCEDURE find_square(n IN NUMBER)
IS
    result NUMBER;
BEGIN
    result := n * n;

    DBMS_OUTPUT.PUT_LINE('Square of ' || n || ' is ' || result);
END;
/
```

**Execution:**

```
SET SERVEROUTPUT ON;

EXEC find_square(6);
```

**Output:**

```
Square of 6 is 36

PL/SQL procedure successfully completed.
```

## **QUESTION 2: WRITE A PL/SQL FUNCTION TO RETURN THE FACTORIAL OF A NUMBER**

**Program:**

```
CREATE OR REPLACE FUNCTION get_factorial(n IN NUMBER)
RETURN NUMBER
IS
    fact NUMBER := 1;
BEGIN
    FOR i IN 1..n
    LOOP
        fact := fact * i;
    END LOOP;

    RETURN fact;
END;
/
```

**Execution:**

```
SELECT get_factorial(5) AS factorial FROM DUAL;
```

**Output:**

```
FACTORIAL
----------
120
```

## **QUESTION 3: WRITE A PL/SQL PROCEDURE TO CHECK WHETHER A NUMBER IS EVEN OR ODD**

**Program:**

```
CREATE OR REPLACE PROCEDURE check_even_odd(n IN NUMBER)
IS
BEGIN
    IF MOD(n, 2) = 0 THEN
        DBMS_OUTPUT.PUT_LINE(n || ' is Even');
    ELSE
        DBMS_OUTPUT.PUT_LINE(n || ' is Odd');
    END IF;
END;
/
```

**Execution:**

```
SET SERVEROUTPUT ON;

EXEC check_even_odd(12);
```

**Output:**

```
12 is Even

PL/SQL procedure successfully completed.
```

## **QUESTION 4: WRITE A PL/SQL FUNCTION TO RETURN THE REVERSE OF A NUMBER**

**Program:**

```
CREATE OR REPLACE FUNCTION reverse_number(n IN NUMBER)
RETURN NUMBER
IS
    num NUMBER := n;
    rev NUMBER := 0;
    digit NUMBER;
BEGIN
    WHILE num > 0
    LOOP
        digit := MOD(num, 10);
        rev := rev * 10 + digit;
        num := TRUNC(num / 10);
    END LOOP;

    RETURN rev;
END;
/
```

**Execution:**

```
SELECT reverse_number(1234) AS reversed_number FROM DUAL;
```

**Output:**

```
REVERSED_NUMBER
---------------
4321
```

## **QUESTION 5: WRITE A PL/SQL PROCEDURE TO DISPLAY THE MULTIPLICATION TABLE OF A NUMBER**

**Program:**

```
CREATE OR REPLACE PROCEDURE print_table(n IN NUMBER)
IS
BEGIN
    DBMS_OUTPUT.PUT_LINE('Multiplication table of ' || n);

    FOR i IN 1..10
    LOOP
        DBMS_OUTPUT.PUT_LINE(
            n || ' x ' || i || ' = ' || (n * i)
        );
    END LOOP;
END;
/
```

**Execution:**

```
SET SERVEROUTPUT ON;

EXEC print_table(5);
```

**Output:**

```
Multiplication table of 5
5 x 1 = 5
5 x 2 = 10
5 x 3 = 15
5 x 4 = 20
5 x 5 = 25
5 x 6 = 30
5 x 7 = 35
5 x 8 = 40
5 x 9 = 45
5 x 10 = 50

PL/SQL procedure successfully completed.
```

## **RESULT**

Thus, the PL/SQL programs using procedures and functions were successfully written, compiled, and executed to perform calculations, decision-making, and looping operations.
