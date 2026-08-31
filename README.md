# Banking Risk & Operations Analytics

An end-to-end banking analytics project focused on analyzing customer behavior, accounts, transactions, credit cards, loans, repayments, branches, and operational activity.

The project demonstrates how SQL, Python, Excel, SAS/VBA concepts, and Power BI can be used together to transform raw banking data into actionable business and risk insights.

---

## Project Overview

Financial institutions generate large volumes of customer, transaction, lending, and operational data.

This project analyzes a simulated banking dataset to answer practical business questions related to:

- Customer and account analysis
- Transaction behavior
- Credit card activity
- Loan portfolio performance
- Loan repayment behavior
- Customer support activity
- Branch-level performance
- Risk indicators
- Operational efficiency
- Customer segmentation
- Banking KPIs and trends

The analysis follows a complete data analytics workflow:

**Raw Data → Data Preparation → Exploratory Analysis → Risk Analysis → SQL Analysis → Power BI Dashboard → Business Insights**

---

## Business Objectives

The primary objectives of this project are to:

1. Analyze customer demographics and banking relationships.
2. Understand account and transaction activity.
3. Identify unusual or potentially risky transaction patterns.
4. Analyze credit card usage and customer spending behavior.
5. Evaluate loan portfolios and repayment performance.
6. Compare branch-level operational performance.
7. Develop meaningful banking KPIs.
8. Build an interactive Power BI dashboard for decision-making.
9. Demonstrate practical SQL and Python analytics skills.
10. Present findings in a format relevant to banking, risk, fraud, and operations teams.

---

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Data cleaning, analysis and exploratory data analysis |
| Pandas | Data manipulation and transformation |
| NumPy | Numerical analysis |
| Matplotlib | Data visualization |
| SQL | Data querying, joins, aggregations and KPI analysis |
| Power BI | Interactive dashboards and business reporting |
| Excel | Data inspection and supporting analysis |
| SAS | Banking/risk analytics concepts |
| VBA | Automation concepts |
| Draw.io | Database schema and workflow documentation |

---

## Dataset

The project uses a simulated banking dataset consisting of multiple related tables.

### Main Data Tables

- `customers.csv` — Customer demographic and profile information
- `accounts.csv` — Customer account information
- `branches.csv` — Branch information
- `cards.csv` — Credit/debit card information
- `card_transactions.csv` — Card transaction records
- `transactions.csv` — Banking transaction records
- `loans.csv` — Loan information
- `loan_payments.csv` — Loan repayment records
- `employees.csv` — Employee information
- `support_tickets.csv` — Customer support activity

The tables are designed to represent relationships commonly found in banking environments.

---

## Project Workflow

```text
                 ┌─────────────────────┐
                 │    Banking Data     │
                 └──────────┬──────────┘
                            │
                            ▼
                 ┌─────────────────────┐
                 │ Data Preparation    │
                 │ & Validation        │
                 └──────────┬──────────┘
                            │
                            ▼
                 ┌─────────────────────┐
                 │ Exploratory Data    │
                 │ Analysis - Python   │
                 └──────────┬──────────┘
                            │
                 ┌──────────┴──────────┐
                 ▼                     ▼
        ┌─────────────────┐   ┌─────────────────┐
        │ SQL Analysis    │   │ Risk Analysis   │
        └────────┬────────┘   └────────┬────────┘
                 │                     │
                 └──────────┬──────────┘
                            ▼
                 ┌─────────────────────┐
                 │ Power BI Dashboard  │
                 └──────────┬──────────┘
                            │
                            ▼
                 ┌─────────────────────┐
                 │ Business Insights   │
                 │ & Recommendations   │
                 └─────────────────────┘
