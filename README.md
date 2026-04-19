# Supply Chain Analysis — Automated Data Pipeline and Insights

## Overview

This project addresses delivery performance issues in an FMCG supply chain by building an automated data pipeline and conducting analysis on key metrics such as On-Time delivery, In-Full delivery, and OTIF (On Time In Full).

Daily sales data is automatically collected from email, loaded into a PostgreSQL database via N8N, and analyzed using Quadratic to surface business insights for decision-making.

---

## Problem Statement

The supply chain team receives daily sales and delivery data via email. Manually handling this data was time-consuming and error-prone. The goal was to automate the entire data ingestion process and use AI-powered analysis to identify patterns causing poor delivery performance across customers and products.

---

## Technical Architecture

```
Gmail (Daily Sales Email)
        |
N8N Workflow — triggered every minute
        |
Extract two CSV attachments from email
        |
        |--- fact_aggregate    --> PostgreSQL
        |--- fact_order_line   --> PostgreSQL
                                       |
                              Quadratic (Analysis)
                                       |
                            Business Insights Report
```

---

## Tools and Technologies

| Tool | Usage |
|---|---|
| N8N | Workflow automation and data pipeline |
| Gmail API (OAuth2) | Email trigger to detect incoming sales reports |
| PostgreSQL | Relational database to store structured supply chain data |
| Quadratic | AI-powered spreadsheet for analysis and visualization |
| Exchange Rate Data | Currency normalization across regions |

---

## N8N Workflow

The workflow polls Gmail every minute for emails with the subject "Daily Sales". On detection, it downloads the attached CSV files and inserts the data into the corresponding PostgreSQL tables.

### fact_aggregate

Stores summarized delivery performance per order.

| Column | Data Type |
|---|---|
| order_id | string |
| customer_id | number |
| order_placement_date | date |
| on_time | number |
| in_full | number |
| otif | number |

### fact_order_line

Stores line-level order and delivery details.

| Column | Data Type |
|---|---|
| order_id | string |
| customer_id | number |
| product_id | number |
| order_placement_date | date |
| agreed_delivery_date | date |
| actual_delivery_date | date |
| order_qty | number |
| delivery_qty | number |
| On Time | number |
| In Full | number |
| On Time In Full | number |

> Note: In the current workflow version, `agreed_delivery_date` and `actual_delivery_date` are mapped from `order_placement_date`. This is a known limitation and can be updated once separate date fields are available in the source data.

---

## Key Metrics

- **OT% (On-Time Rate)** — percentage of orders delivered on or before the agreed date
- **IF% (In-Full Rate)** — percentage of orders delivered with the complete quantity
- **OTIF%** — combined metric; order is counted only if both on-time and in-full conditions are met

---

## Repository Structure

```
supply-chain-analysis/
|
|-- README.md
|-- n8n/
|   |-- supply_chain_n8n_workflow.json
|-- quadratic/
    |-- Exchange_Rate.grid
    |-- Exchange_Rate.xlsx
```

---

## How to Use

### 1. Set Up N8N
- Install N8N from https://n8n.io
- Import `supply_chain_n8n_workflow.json` into your N8N instance (the workflow will appear as "My workflow" after import — you can rename it)
- Re-link your Gmail OAuth2 credentials
- Re-link your PostgreSQL credentials
- Activate the workflow

### 2. Set Up PostgreSQL
Create the `fact_aggregate` and `fact_order_line` tables using the schemas listed above.

### 3. Open the Quadratic Analysis
- Open Quadratic at https://www.quadratic.ai
- Load `Exchange_Rate.grid` to view the analysis (a `.xlsx` version is also included for reference)
- Connect to your PostgreSQL instance for live data

---

## References

- Project tutorial: https://youtu.be/PglKAYgRdJ4
- Project files and exercises: https://codebasics.io/resources

---

## Notes

This project was built as part of a structured learning exercise from Codebasics. The workflow and analysis are functional but may have scope for further refinement. Feedback and suggestions are welcome.
https://www.linkedin.com/in/nihalsadique/
