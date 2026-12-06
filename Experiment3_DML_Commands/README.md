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
--
<img width="758" height="217" alt="image" src="https://github.com/user-attachments/assets/1496cf70-4f5b-41e2-bd0f-2a13c6e57519" />


```sql
--UPDATE products 
SET availability = availability * 2
WHERE product_id = 1;
```

**Output:**

<img width="1238" height="342" alt="image" src="https://github.com/user-attachments/assets/09dc6360-9f34-4c78-b537-b12f91723bfe" />

**Question 2**
---
-- <img width="996" height="212" alt="image" src="https://github.com/user-attachments/assets/3b76341c-3017-42ae-8b71-fe095bac83fc" />


```sql
-- UPDATE products 
SET product_name = 'Grapefruit'
WHERE product_id = 4;
```

**Output:**
<img width="1213" height="337" alt="image" src="https://github.com/user-attachments/assets/5e5be890-7c79-4e0a-a812-820404da017a" />



**Question 3**
---
-- <img width="1261" height="647" alt="image" src="https://github.com/user-attachments/assets/72964c17-5650-4453-a04d-0df2f7c2f892" />



```sql
-- UPDATE EMPLOYEES 
SET EMAIL = 'not available',
COMMISSION_PCT = 0.55
WHERE DEPARTMENT_ID = 110;
```

**Output:**

<img width="1272" height="460" alt="image" src="https://github.com/user-attachments/assets/567eb4f1-43fb-4233-b2c4-568e2e5c7344" />


**Question 4**
---
-- <img width="1228" height="742" alt="image" src="https://github.com/user-attachments/assets/1c9d7737-2557-474f-96bb-3e3697d4abac" />


```sql
--UPDATE employees
SET first_name = 'John'
WHERE department_id = 80 AND commission_pct < 0.35;
```

**Output:**
<img width="1305" height="562" alt="image" src="https://github.com/user-attachments/assets/70c76faf-51fc-47d9-8f3d-e3ed12c40e02" />



**Question 5**
---
-- <img width="1047" height="451" alt="image" src="https://github.com/user-attachments/assets/b2a5c2ce-68c6-4675-8deb-a1fa042d3000" />


```sql
--UPDATE sales 
SET total_sell_price = quantity * sell_price
WHERE product_id = 10;
```

**Output:**
<img width="1302" height="541" alt="image" src="https://github.com/user-attachments/assets/d4f9a7b1-b9a1-4642-8527-9f0a34ab7508" />



**Question 6**
---
-- <img width="726" height="518" alt="image" src="https://github.com/user-attachments/assets/30a6f9aa-c92c-49d5-9412-6735b87d8bbe" />


```sql
-- DELETE FROM Doctors 
WHERE last_name IS NULL;
```

**Output:**
<img width="1270" height="717" alt="image" src="https://github.com/user-attachments/assets/f199e1b8-8522-47bd-9e20-38a8b392c252" />



**Question 7**
---
-- <img width="755" height="440" alt="image" src="https://github.com/user-attachments/assets/6e963e7c-512f-449f-8f60-c9bb1c83a032" />


```sql
-- DELETE FROM Surgeries WHERE surgery_id = 3;
```

**Output:**
<img width="1306" height="397" alt="image" src="https://github.com/user-attachments/assets/19c072e0-6ac5-4614-a775-2d9e8560e296" />


**Question 8**
---
-- <img width="1267" height="451" alt="image" src="https://github.com/user-attachments/assets/a641c480-461a-4f46-b0d6-8a483e98e073" />


```sql
-- DELETE FROM customer 
WHERE CUST_CITY != 'New York' AND OUTSTANDING_AMT > 5000;
```

**Output:**
<img width="1312" height="622" alt="image" src="https://github.com/user-attachments/assets/d6a37db8-2263-4ce1-b772-82678c59c951" />


**Question 9**
---
-- <img width="1285" height="466" alt="image" src="https://github.com/user-attachments/assets/20590341-e41a-4c82-8d29-993ad9bac0e7" />


```sql
-- DELETE FROM Customer 
WHERE GRADE = 2
AND CUST_NAME LIKE 'M%'
AND PAYMENT_AMT < 3000;
```

**Output:**
<img width="1352" height="436" alt="image" src="https://github.com/user-attachments/assets/4f95a52d-25e7-4bc2-8075-37c27776af6b" />


**Question 10**
---
-- <img width="1277" height="460" alt="image" src="https://github.com/user-attachments/assets/063fdf0e-a4d9-44f8-941a-9fa3298a8486" />


```sql
--DELETE FROM Customer 
WHERE (GRADE = 3 OR AGENT_CODE = 'A008')
AND OUTSTANDING_AMT < 5000;
```

**Output:**
<img width="1276" height="465" alt="image" src="https://github.com/user-attachments/assets/89633dbc-8ff3-4fcf-bec6-97e757494c54" />



## RESULT
Thus, the SQL queries to implement DML commands have been executed successfully.
