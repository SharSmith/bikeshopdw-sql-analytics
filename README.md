# BikeShopDW SQL Analytics Project

## Overview
This repository showcases a SQL analytics project using the **BikeShopDW** database. The goal is to answer practical business questions (pricing, demand, product attributes, and manufacturer patterns) using aggregation, grouping, and reporting-style queries.

It is organized as a portfolio-ready SQL project with clear documentation and reusable query files.

---

## Database Schema (ERD)
The database schema diagram is included here:
- `docs/erd/BikeShopDW_ERD.png`

Key entities used in the analysis include:
- **Purchase** (transaction-level facts: pricing, tax, ship price, dates)
- **Bicycle** (bike attributes: model, paint, frame size)
- **Component / Part** (parts installed on bikes, manufacturers, costs)
- **Customer, Store, Employee, Address** (business context dimensions)
- **Model, Paint** (product look/line attributes)

---

## What's Included
- **SQL queries**: `sql/queries/Project4_Queries.sql`
- **Project results/report**: `docs/report/Project_4_Result.docx`
- **ERD**: `docs/erd/BikeShopDW_ERD.png`

---

## Skills Demonstrated
- SQL aggregation and reporting (COUNT, SUM, AVG, MIN/MAX)
- GROUP BY, HAVING, ORDER BY
- Multi-table joins across a relational schema
- Business interpretation of query output (pricing, demand, and product trends)

---

## How to Use
1. Open your SQL environment (e.g., MySQL Workbench).
2. Ensure the BikeShopDW database is available.
3. Run the queries in:
   - `sql/queries/Project4_Queries.sql`
4. Reference the ERD for table relationships:
   - `docs/erd/BikeShopDW_ERD.png`

---

## Repository Structure
```
docs/
  erd/                 # schema diagram
  report/              # written interpretation/results
sql/
  queries/             # SQL scripts used to answer business questions
outputs/               # optional exports (charts, screenshots)
```

---

## Author
**Sharon Smith**
