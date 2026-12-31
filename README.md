# Logistics Operations Analysis

TS Academy Capstone Project, February 2026 to May 2026

## Overview

This project studied delivery performance for a logistics operation using records from 2022 to 2024. The data covered 85,410 completed loads and $525M in revenue. The goal was to find where time and money were being lost, and to present the findings in a dashboard that a manager could read once and understand.

## Tools

- Microsoft Excel (Power Query) for cleaning
- SQL Server Management Studio (SSMS) for cleaning, joining, and modelling
- SQL for queries
- Python (pandas) for analysis
- Power BI (DAX, Power Query) for the dashboard

## What I did

- Cleaned, joined, and modelled 14 relational datasets covering customers, drivers, facilities, fuel, trips, and trucks.
- Checked the data for missing values, repeated records, and values that did not match across tables before joining them.
- Wrote SQL queries and Python (pandas) scripts to evaluate on-time delivery, fleet utilization, fuel spend, and safety claims.
- Built a 5-page Power BI dashboard: Executive Overview, Delivery Performance, Fleet Utilization, Driver Performance, and Financial Performance.

## Key findings

- Only **45%** of deliveries arrived on time. This was a system-wide problem, not one bad site.
- Trucks waited at loading docks for **92 minutes on average**, and the pattern appeared across **35 terminals**.
- Fleet utilization averaged **83%**, so the trucks themselves were not the main problem.
- Safety claims came to **$2.65M across 170 incidents**.
- Taken together, the picture was clear: the company was losing time at the dock, before the road journey even started.

## Recommendation

Start with dock scheduling. If trucks are booked into time slots and loaded on arrival, waiting time should fall and on-time delivery should rise with it. Wait time should also be tracked by terminal every month, so managers can see which sites improve and which do not.

## Files in this repository

- `README.md` - this project write-up.
- `Olusola_Fagbohun_Writing_Sample_TS_Academy_Project.pdf` and `.docx` - a plain written account of this project (what I was given, how I cleaned the data, what I looked at, what I found, and what I recommended), prepared earlier as a writing sample.

The original SQL queries, Python scripts, and Power BI (.pbix) file are not included in this repository. This repository is a project write-up, plus the written project account above. It does not claim to contain the original code or dashboard file.
