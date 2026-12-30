# City Metro Transit System — SQL Analysis

A MySQL project that models a city metro transit system and uses SQL to explore ticket bookings, passenger activity, train performance, fare patterns, data integrity, and query optimization.

**Author:** Shashanka Sekhar Dash  
**Database:** MySQL 8.0  
**Project date:** December 2026

## Project Overview

This project represents the operations of a fictional city metro operator. It contains four connected tables covering stations, trains, registered passengers, and ticket bookings.

The project answers **34 SQL questions**, progressing from database constraints and basic functions to joins, CTEs, window functions, transactions, and indexes.

## Database Structure

| Table | Rows | Description |
|---|---:|---|
| `Stations` | 25 | Station name, city, zone, and opening year |
| `Trains` | 20 | Train name, route line, and capacity |
| `Passengers` | 465 | Passenger name, age, email, and home city |
| `TicketBookings` | 1,490 | Passenger and train references, boarding and destination stations, booking date, fare, seat class, and travel time |

`TicketBookings` is the central table. It has foreign-key relationships with `Passengers` and `Trains`, and two separate relationships with `Stations`—one for the boarding station and one for the destination station.

## SQL Concepts Covered

The 34 questions are organized into six areas:

1. **Constraints and table design**
   - Primary and foreign keys
   - `UNIQUE`, `DEFAULT`, and `CHECK` constraints
   - Testing invalid inserts and constraint errors

2. **Aggregate and text functions**
   - `COUNT()`, `AVG()`, and `COUNT(DISTINCT ...)`
   - `UPPER()` and `LENGTH()`

3. **Date and time functions**
   - `MONTH()`, `YEAR()`, and `DAYNAME()`
   - `DATEDIFF()` and `DATE_ADD()`

4. **Joins, GROUP BY, and HAVING**
   - Joining related tables
   - Aggregating bookings and fares
   - Filtering grouped results with `HAVING`
   - Finding unmatched records with `LEFT JOIN`

5. **Subqueries, CTEs, and views**
   - Subqueries with `WHERE` and `IN`
   - Common Table Expressions (`WITH`)
   - Creating and querying a view

6. **Window functions, CASE, transactions, and indexes**
   - `RANK()` and `DENSE_RANK()`
   - `PARTITION BY` and window frames
   - `LAG()` and `LEAD()`
   - `CASE` expressions
   - `START TRANSACTION`, `ROLLBACK`
   - Single-column and composite indexes

## Key Findings

The following findings are based on the original **1,490 bookings** dated 1 April to 20 July 2026. Fares are shown without a currency because the dataset does not specify one.

| Metric | Finding |
|---|---:|
| Total fare collected | 146,091.57 |
| Average fare | 98.05 |
| Fare range | 15.01–179.93 |
| Passengers with at least one booking | 448 of 465 |
| Average travel time | 52.6 minutes |

### Booking demand

- April: 409 bookings
- May: 378 bookings
- June: 405 bookings
- July (1–20): 298 bookings
- Saturday and Sunday were the busiest days in the period; Friday was the quietest.
- July had the highest average daily booking rate, despite being an incomplete month.

### Route-line performance

| Route line | Trains | Bookings | Total fare |
|---|---:|---:|---:|
| Line 3 | 7 | 526 | 52,723.24 |
| Line 5 | 6 | 439 | 42,023.57 |
| Line 2 | 4 | 294 | 28,627.04 |
| Line 4 | 3 | 231 | 22,717.72 |

Line 3 recorded the highest total fare, alongside the highest number of trains. Bookings per train were broadly similar across the four lines.

### Fare observations

- Average Premium fare: 99.07
- Average General fare: 97.80
- The correlation between fare and travel time was approximately -0.01.
- Bookings with fares above 100 represented about 48% of booking volume and 69% of total fare.

### Recommendations from the analysis

- Review whether fares should vary more clearly with trip length and whether Premium class should have a more meaningful surcharge.
- Investigate stations with lower boarding activity, beginning with Central Junction.
- Consider re-engaging the 17 registered passengers who had not booked a ticket.

## Repository Contents

A suggested repository layout:

```text
city-metro-transit-sql/
├── metro_transit_full.sql
├── Metro_Transit_SQL_Report.docx
└── README.md
```

- **`metro_transit_full.sql`** — SQL script containing the database setup, table definitions, and data used for the project.
- **`Metro_Transit_SQL_Report.docx`** — Project report with the 34 questions, SQL queries, result samples, insights, and conclusions.
- **`README.md`** — Project overview and summary of the analysis.

If you use a different filename or format for the report, update the repository layout above to match.

## How to Run

1. Install **MySQL 8.0** and open MySQL Workbench (or another MySQL client).
2. Open `metro_transit_full.sql`.
3. Execute the script to create and populate the project tables. Follow any database-selection or creation statements included at the beginning of the script.
4. Once the data is loaded, run the queries from the project report against the created database.

> Run the SQL setup script before executing the analysis queries so that the required tables and data exist.

## Limitations

- The dataset appears to be sample data. Its patterns demonstrate SQL analysis methods and should not be interpreted as facts about a real metro system.
- The dataset does not include departure times, so peak-hour demand and actual capacity utilization cannot be measured.
- Fare values have no specified currency.
- The analysis period ends on 20 July 2026; July is therefore only a partial month.

## Conclusion

This project demonstrates how MySQL can be used to move from data integrity and relational table design to practical analysis and optimization. It highlights the importance of choosing the right grouping columns and window partitions, validating query results, and understanding what the available data can—and cannot—tell us.

---

**Tools:** MySQL 8.0 · MySQL Workbench  
**Topics:** SQL · Relational Database Design · Data Analysis · Window Functions · Query Optimization
