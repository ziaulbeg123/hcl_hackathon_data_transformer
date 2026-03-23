# hcl_hackathon_data_transformer

## OTT Movie Streaming — ETL Data Engineering Project

This project is built using **Informatica IICS (Intelligent Cloud Services)** and **SQL Server** to process OTT movie streaming data, apply data cleansing rules, and generate KPI analytics reports.

---

## Team Members

- Mohd Ziaul Beg
- Suhani Srivastava
- Udbhav Tripathi
- Vitul Rajput

---

## Project Overview

This project processes OTT watch event data through an end-to-end ETL pipeline:

1. Load raw CSV files into SQL Server
2. Apply cleansing rules on dirty watch events
3. Generate clean, rejected, and duplicate output files
4. Build KPI reports for business analytics

---

## Source Datasets (4 Files)

| File | Records | Status |
|---|---|---|
| Watch_Events_Clean.csv | ~400 | Clean |
| Watch_Events_Dirty.csv | ~400 | Requires Cleansing |
| Movie_Master.csv | 150 | Clean |
| User_Master.csv | 120 | Clean |

---

## Data Schema

### Watch_Events (Clean & Dirty)
| Column | Data Type | Description |
|---|---|---|
| EVENT_ID | Integer | Unique event identifier |
| USER_ID | Integer | User identifier |
| MOVIE_ID | Integer | Movie identifier |
| EVENT_TYPE | String | PLAY / PAUSE / REPLAY / COMPLETE / RATING |
| EVENT_TIMESTAMP | DateTime | Event date and time |
| WATCH_MINUTES | Integer | Minutes watched |
| USER_RATING | Integer | User rating 1-5 (only for RATING events) |

### Movie_Master
| Column | Data Type | Description |
|---|---|---|
| MOVIE_ID | Integer | Movie ID |
| MOVIE_NAME | String | Movie/Show name |
| CATEGORY | String | Genre/Category |
| DURATION_MINUTES | Integer | Total duration in minutes |

### User_Master
| Column | Data Type | Description |
|---|---|---|
| USER_ID | Integer | Unique user ID |
| USER_NAME | String | User name |
| AGE | Integer | Age |
| CITY | String | City |
| SUBSCRIPTION_TYPE | String | Basic / Standard / Premium |

---

## Data Cleansing Rules (Applied on Watch_Events_Dirty)

| Rule | Action |
|---|---|
| Invalid EVENT_TYPE | Reject |
| Invalid EVENT_TIMESTAMP | Reject |
| Missing USER_ID or MOVIE_ID | Reject |
| Negative WATCH_MINUTES | Convert to positive using ABS() |
| WATCH_MINUTES > movie duration | Cap to movie duration |
| USER_RATING outside 1-5 | Reject |
| Duplicate EVENT_ID | Mark as duplicate |

### Cleansing Output Files (Router Transformation)
| Group | Condition | Output File |
|---|---|---|
| CLEAN | FINAL_FLAG='PASS' AND REC_COUNT='1' | TGT_CLEAN_WATCH_EVENTS.csv |
| REJECTED | FINAL_FLAG='REJECT' | TGT_REJECTED_WATCH_EVENTS.csv |
| DUPLICATE | REC_COUNT>'1' | TGT_DUPLICATE_WATCH_EVENTS.csv |

---

## KPI Reports

### Task 2 — TGT_USER_ENGAGEMENT_SCORE
**Total User Engagement Score at month level**

- **Formula:** Engagement Score = WATCH_MINUTES * USER_RATING
- **Rule:** NULL, blank, or 0 rating is treated as 1
- **Output:** 1 record per user per month
- **Result:** 111 records

| Column | Description |
|---|---|
| MONTH | Month number (01-12) |
| USER_ID | User identifier |
| USER_NAME | User name |
| ENGAGEMENT_SCORE | Total engagement score for the month |

**IICS Mapping Flow:**
```
SQ_Watch_Events_Clean
        ↓
EXP_CALC
(MONTH = TO_CHAR(EVENT_TIMESTAMP,'MM')
 ENG_SCORE = WATCH_MINUTES * IIF(ISNULL/0/blank, 1, USER_RATING))
        ↓
JNR_USER (Normal Join with SQ_User_Master on USER_ID)
        ↓
AGG_MONTHLY (Group by MONTH+USER_ID+USER_NAME, SUM ENG_SCORE)
        ↓
SRT (MONTH ASC, USER_ID ASC)
        ↓
TGT_USER_ENGAGEMENT_SCORE.csv
```

---

### Task 3 — TGT_CATEGORY_TREND
**Top 3 categories per month based on total watch time**

- **Output:** Month level top 3 categories with number of users and total watch time

| Column | Description |
|---|---|
| MONTH | Month number |
| CATEGORY | Movie category/genre |
| NO_OF_USERS | Number of unique users |
| WATCH_TIME | Total watch time in minutes |

---

### Task 4 — TGT_USER_WATCH_BEHAVIOR
**Average rating per movie per month per user**

- **Formula:** Average of user ratings within the month
- **Output:** Month, Category, User_ID, User_Name, Watch_Time

| Column | Description |
|---|---|
| MONTH | Month number |
| CATEGORY | Movie category |
| USER_ID | User identifier |
| USER_NAME | User name |
| WATCH_TIME | Total watch time |

---

## Repository Files

| File | Description |
|---|---|
| `cleaning.zip` | IICS mapping for data cleansing (Router — Clean/Rejected/Duplicate) |
| `kpi ziaul beg.zip` | IICS KPI mappings by Mohd Ziaul Beg |
| `targeted kpi task 2 ziaul beg.csv` | Task 2 output — User Engagement Score |
| `KPI_CATEGORY_TREND_MAP-Suhani_Srivastava` | Task 3 IICS mapping by Suhani Srivastava |
| `KPI_map_user_watch_behavior-Suhani_Srivastava` | Task 4 IICS mapping by Suhani Srivastava |
| `TRGT_CATEGORY_TREND-kpi3-Suhani_Srivastava` | Task 3 output — Category Trend |
| `TGT_USER_WATCH_BEHAVIOR-kpi4-Suhani_Srivastava` | Task 4 output — User Watch Behavior |
| `Script-27.sql` | SQL script for database setup and queries |
| `kpi flow mohd ziaul beg.pdf` | KPI mapping flow diagram |

---

## Tech Stack

| Tool | Purpose |
|---|---|
| Informatica IICS | ETL Mappings and Pipelines |
| SQL Server | Database for staging and target tables |
| CSV Files | Source and target file format |
| GitHub | Version control and collaboration |

---
