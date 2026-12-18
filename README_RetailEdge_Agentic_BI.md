# Agentic AI-Powered Business Intelligence & Analytics Automation System

**Tech Stack:** Gmail \| n8n \| Supabase \| PostgreSQL \| SQL \|
Quadratic \| AI Agents\
**Project Status:** In Progress

## 1. Project Overview

This project aims to automate business data collection, processing,
storage, and analysis using AI-powered agents and workflow automation.

The system is designed to receive business reports through Gmail,
extract CSV attachments, validate records, and store structured data in
a centralized Supabase PostgreSQL database. The processed data is then
analyzed using SQL and Quadratic to generate actionable business
insights.

## 2. Business Problem

Retail businesses receive multiple reports containing customer, sales,
order, product, and inventory information. Manually downloading,
processing, and analyzing these reports is time-consuming and can lead
to duplicate records, inconsistent data, and delayed business decisions.

**Our solution:** Build an automated data pipeline that reduces
repetitive manual work and enables faster, data-driven decision-making.

## 3. Project Architecture

``` text
        Gmail
          |
          v
    Incoming CSV Reports
          |
          v
         n8n
   Email Classification
   CSV Extraction
   Data Validation
          |
          v
  Supabase PostgreSQL
   Centralized Database
          |
          v
       Quadratic
    SQL & Data Analysis
          |
          v
    Business Insights
```

## 4. Technologies Used

  Technology   Purpose
  ------------ -----------------------------------------------
  Gmail        Receive business reports and CSV attachments
  n8n          Workflow automation and agent orchestration
  Supabase     Cloud database platform
  PostgreSQL   Relational data storage and SQL analysis
  Quadratic    Business analytics and data exploration
  AI Agents    Email classification and analytics assistance

## 5. Dataset Overview

The project uses a synthetic Indian retail business dataset representing
operations during 2025.

  Dataset             Records Description
  --------------- ----------- ---------------------------------
  Customers               100 Customer information
  Products                 30 Product catalog
  Orders                  400 Customer order records
  Order Details         1,004 Product-level order information
  Inventory               390 Inventory snapshots
  Sales Targets            60 Monthly regional sales targets
  **Total**         **1,984** **Across 6 relational tables**

## 6. Key Analytical Findings

Analysis of the synthetic dataset produced the following results:

  Metric                                    Finding
  -------------------------------- ----------------
  Fulfilled orders                              326
  Net sales                             ₹35.40 lakh
  Top revenue category               Home & Kitchen
  Category revenue contribution               30.1%
  Repeat customer rate                        85.6%
  Highest revenue city                    Bengaluru
  Bengaluru net sales                    ₹6.06 lakh
  Top revenue-generating product       Cookware Set
  Cookware Set net sales                 ₹3.39 lakh

*Calculation methodology:* Fulfilled orders include Delivered and
Shipped statuses. Repeat-customer rate is based on 83 repeat customers
out of 97 customers with fulfilled purchases. Sales values use net sales
after discounts.

## 7. Business Insights

-   **Sales Performance:** Home & Kitchen contributes the largest share
    of net sales.
-   **Customer Behavior:** A high repeat-purchase rate indicates strong
    repeat buying activity in the synthetic dataset.
-   **Regional Performance:** Bengaluru generates the highest net sales
    among the represented cities.
-   **Product Performance:** Cookware Set is the highest
    revenue-generating product.
-   **Inventory Management:** Inventory snapshots can be compared with
    reorder levels to identify potential stock shortages.

## 8. Planned AI Agents

  -----------------------------------------------------------------------
  Agent                               Responsibility
  ----------------------------------- -----------------------------------
  Email Classification Agent          Identifies report types from
                                      incoming emails

  Data Processing Agent               Coordinates CSV validation and
                                      processing

  Analytics Assistant                 Helps answer business questions
                                      using SQL and database information
  -----------------------------------------------------------------------

## 9. Implementation Roadmap

-   [x] Generate synthetic business datasets.
-   [x] Design six relational database tables.
-   [x] Perform initial quantitative analysis.
-   [ ] Complete Supabase database setup and CSV imports.
-   [ ] Build Gmail and n8n automation workflows.
-   [ ] Implement data validation and duplicate handling.
-   [ ] Connect Quadratic to Supabase.
-   [ ] Develop SQL-based business analytics.
-   [ ] Implement AI-powered analytics assistance.
-   [ ] Test and document the complete workflow.

## 10. Expected Business Impact

-   Reduce repetitive manual CSV collection and data entry.
-   Improve data consistency through validation and duplicate handling.
-   Centralize business information in a relational database.
-   Accelerate business reporting and analysis.
-   Support better decisions through AI-assisted business insights.

## 11. Repository Structure

``` text
Agentic-Business-Intelligence/
│
├── datasets/
│   ├── customers.csv
│   ├── products.csv
│   ├── orders.csv
│   ├── order_details.csv
│   ├── inventory.csv
│   └── sales_targets.csv
│
├── sql/
│   ├── create_tables.sql
│   └── business_analysis.sql
│
├── n8n/
│   └── workflow.json
│
├── analysis/
│   └── business_insights.md
│
└── README.md
```

*The repository structure is a planned layout; add workflow exports and
SQL files as they are implemented.*

## 12. Project Objective

To develop an AI-powered business intelligence system that combines
workflow automation, relational database management, and data analytics
to transform raw business reports into meaningful and actionable
insights.

**Note:** All business data and findings are based on a synthetic
dataset created for educational and portfolio purposes. The end-to-end
automation pipeline is currently under development.
