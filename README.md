# hcl_hackathon_data_transformer

## OTT Movie Streaming — ETL Data Engineering Project

This project is built using **Informatica IICS** and **SQL Server** to process OTT (Over The Top) movie streaming data and generate KPI reports.

---

## Project Overview

We have 4 source datasets:

| File | Records | Status |
|---|---|---|
| Watch_Events_Clean.csv | ~400 | Clean |
| Watch_Events_Dirty.csv | ~400 | Requires Cleansing |
| Movie_Master.csv | 150 | Clean |
| User_Master.csv | 120 | Clean |

---

## Architecture & Flow

1. Load all CSV files into SQL Server database
2. Apply cleansing rules on Watch_Events_Dirty data
3. Generate 3 cleansing outputs — Clean, Rejected, Duplicate
4. Build FACT_WATCH_HISTORY with derived fields
5. Generate KPI output files

---

## KPI Outputs

### Task 2 — TGT_USER_ENGAGEMENT_SCORE.csv
- **What it does:** Calculates total user engagement score at month level
- **Formula:** `Engagement Score = WATCH_MINUTES * USER_RATING`
- **Rule:** NULL or blank or 0 rating is treated as 1
- **Output:** 1 record per user per month
- **Columns:** MONTH, USER_ID, USER_NAME, ENGAGEMENT_SCORE

---

## IICS Mapping — Task 2

| Step | Transformation | What it does |
|---|---|---|
| 1 | SQ_Watch_Events_Clean | Read watch events data |
| 2 | SQ_User_Master | Read user master for USER_NAME |
| 3 | EXP_CALC | Calculate MONTH and ENG_SCORE |
| 4 | JNR_USER | Join Watch Events with User Master |
| 5 | AGG_MONTHLY | Group by Month+User, SUM score |
| 6 | SRT | Sort by MONTH and USER_ID |
| 7 | TGT | Load to output CSV |

---

## Data Cleansing Rules

- Invalid EVENT_TYPE → Reject
- Invalid EVENT_TIMESTAMP → Reject
- Missing USER_ID or MOVIE_ID → Reject
- Negative WATCH_MINUTES → Convert to positive
- WATCH_MINUTES > movie duration → Cap to duration
- USER_RATING outside 1-5 → Reject
- Duplicate EVENT_ID → Mark as duplicate

---

## Tech Stack

- **ETL Tool:** Informatica IICS (Intelligent Cloud Services)
- **Database:** SQL Server
- **Source Format:** CSV Files
- **Target Format:** CSV Files

---

## Results

| KPI | Output File | Records |
|---|---|---|
| User Engagement Score | TGT_USER_ENGAGEMENT_SCORE.csv | 111 |

---

## Author

Campus Drive Showcase — Mar 2026
