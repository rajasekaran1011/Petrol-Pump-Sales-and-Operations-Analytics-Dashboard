# ⛽ Petrol Pump Sales & Operations Analytics Dashboard
 
An end-to-end Power BI dashboard analyzing **11,000+ fuel transactions** across pumps, employees, shifts, and fuel types — built to surface revenue performance, target attainment, and operational trends for a multi-pump fuel station.
 
![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=flat&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-Data%20Modeling-blue)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat&logo=mysql&logoColor=white)
 
---
 
## 📊 Overview
 
This project transforms raw transactional data from a petrol pump business into a single-page interactive dashboard that lets managers monitor **revenue, fuel volume, transaction counts, average bill value, and average fuel price** — each tracked against a defined target — while slicing by pump, shift, employee, fuel type, payment mode, and date.
 
**Live report:** `PETROL PUMP SALES ANALYTICS DASHBOARD` (single-page Power BI report — see `project.pbix`)
 
---
 
## 🎯 Key Metrics (KPI Cards)
 
| KPI | Description |
|---|---|
| **Total Revenue** | Actual revenue vs. Revenue Target, trended by transaction date |
| **Total Litres Sold** | Fuel volume vs. Litres Target |
| **Total Transactions** | Transaction count vs. Transactions Target |
| **Average Bill Value** | Average revenue per transaction vs. target |
| **Average Fuel Price** | Average price per litre vs. target |
 
Each KPI is rendered as a trend-card comparing actuals against target, giving an at-a-glance view of over/under-performance.
 
## 📈 Visuals
 
- **Revenue Trend (Line Chart)** — monthly revenue trend using a date hierarchy
- **Revenue by Pump (Clustered Column Chart)** — performance comparison across pumps
- **Revenue by Employee (Bar Chart)** — top/bottom performing staff
- **Revenue by Shift (Column Chart)** — shift-wise revenue split
- **Transactions by Payment Mode (Donut Chart)** — cash vs. card vs. digital payments
- **Revenue by Fuel Type (Donut Chart)** — petrol/diesel/premium mix
## 🔎 Slicers / Filters
 
Date (transaction), Pump, Shift, Fuel Type, Employee, Payment Mode.
 
---
 
## 🗂️ Data Model
 
Star-schema style model built from **6 relational tables**:
 
| Table | Role |
|---|---|
| `transactions` | Fact table — one row per fuel sale (date/time, payment mode, fuel price) |
| `employees` | Staff dimension + revenue/target measures |
| `pumps` | Pump dimension + litres/transactions/average bill/fuel price targets |
| `shifts` | Shift dimension (e.g., morning/evening/night) |
| `fuel_types` | Fuel type dimension (petrol, diesel, premium, etc.) |
| `fuel_deliveries` | Fuel stock/delivery volumes per pump |
 
Relationships connect `transactions` to `pumps`, `employees`, `shifts`, and `fuel_types`, enabling cross-filtering across all visuals and slicers.
 
## 🧮 Key DAX Measures
 
- `total Revenue`, `Revenue Target`
- `Total Litres`, `Litres Target`
- `Total Transactions`, `Transactions Target`
- `Average Bill`, `Average Bill Target`
- `Average Fuel Price`, `Average Fuel Price Target`
---
 
## 🛠️ Tech Stack
 
- **MySQL** — source data storage and querying (`petrol_pump_db`)
- **Power Query (M)** — data extraction, cleaning, and shaping
- **Power BI / DAX** — data modeling, measures, and visualization
---
 
## 💻 Code
 
DAX measures and Power Query (M) source scripts are in [`dax_and_power_query.md`](./dax_and_power_query.md).
 
## 🚀 How to Use
 
1. Clone/download this repository.
2. Open `project.pbix` in [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (free).
3. If prompted, update the data source connection to your own MySQL instance (`petrol_pump_db`), or refresh using the included data.
4. Explore the dashboard using the slicers on the right-hand side.
---
 
## 👤 About
 
Built by **Rajasekar**, a data analyst focused on turning raw transactional data into decision-ready dashboards using SQL and Power BI.
