# Investment vs. Need: A Data-Driven Look at Egypt's Golden License & Labour Market Metrics

**DEPI Graduation Project — Professional Data Analysis Track**

An end-to-end data analytics and business intelligence project evaluating **EGP 419.44B** in Golden License investments across **27 projects** and **26 unified governorates** against Egypt's labour market and youth unemployment dynamics.

---

## Project Overview

This project investigates whether fast-tracked investments granted under Egypt's Golden License align with regional labour market needs—specifically youth unemployment and wage/contract indicators—and models potential employment scenarios for **2026–2028**.

### Key Highlights & Findings
* **Total Investment:** EGP 419.44B across 27 projects (top governorate share: 67.80%; top project share: 62.94%).
* **Target Jobs & Efficiency:** 58.93K total target jobs (66.32 jobs per EGP Billion; 3,274 average jobs per reporting project).
* **Macro Labour Context:** 6.26% national unemployment rate (2.14M unemployed persons) and EGP 215.05 national average daily wage.
* **Data Quality Audit (`QA_Flag`):** Only **40.7%** of projects (11 out of 27) report complete investment and job metrics, highlighting disclosure gaps.
* **Alignment & Geographic Gap:** 10 governorates with above-average youth unemployment show below-average licensed job allocation ("Missed Opportunities").
* **Forecast & Scenario Modeling (2026–2028):** Linear unemployment trend slope of **-0.283 pp/yr** with an interactive realization-rate scenario simulator (baseline absorption: 2.76% of unemployed / 0.17 pp unemployment rate impact).

---

## Architecture & Tech Stack

1. **Data Collection:** Python (web scraping and structured dataset preparation).
2. **Data Cleaning & Unification:** Power Query & SQL (standardizing project records, sectors, and 26 governorates; `QA_Flag` completeness check).
3. **Data Modeling:** SQL Server (star-schema warehouse design).
4. **Analytics & Visualization:** Power BI & DAX (7 analytical views + Home & Team views, scenario simulation, and policy insights).

---

## Dashboard Views

* **Executive Overview:** Macro KPIs, investment trends, target job changes over time, and investment vs. target jobs.
* **Labour Market Deep Dive:** Social insurance & work contract coverage, average daily wages by sector, gender & youth unemployment gaps, and governorate map.
* **Golden License Portfolio:** Project efficiency, investment distribution, company table, and data completeness breakdown.
* **Investment vs. Need Alignment:** Opportunity quadrants, sectoral investment vs. daily wage, and regional gap analysis.
* **Forecast & Scenario:** 2026–2028 unemployment trajectory and interactive realization-rate simulation.
* **Root Cause:** Governorate and sector investment/job drivers and project breakdown.

---

## Team Members & Roles

* **Shahd Bahi** — Team Leader & Data Cleaning
* **Youssif** — Data Scraping & Data Modeling
* **Hamdy** — DAX
* **Jana** — Initial Dashboards
* **Rana** — Final Dashboards & UI/UX Design

## Repository Structure

* `01_Data_and_Scripts/` — Python and SQL scripts / data pipeline files
* `02_PowerBI_Dashboard/` — Power BI `.pbix` file and dashboard assets
* `03_Presentation_and_Media/` — Final presentation slides and infographic
* `04_Documentation/` — Project documentation and proposal files
* 
![](https://github.com/nhahub/NHA-5-227/blob/main/Screenshot_7-12-2026_1261_app.powerbi.com.jpeg?raw=true)
![](https://github.com/nhahub/NHA-5-227/blob/main/Screenshot_7-12-2026_12616_app.powerbi.com.jpeg?raw=true)
![](https://github.com/nhahub/NHA-5-227/blob/main/Screenshot_7-12-2026_12628_app.powerbi.com.jpeg?raw=true)
![](https://github.com/nhahub/NHA-5-227/blob/main/Screenshot_7-12-2026_12628_app.powerbi.com.jpeg?raw=true)
![](https://github.com/nhahub/NHA-5-227/blob/main/Screenshot_7-12-2026_12643_app.powerbi.com.jpeg?raw=true)
![](https://github.com/nhahub/NHA-5-227/blob/main/Screenshot_7-12-2026_12654_app.powerbi.com.jpeg?raw=true)
![](https://github.com/nhahub/NHA-5-227/blob/main/Screenshot_7-12-2026_12720_app.powerbi.com.jpeg?raw=true)
![](https://github.com/nhahub/NHA-5-227/blob/main/Screenshot_7-12-2026_12731_app.powerbi.com.jpeg?raw=true)
![](https://github.com/nhahub/NHA-5-227/blob/main/Screenshot_7-12-2026_12744_app.powerbi.com.jpeg?raw=true)

 
