<img width="6648" height="3604" alt="image" src="https://github.com/user-attachments/assets/2b20d0b8-eb48-48a2-9736-675a54ac5d69" /># ER Diagram Workshop – Submission Template

## Objective
To understand and apply ER modeling concepts by creating ER diagrams for real-world applications.

## Purpose
Gain hands-on experience in designing ER diagrams that represent database structure including entities, relationships, attributes, and constraints.

---

# Scenario A: City Fitness Club Management

**Business Context:**  
FlexiFit Gym wants a database to manage its members, trainers, and fitness programs.

**Requirements:**  
- Members register with name, membership type, and start date.  
- Each member can join multiple programs (Yoga, Zumba, Weight Training).  
- Trainers assigned to programs; a program may have multiple trainers.  
- Members may book personal training sessions with trainers.  
- Attendance recorded for each session.  
- Payments tracked for memberships and sessions.

### ER Diagram:
<img width="6708" height="3856" alt="image" src="https://github.com/user-attachments/assets/ffb8e040-4fe5-4dc6-bb30-8cd1f37cd8be" />


### Entities and Attributes

| Entity | Attributes (PK, FK) | Notes |
|--------|--------------------|-------|
| Member | member_id (PK), name, membership_type|Member details|
| Program|program_id (PK), program_name|Fitness programs|
| Trainer | trainer_id (PK), trainer_name | Trainer details|
|Training_Session |session_id (PK), member_id (FK), trainer_id (FK)| Session details |
| Payment |payment_id (PK), member_id (FK), amount|Payment details|

### Relationships and Constraints

| Relationship | Cardinality | Participation | Notes |
|--------------|------------|---------------|-------|
| Member – Program | M:N | Partial | Joins programs |
| Program – Trainer | M:N | Partial | Handles programs |
| Member – Session | 1:N | Total | Attends sessions |

### Assumptions
- Every member has a unique ID.
- Members can join multiple fitness programs.
- Each training session is assigned to one trainer.

---

# Scenario B: City Library Event & Book Lending System

**Business Context:**  
The Central Library wants to manage book lending and cultural events.

**Requirements:**  
- Members borrow books, with loan and return dates tracked.  
- Each book has title, author, and category.  
- Library organizes events; members can register.  
- Each event has one or more speakers/authors.  
- Rooms are booked for events and study.  
- Overdue fines apply for late returns.

### ER Diagram:
<img width="6648" height="3604" alt="image" src="https://github.com/user-attachments/assets/f9a4fbfa-9507-490d-9cfa-bf3ab433b608" />


### Entities and Attributes

| Entity | Attributes (PK, FK) | Notes |
|--------|--------------------|-------|
| Member | member_id (PK), name, email | Member details |
| Book | book_id (PK), title, author | Book details |
| Book_Copy | copy_id (PK), book_id (FK) | Book copies |
| Loan | loan_id (PK), member_id (FK), copy_id (FK) | Borrowing details |
| Event | event_id (PK), event_title, event_date | Event details |

### Relationships and Constraints

| Relationship | Cardinality | Participation | Notes |
|--------------|------------|---------------|-------|
| Member – Loan | 1:N | Total | Borrows books |
| Book – Book_Copy | 1:N | Total | Has multiple copies |
| Member – Event | M:N | Partial | Registers for events |

### Assumptions
- Every member and book has a unique ID.
- Members can borrow multiple books.
- Fines are charged for late book returns.

---

# Scenario C: Restaurant Table Reservation & Ordering

**Business Context:**  
A popular restaurant wants to manage reservations, orders, and billing.

**Requirements:**  
- Customers can reserve tables or walk in.  
- Each reservation includes date, time, and number of guests.  
- Customers place food orders linked to reservations.  
- Each order contains multiple dishes; dishes belong to categories (starter, main, dessert).  
- Bills generated per reservation, including food and service charges.  
- Waiters assigned to serve reservations.

### ER Diagram:
<img width="6648" height="3976" alt="image" src="https://github.com/user-attachments/assets/f4ba4556-788f-4010-9a1a-26dcde255bd1" />

### Entities and Attributes

| Entity | Attributes (PK, FK) | Notes |
|--------|--------------------|-------|
| Customer | customer_id (PK), name, phone | Customer details |
| Dining_Table | table_id (PK), table_number, capacity | Table details |
| Reservation | reservation_id (PK), customer_id (FK), table_id (FK) | Reservation details |
| Food_Order | order_id (PK), reservation_id (FK) | Order details |
| Dish | dish_id (PK), dish_name, price | Food details |

### Relationships and Constraints

| Relationship | Cardinality | Participation | Notes |
|--------------|------------|---------------|-------|
| Customer – Reservation | 1:N | Total | Makes reservations |
| Table – Reservation | 1:N | Total | Assigned to reservations |
| Reservation – Food_Order | 1:N | Total | Contains orders |
### Assumptions
- Every customer has a unique ID.
- Customers can make multiple reservations.
- Each reservation is assigned one table.

---

## Instructions for Students

1. Complete **all three scenarios** (A, B, C).  
2. Identify entities, relationships, and attributes for each.  
3. Draw ER diagrams using **draw.io / diagrams.net** or hand-drawn & scanned.  
4. Fill in all tables and assumptions for each scenario.  
5. Export the completed Markdown (with diagrams) as **a single PDF**
