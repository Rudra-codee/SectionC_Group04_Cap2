# NST DVA Capstone 2 - Project Repository

> **Newton School of Technology | Data Visualization & Analytics**
> A 2-week industry simulation capstone using Python, GitHub, and Tableau to convert raw data into actionable business intelligence.

---

## Project Overview

| Field               | Details                                                 |
| ------------------- | ------------------------------------------------------- |
| **Project Title**   | Uber & Ola Ride Analytics and Cancellation Optimization |
| **Sector**          | Transportation / Ride-Hailing Services                  |
| **Team ID**         | Group 4                                                 |
| **Section**         | C                                                       |
| **Faculty Mentor**  | *To be filled*                                          |
| **Institute**       | Newton School of Technology                             |
| **Submission Date** | Apr 17 – Apr 28, 2026                                   |

---

### Team Members

| Role | Name | GitHub Username |
|---|---|---|
| Project Lead | Rudraksh Rathod | `Rudra-codee` |
| Data Lead | Rudraksh Rathod | `Rudra-codee` |
| ETL Lead | Akhil Nath reddy | `akhilnathreddy` |
| Analysis Lead | Meka Chaitanya Sai | `chaitanyasai-meka` |
| Visualization Lead | Manas Aniruddha Selukar | `manas-2212` |
| Strategy Lead | Akhil Sharma | `AkhilSharma11681` |
| PPT and Quality Lead | Dev Jindal| `Devjin27` |

## Business Problem

How can ride cancellations and booking patterns be analysed to improve service reliability and optimise ride allocation across time, location, and vehicle types?

**Project Description**

> This project focuses on analysing ride booking and cancellation patterns in ride-hailing services such as Uber and Ola. The goal is to identify inefficiencies in service delivery, understand customer and driver behaviour, and improve overall operational performance.

**Decision Supported**

> This analysis enables stakeholders to identify high-cancellation scenarios and take actions such as optimising driver allocation during peak hours, improving matching efficiency, adjusting pricing strategies, and enhancing overall customer experience.

---

## Dataset

| Attribute               | Details                                                                                   |
| ----------------------- | ----------------------------------------------------------------------------------------- |
| **Source Name**         | Kaggle                                                                                    |
| **Direct Access Link**  | https://www.kaggle.com/datasets/hetmengar/ola-and-uber-ride-booking-and-cancellation-data |
| **Row Count**           | ~103,000                                                                                  |
| **Column Count**        | 13+                                                                                       |
| **Time Period Covered** | July 2024                                                                                 |
| **Format**              | CSV                                                                                       |

**Key Columns Used**

| Column Name         | Description                                       | Role in Analysis            |
| ------------------- | ------------------------------------------------- | --------------------------- |
| Booking Status      | Indicates whether ride was completed or cancelled | KPI (Cancellation Rate)     |
| Pickup Location     | Starting location of ride                         | Location analysis           |
| Drop Location       | Ending location of ride                           | Demand patterns             |
| Vehicle Type        | Type of ride selected                             | Segmentation                |
| Booking Value       | Total fare of ride                                | Revenue KPI                 |
| Ride Distance       | Distance of ride                                  | Pricing & behavior analysis |
| Payment Method      | Mode of payment used                              | Customer behavior analysis  |
| Cancellation Reason | Reason for cancellation                           | Root cause analysis         |
| Date & Time         | Timestamp of booking                              | Time-based trends           |

---

## KPI Framework

| KPI                        | Definition                     | Formula / Computation                 |
| -------------------------- | ------------------------------ | ------------------------------------- |
| Ride Cancellation Rate (%) | Percentage of rides cancelled  | (Cancelled Rides / Total Rides) × 100 |
| Average Ride Value         | Average revenue per ride       | Total Booking Value / Total Rides     |
| Completion Rate (%)        | Percentage of successful rides | (Completed Rides / Total Rides) × 100 |

---

## Tableau Dashboard
| Item | Details |
| -------------------- | ---------------------------------------------------------------------------------------------------- |
| **Dashboard URL** | [Root Cause Analysis Dashboard](https://public.tableau.com/views/SectionC-Group4-UberOlaRideAnalysis/RootCauseAnalysis-WhyCancellationsHappen) |
| **Executive View** | [Executive KPI Dashboard](https://public.tableau.com/app/profile/rudraksh.rathod/viz/notebook1_17774550228100/Dashboard2) |
| **Operational View** | [Business Recommendations Simulator](https://public.tableau.com/app/profile/dev.jindal/viz/DB3-DVA-CP2/BusinessRecommendationsImpactSimulator) |
| **Main Filters** | Vehicle Type, Payment Method, Time of Day, Peak Hour, Weekend, Cancellation Reason |

---

## Key Insights

- Only 62.1% of bookings result in a completed ride — platform loses ₹2.1 Cr per period
- Sahakar Nagar has 64.86% cancellation rate — highest risk pickup location
- Driver cancellations (17.9%) exceed customer cancellations (10.2%) — policy problem, not demand problem
- 20K+ driver cancellations have "No Reason" — indicates zero accountability enforcement
- Cancellations are uniform across all 24 hours — problem is structural, not time-based
- Vehicle breakdown causes 40.5% of all incomplete rides — maintenance checks missing
- All 7 vehicle types have equal cancellation rates (~2,600 each) — systemic platform issue
- Average driver rating is consistent ~4.0 across all vehicle types
---

## Recommendations

| # | Insight | Recommendation | Expected Impact |
|---|---------|----------------|-----------------|
| 1 | 17.9% driver cancellations = ₹1.01 Cr lost | Driver commitment incentive program during peak demand | Recover ₹25-30L |
| 2 | 20K+ no-reason driver cancellations | 3-strike cancellation policy with earnings deduction | Recover ₹10-15L |
| 3 | Top customer reason: driver not moving | In-app real-time driver ETA tracker feature | Recover ₹11.5L |
| 4 | 9.8% bookings fail — no driver found | Geo-targeted driver recruitment in high-cancellation zones | ₹16.5L opportunity |
| 5 | 40.5% incomplete rides = vehicle breakdown | Mandatory vehicle health check at driver login | 796 fewer failures |

---

## Repository Structure

```text
SectionName_TeamID_ProjectName/
|
|-- README.md
|
|-- data/
|   |-- raw/
|   `-- processed/
|
|-- notebooks/
|   |-- 01_extraction.ipynb
|   |-- 02_cleaning.ipynb
|   |-- 03_eda.ipynb
|   |-- 04_statistical_analysis.ipynb
|   `-- 05_final_load_prep.ipynb
|
|-- scripts/
|   `-- etl_pipeline.py
|
|-- tableau/
|   |-- screenshots/
|   `-- dashboard_links.md
|
|-- reports/
|   |-- README.md
|   |-- project_report_template.md
|   `-- presentation_outline.md
|
|-- docs/
|   `-- data_dictionary.md
```

---

## Tech Stack

| Tool                   | Purpose                  |
| ---------------------- | ------------------------ |
| Python (Pandas, NumPy) | Data cleaning & analysis |
| Jupyter Notebook       | Development & analysis   |
| Tableau Public         | Dashboard visualization  |
| GitHub                 | Version control          |

---

## Analytical Pipeline

1. Define business problem
2. Extract dataset
3. Clean and transform data
4. Perform exploratory data analysis
5. Build Tableau dashboard
6. Generate insights and recommendations
7. Final report and presentation

---

## Evaluation Focus

* Problem clarity
* Data cleaning quality
* Depth of analysis
* Dashboard effectiveness
* Actionable insights

---

*Newton School of Technology - Data Visualization & Analytics | Capstone 2*
