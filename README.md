# Consumer Complaint Performance Analytics on Databricks

An end-to-end analytics project on **62,516 consumer financial complaints** (May 2017 to Aug 2023), built entirely on **Databricks Free Edition**: governed data layers in **Unity Catalog**, exploratory SQL in the **SQL Editor**, an interactive **AI/BI Dashboard**, and a **Genie space** for natural-language questions.

> **The question:** where is the system failing consumers, and what should a compliance team fix first?

![Dashboard overview] <img width="1349" height="653" alt="DB2" src="https://github.com/user-attachments/assets/417b1994-cfc1-4a6f-a391-8d871d1c68bf" />



## Key findings

| # | Finding | Evidence |
|---|---------|----------|
| 1 | Complaint volume fell in 2019, then grew three years in a row. 2022 volume was about **65% higher than 2018**. | 7,872 (2018), 7,075 (2019), 8,942 (2020), 11,149 (2021), 12,953 (2022) |
| 2 | **July 2023 spiked** from 1,018 to 1,749 complaints. About **91% of the increase** came from checking/savings accounts (+460) and credit cards (+202). | Month-over-month drill-down by product |
| 3 | **Timeliness is not the problem:** 96.1% of closed complaints got a timely response. | 61,022 closed complaints with a verdict |
| 4 | **Outcomes are:** only 32.7% of resolved complaints ended in any relief. 65.7% got an explanation only. | Outcome mix and relief rate |
| 5 | **Fix-first issues:** incorrect information on a credit report (19.9% relief), fraud or scam (17.8%) and improper use of a report (21.7%) combine high volume with low relief. | Priority matrix (33 issues analysed) |
| 6 | **Web became the dominant channel:** 64.6% of complaints in 2017, 86.7% in 2023. | Channel share by year |

---

## Tech stack

| Area | Tool | How it was used |
|------|------|-----------------|
| Governance | **Unity Catalog** | Three-layer design (raw, clean, analytics) with schemas, table comments and a governed view |
| Exploration | **Databricks SQL Editor + Serverless SQL Warehouse** | Data profiling, validation checks, one query per business question |
| Dashboards | **Databricks AI/BI Dashboards** | 4 KPI counters, 9 charts, a conditional-format table, 4 cross-filters |
| Self-service | **Databricks Genie** | Natural-language space with instructions, column descriptions and tested questions |
| Language | **SQL** | CTEs, window functions (`LAG`, `RANK`, `SUM() OVER`), conditional aggregation, `CROSS JOIN` |

---

## Architecture

```
Uploaded tables (raw)            workspace.financial_consumer_complaints
        |   consumer_complaints, consumer_complaints_data_dictionary
        v   typed, trimmed, NULL-handled, de-duplicated
Clean layer                      workspace.clean_finance_complaints.complaints
        |
        v   business logic: month/year, outcome groups, relief flags
Analytics layer (view)           workspace.analytics_finance_complaints.complaints_enriched
        |
        +--> AI/BI Dashboard   (3 datasets)
        +--> Genie space       (1 governed view)
```

> Databricks Free Edition provides a single default catalog named `workspace`, so the layers are separated by schema rather than by catalog.

---

## Data

- **Source:** consumer financial complaints dataset, 12 columns, one row per complaint.
- **Size:** 62,516 rows, 62,516 distinct complaint IDs.
- **Period:** 2017-05-01 to 2023-08-28.
- **Columns:** complaint ID, channel, date submitted, date received, state, product, sub-product, issue, sub-issue, company public response, company response to consumer, timely response.
- **Not available:** company name, complaint narrative, dollar amounts, population.

---

## Data cleaning and quality checks

| Step | What was done | Why |
|------|---------------|-----|
| Column renaming | Spaces and `?` replaced with snake_case names | Safe SQL and better Genie accuracy |
| Date handling | `TIMESTAMP` cast to `DATE` with the session time zone set to UTC | Avoids dates shifting by one day |
| Blank handling | `NULLIF(trim(x), '')` turns empty text into real NULLs | Blanks are not counted as a category |
| De-duplication | `SELECT DISTINCT` | Removes exact duplicate rows |
| Timeliness flag | 'Yes'/'No' converted to true/false | Allows averaging |
| Validation | Row count (62,516 in, 62,516 out), distinct IDs, null dates (0), missing states (0), date-shift test on two known IDs | Proof that cleaning lost nothing |

### Analytical decisions

- **1,494 "In progress" complaints** have no timeliness verdict or outcome. They are stored as NULL and excluded from both rates. Counting them as failures would bias results against companies.
- **8 "Closed" complaints** do not say whether relief was given, so they are also excluded from relief rates.
- **Rates are `successes / COUNT(column)`**, so NULLs drop out of the denominator automatically.
- **Partial periods:** 2017 (from May) and 2023 (to 28 Aug) are never compared with full years by total. August 2023 is excluded from the monthly trend.
- **Small groups:** SQL uses `HAVING` thresholds (100 or 200 closed complaints) so a rate on a handful of complaints cannot mislead.

