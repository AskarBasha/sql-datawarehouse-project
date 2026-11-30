# Data Warehouse and Analytics Project

A modern data warehouse built in SQL Server that consolidates sales data from two source systems (CRM and ERP) into a clean, analysis-ready model.

## 🏗️ Data Architecture

<img width="1736" height="1061" alt="Data Architecture drawio" src="https://github.com/user-attachments/assets/5fdcb112-54eb-4e80-b23f-56b459a019a2" />


The project follows the **Medallion Architecture** with three layers:

- **Bronze**: raw data loaded as-is from the source CSV files.
- **Silver**: cleansed, standardized and normalized data.
- **Gold**: business-ready data modeled as a star schema for reporting and analytics.

## 📖 Project Overview

1. **Architecture design**: a three-layer data warehouse (Bronze, Silver, Gold).
2. **ETL pipelines**: extract, transform and load data from the source systems into the warehouse.
3. **Data modeling**: fact and dimension tables optimized for analytical queries.
4. **Analytics and reporting**: SQL-based reports and dashboards.

## 🚀 Project Requirements

### Data Engineering: Building the Data Warehouse

**Objective:** Develop a SQL Server data warehouse to consolidate sales data and support analytical reporting and decision-making.

- **Data sources:** Two source systems (ERP and CRM), provided as CSV files.
- **Data quality:** Cleanse and resolve data quality issues before analysis.
- **Integration:** Combine both sources into a single, user-friendly data model.
- **Scope:** Latest dataset only; no historization required.
- **Documentation:** Clear documentation of the data model for business stakeholders and analytics teams.

### Data Analysis: BI and Reporting

**Objective:** Build SQL-based analytics that deliver insights into:

- Customer behavior
- Product performance
- Sales trends

## 📂 Repository Structure

```
├── datasets/     # Source CSV files (CRM and ERP)
├── docs/         # Architecture diagrams, data model, naming conventions
├── scripts/
│   ├── bronze/   # Load raw data
│   ├── silver/   # Clean and transform data
│   └── gold/     # Create analytical views and tables
├── tests/        # Data quality checks
└── README.md
```

## 🛠️ Tools Used

- **SQL Server** and **SSMS**: database and development environment
- **Git / GitHub**: version control
- **draw.io**: architecture and data model diagrams

## ▶️ How to Run

1. Clone the repository.
2. Run `init_database.sql` to create the database and schemas.
3. Run the Bronze scripts to load the raw data.
4. Run the Silver scripts to clean and transform it.
5. Run the Gold scripts to build the star schema.
6. Run the tests in `tests/` to validate data quality.

## 📈 Insights Delivered

- Customer behavior analysis
- Product performance analysis
- Sales trend analysis

## 🙏 Acknowledgements

Based on the Data With Baraa data warehouse project: https://github.com/DataWithBaraa/sql-data-warehouse-project

## 🛡️ License

This project is licensed under the MIT License.

## 👤 About Me

Hi, I'm Askar Basha, I am a Data Analyst

- LinkedIn: https://www.linkedin.com/in/askarbasha-btech/

