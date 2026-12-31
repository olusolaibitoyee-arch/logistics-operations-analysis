# Logistics Operations Analysis

TS Academy Capstone Project, February 2026 to May 2026

## Overview

This project studied delivery performance for a logistics operation using records from 2022 to 2024. The data covered 85,410 completed loads and $525M in base revenue. The goal was to find where time and money were being lost, and to present the findings in a dashboard that a manager could read once and understand.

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
- Trucks waited at loading docks for **92 minutes on average**, and the pattern appeared across the operation's **50 facilities**.
- Fleet utilization averaged **83%**, so the trucks themselves were not the main problem.
- Safety claims came to **$2.64M across 169 incidents**.
- Taken together, the picture was clear: the company was losing time at the dock, before the road journey even started.

## Recommendation

Start with dock scheduling. If trucks are booked into time slots and loaded on arrival, waiting time should fall and on-time delivery should rise with it. Wait time should also be tracked by terminal every month, so managers can see which sites improve and which do not.

## Definitions and corrections

The headline text inside the original Power BI dashboard uses different definitions from the findings above, so the two do not match at first glance. The findings in this README are the corrected ones; each was recomputed from the data inside the dashboard file itself on December 30, 2026. A one-page corrected summary of the dashboard headlines is included as `corrected-dashboard-summary.png`.

- **On-time delivery:** the dashboard headline says 55.67%, because its on-time measure counts pickup events as well as delivery events (95,095 of 170,820 events). The finding here counts delivery events only: 44.61% of the 85,410 delivery events were flagged on time, reported as 45%.
- **Revenue:** the $525M figure is base revenue, the sum of the load revenue column ($525,051,600.58). The dashboard's "total revenue" measure adds fuel surcharges and accessorial charges and gives $561.15M. Both totals are real; they are different definitions, and this project reports the base figure.
- **Fleet utilization:** the dashboard measure shows 98.16%, but that measure is flawed: the utilization metrics table holds a single month, so its available-hours denominator covers one month only. The 83% reported here comes from the per-truck utilization rate in the data itself (median 83.9%, mean capped at 100% = 82.7%).
- **Dock wait:** the 92 minutes is the mean detention time across all 170,820 delivery and pickup events (91.54 minutes). The wait was recorded across the 50 facilities in the facilities table. An earlier version of this write-up said "35 terminals"; no count of 35 exists in the data, so that figure has been removed and replaced with the verified facility count.
- **Safety claims:** corrected from $2.65M across 170 incidents to $2.64M across 169 incidents. The safety incident table has 169 records and its claim amounts sum to $2,639,757.77.

## Files in this repository

- `README.md` - this project write-up.
- `CAPSTONE PROJECT.pbix` - the original 5-page Power BI dashboard file for this project.
- `corrected-dashboard-summary.png` - a corrected one-page summary of the dashboard headline figures, using the definitions explained above.
- `Olusola_Fagbohun_Writing_Sample_TS_Academy_Project.pdf` and `.docx` - a plain written account of this project (what I was given, how I cleaned the data, what I looked at, what I found, and what I recommended), prepared earlier as a writing sample.

The original SQL queries and Python scripts for this project are not included in this repository.
