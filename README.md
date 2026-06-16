# Football Ticket Booking System

A relational database design and SQL query assignment built around a simplified football ticket booking platform. This project covers ERD design, schema creation, data seeding, and intermediate-to-advanced SQL querying.

---

## Project Structure

```
├── QUERY.sql      # All CREATE, INSERT, and SELECT queries
└── README.md      # Project documentation
```

---

## Database Schema

The system consists of **3 tables:**

### Users

Stores all registered users (fans and ticket managers).

| Column       | Type         | Constraint                               |
| ------------ | ------------ | ---------------------------------------- |
| user_id      | INT          | PRIMARY KEY                              |
| full_name    | VARCHAR(100) |                                          |
| email        | VARCHAR(100) | UNIQUE                                   |
| role         | VARCHAR(20)  | CHECK ('Ticket Manager', 'Football Fan') |
| phone_number | VARCHAR(20)  | NULLABLE                                 |

### Matches

Catalogs all football match events.

| Column              | Type          | Constraint                                                   |
| ------------------- | ------------- | ------------------------------------------------------------ |
| match_id            | INT           | PRIMARY KEY                                                  |
| fixture             | VARCHAR(100)  |                                                              |
| tournament_category | VARCHAR(50)   |                                                              |
| base_ticket_price   | DECIMAL(10,2) | CHECK (>= 0)                                                 |
| match_status        | VARCHAR(20)   | CHECK ('Available', 'Selling Fast', 'Sold Out', 'Postponed') |

### Bookings

Records individual ticket purchases linking users to matches.

| Column         | Type          | Constraint                                              |
| -------------- | ------------- | ------------------------------------------------------- |
| booking_id     | INT           | PRIMARY KEY                                             |
| user_id        | INT           | FOREIGN KEY → Users                                     |
| match_id       | INT           | FOREIGN KEY → Matches                                   |
| seat_number    | VARCHAR(10)   | NULLABLE                                                |
| payment_status | VARCHAR(20)   | CHECK ('Pending', 'Confirmed', 'Cancelled', 'Refunded') |
| total_cost     | DECIMAL(10,2) | CHECK (>= 0)                                            |

---

## ERD Relationships

- **One to Many:** One User → Many Bookings
- **Many to One:** Many Bookings → One Match
- **One to One (logical):** Each booking row maps exactly one user to one match

---

## SQL Queries Covered

| Query | Concept Used                                          |
| ----- | ----------------------------------------------------- |
| Q1    | `WHERE` with multiple conditions                      |
| Q2    | `ILIKE` pattern matching                              |
| Q3    | `IS NULL` + `COALESCE`                                |
| Q4    | `INNER JOIN` across 3 tables                          |
| Q5    | `LEFT JOIN` (includes users with no bookings)         |
| Q6    | Subquery with `AVG()`                                 |
| Q7    | Subquery with `MAX()` + `LIMIT` / `OFFSET` pagination |

---

## How to Run

1. Open **pgAdmin** or any PostgreSQL client (e.g., TablePlus, DBeaver).
2. Create a new database (e.g., `football_booking`).
3. Open and run `QUERY.sql` — it will:
   - Drop existing tables (safe re-run)
   - Create all 3 tables with constraints
   - Seed sample data
   - Execute all 7 queries

---

## Tech Stack

- **Database:** PostgreSQL
- **ERD Tool:** Draw.io / Lucidchart
- **SQL Client:** pgAdmin / TablePlus