---

## Business questions and SQL techniques

| # | Question | Techniques |
|---|----------|------------|
| Q1 | Is complaint volume growing or shrinking? | `GROUP BY`, `LAG()` for month-over-month and year-over-year, CTEs |
| Q2 | Which products generate the most complaints, and is that changing? | `SUM(COUNT(*)) OVER ()`, `PARTITION BY`, `RANK()` |
| Q3 | Where are companies failing to respond on time? | Conditional aggregation, `COUNT(col)` denominators, `HAVING` |
| Q4 | Which complaints actually get remedied? | `CASE WHEN`, relief flags with NULL handling |
| Q5 | How do consumers file complaints, and where do they live? | Multi-dimension grouping, top-N CTE with `JOIN` |
| Q6 | Which issues are both high-volume and poorly handled? | Two CTEs, `CROSS JOIN` against benchmarks, `CASE` priority flag |

SQL files are in [`/sql`](sql/).

### Priority matrix (Q6)

Each issue is compared with the overall averages (96.1% timely, 32.7% relief):

| Flag | Rule |
|------|------|
| Fix first | Below average on both timeliness and relief |
| Watch: slow responses | Below average on timeliness only |
| Watch: low relief | Below average on relief only |
| On track | At or above average on both |

Of 33 issues with enough data, 9 are flagged **Fix first**. The flag is a screening rule, not a statistical test.

---

## Dashboard

**Consumer Complaint Performance Dashboard** (Databricks AI/BI)

- **KPI counters:** total complaints, timely response rate, relief rate, web share
- **Charts:** monthly trend, complaints by product, timely rate by product, relief rate by product, outcome mix, channel mix by year (100% stacked), top 10 states, priority matrix
- **Filters:** Year, Product, State, Channel. Each filter is attached to both the main and the trend dataset, so every chart responds
- **Design:** one main dataset with 1/0/NULL flags (so `AVG` equals a rate), a second dataset that excludes the partial August 2023, and a third for the priority matrix

![Priority matrix] <img width="1346" height="643" alt="DB3" src="https://github.com/user-attachments/assets/76ac5654-9517-4847-935b-9ac2e895d4c4" />


### Dashboard verification

Filter results were checked against the SQL:

| Filter | Dashboard | SQL |
|--------|-----------|-----|
| Year = 2022 | 12,953 | Query 1C |
| Channel = Phone | 4,684 | Query 5A |
| State = CA | 13,709 | Query 5C |

---

## Genie space: Consumer Complaints Explorer

A Genie space on the governed `complaints_enriched` view, configured with:

- General instructions defining how to calculate each rate (including NULL handling), partial periods and the minimum-sample rule
- Column descriptions for the flag and outcome columns
- Five sample questions
- Testing against known answers: phone complaints (4,684), top state (CA, 13,709), overall timely rate (96.1%), 2022 complaints (12,953), overall relief rate (32.7%). All five matched the SQL, and the generated SQL was checked for the correct denominator


---

## Limitations

- State counts are raw volumes, not per capita. No population data was available.
- No company name or narrative text, so analysis by firm or by complaint content is not possible.
- `days_to_receive` is 0 for 79% of complaints, so it is not a useful performance measure.
- The July 2023 spike is located (two products) but not explained. The data cannot show the cause.
- Small filter combinations can produce unreliable rates. Treat rates on fewer than about 100 complaints with caution.
- "Email" (2 rows) and "Web Referral" (90 rows) are tiny channel variants and were left as is.
- The headline findings text box is static and does not change with filters.

## Possible next steps

- Add state population to compute complaints per 100,000 residents
- Add a scheduled refresh and a Databricks Job to rebuild the layers
- Add sub-issue analysis within the Fix-first issues
- Add alerts when the monthly relief rate drops below a threshold

---

## Repository structure

```
.
├── README.md
├── sql/
│   ├── 01_create_clean_table.sql
│   ├── 02_create_analytics_view.sql
│   ├── 03_validation_checks.sql
│   ├── Q1_volume_trend.sql
│   ├── Q2_product_share.sql
│   ├── Q3_timely_response.sql
│   ├── Q4_relief_outcomes.sql
│   ├── Q5_channel_state.sql
│   └── Q6_priority_matrix.sql
├── dashboard/
│   └── Consumer_Complaint_Performance_Dashboard.pdf
└── screenshots/
```

## How to reproduce

1. Upload the complaints table and the data dictionary table to a schema in Unity Catalog.
2. Run the SQL files in order (`01` to `03`), adjusting table names if yours differ.
3. Create a new AI/BI Dashboard and add the datasets described above.
4. Create a Genie space on `complaints_enriched` and add the instructions.



## Acknowledgements

Built as a learning project, with AI assistance (Claude) for guidance. All queries were run, checked and validated by me against the source data.

---

*Built by Manaswini Devaguptapu (https://www.linkedin.com/in/manaswini-d15/). Tools: Databricks Free Edition, Unity Catalog, SQL, AI/BI Dashboards, Genie.*

