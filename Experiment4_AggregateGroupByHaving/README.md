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
--
<img width="1130" height="613" alt="image" src="https://github.com/user-attachments/assets/e22d1749-9922-4b14-a9dc-abd3cb122984" />


```sql
SELECT Specialty, COUNT(*) AS TotalDocto
FROM Doctors
GROUP BY Specialty
ORDER BY Specialty;
```

**Output:**

<img width="1076" height="801" alt="image" src="https://github.com/user-attachments/assets/bbec9c50-5867-482c-afc9-3c402e468640" />


**Question 2**
---
How many medical records were created in each month?
```sql
SELECT 
strftime('%Y-%m',Date) AS Month,
COUNT(*) AS TotalRecords
FROM
MedicalRecords
GROUP BY
Month
ORDER BY
Month;
```

**Output:**
<img width="625" height="501" alt="image" src="https://github.com/user-attachments/assets/7bb2c46b-f80e-4154-a363-2035dd0528e5" />



**Question 3**
---
<img width="1237" height="642" alt="image" src="https://github.com/user-attachments/assets/b2c15fcc-cec7-4910-8f6b-2420eaab0b41" />

```sql
SELECT 
PatientID,
COUNT(Medication) AS TotalMedications
FROM
Prescriptions
GROUP BY
PatientID;
```

**Output:**

<img width="1265" height="810" alt="image" src="https://github.com/user-attachments/assets/bab874bf-0929-4dba-8bb4-2bb5e8d62928" />


**Question 4**
---
<img width="1038" height="538" alt="image" src="https://github.com/user-attachments/assets/e8154c6b-1a1a-49f8-8169-b3a875c4fa20" />


```sql
SELECT name AS fruit_name, inventory AS lowest_quantity
FROM fruits
ORDER BY inventory ASC
LIMIT 1;
```

**Output:**

<img width="976" height="382" alt="image" src="https://github.com/user-attachments/assets/f32040c1-dd93-45cf-866f-602fdba22024" />


**Question 5**
---
<img width="812" height="470" alt="image" src="https://github.com/user-attachments/assets/01ff642e-d1dc-43a7-b71f-1ceb949314ee" />


```sql
SELECT SUM(income) AS total_income
FROM employee
WHERE age>=40;
```

**Output:**
<img width="912" height="397" alt="image" src="https://github.com/user-attachments/assets/f3a7c235-d1fc-44de-91d7-f03bd99a9cb1" />



**Question 6**
---

<img width="882" height="465" alt="image" src="https://github.com/user-attachments/assets/34995c20-4396-44d8-b3e7-6defd1c1101a" />

```sql
SELECT 
name,
email,
LENGTH(email) AS min_email_length
FROM
customer
ORDER BY
LENGTH(email) ASC
LIMIT 1;
```

**Output:**

<img width="1253" height="407" alt="image" src="https://github.com/user-attachments/assets/34c84c12-f7aa-482a-b579-6e4643f6fbf9" />


**Question 7**
---
<img width="1138" height="482" alt="image" src="https://github.com/user-attachments/assets/e17107ef-64f7-4759-8e12-6cddf1bc837f" />


```sql
SELECT SUM(workhour) AS "Total working hours"
FROM employee1;
```

**Output:**

<img width="755" height="397" alt="image" src="https://github.com/user-attachments/assets/6eee9d1b-b03c-4c1b-a606-d6db577d9ed8" />


**Question 8**
---
<img width="1221" height="467" alt="image" src="https://github.com/user-attachments/assets/9897f756-ff00-4d97-8333-088bc7930aae" />


```sql
SELECT (age/5)*5 AS age_group, AVG(age)
FROM customer1
GROUP BY (age/5)*5
HAVING AVG(age)<24;
```

**Output:**

<img width="785" height="410" alt="image" src="https://github.com/user-attachments/assets/335d4d2b-2e72-40fc-808f-3ef0a619bbb2" />


**Question 9**
---
<img width="1223" height="490" alt="image" src="https://github.com/user-attachments/assets/50dec1f7-1a3a-4f07-a814-ff99935eb07b" />


```sql
SELECT age, MIN(income)
FROM employee
GROUP BY age
HAVING MIN(income)<400000;
```

**Output:**

<img width="887" height="485" alt="image" src="https://github.com/user-attachments/assets/920309f7-6a2d-42e9-a705-d9e31e5799e9" />


**Question 10**
---
<img width="1200" height="487" alt="image" src="https://github.com/user-attachments/assets/52e445f8-1cc1-4705-9de7-c4d4bd7cd91e" />


```sql
SELECT category_id, SUM(price) AS Total_Cost
FROM products
GROUP BY category_id
HAVING SUM(price)>50;
```

**Output:**
<img width="712" height="432" alt="image" src="https://github.com/user-attachments/assets/3810ecc7-4c94-4c83-bfbf-3ecca364aed8" />

## RESULT
Thus, the SQL queries to implement aggregate functions, GROUP BY, and HAVING clause have been executed successfully.
