# sql-data-warehouse-project
Building a modern data warehouse with SQL Server, including ETL process, data modeling, and analytics

## 📖 Overview

This project implements a data warehouse using the **Medallion Architecture** (Bronze, Silver, Gold). Raw data from CRM and ERP source systems is ingested, cleansed, transformed, and modeled into business-ready views for reporting and analysis.

## 🏗️ Architecture

**Source → Data Warehouse (Bronze → Silver → Gold) → Consume**

### Source Systems
- **Systems:** CRM and ERP
- **Object Type:** CSV files
- **Interface:** Files in folder

### 🥉 Bronze Layer: Raw Data
- **Object Type:** Tables
- **Load:** Batch processing, full load (truncate & insert)
- **Transformation:** None
- **Data Model:** None (as-is)

### 🥈 Silver Layer: Cleaned & Standardized Data
- **Object Type:** Tables
- **Load:** Batch processing, full load (truncate & insert)
- **Transformations:**
  - Data cleansing
  - Data standardization
  - Data normalization
  - Derived columns
  - Data enrichment
- **Data Model:** None (as-is)

### 🥇 Gold Layer: Business-Ready Data
- **Object Type:** Views
- **Load:** No load (views only)
- **Transformations:**
  - Data integration
  - Aggregations
  - Business logic
- **Data Model:** Star schema, flat table, aggregated table

### Consumption
- BI & reporting (Power BI, Tableau)
- Ad-hoc SQL queries
- Machine learning

## 🛠️ Tech Stack
- SQL Server
- T-SQL (ETL scripts, views)
- CSV data sources
- Draw.io (architecture diagram)

## 📂 Repository Structure
```
sql-data-warehouse-project/
├── datasets/        # Source CRM and ERP CSV files
├── docs/            # Architecture diagrams and documentation
├── scripts/
│   ├── bronze/      # Raw data ingestion scripts
│   ├── silver/      # Cleansing and transformation scripts
│   └── gold/        # Views for the analytical data model
├── tests/           # Data quality checks
├── LICENSE
└── README.md
```

## 🚀 Getting Started
1. Clone the repository:
   ```bash
   git clone https://github.com/yashwiniganesh/sql-data-warehouse-project.git
   ```
2. Install SQL Server and SQL Server Management Studio (SSMS).
3. Run the Bronze layer scripts to create tables and load the CSV data.
4. Run the Silver layer scripts to clean and transform the data.
5. Run the Gold layer scripts to create the analytical views.
6. Connect your BI tool or run SQL queries on the Gold views.

## 🎯 Objectives
- Consolidate CRM and ERP data into a single source of truth
- Improve data quality through cleansing and standardization
- Provide a star schema model for analytics and reporting

## 🛡️ License

This project is licensed under the [MIT License](LICENSE). You are free to use, modify, and share this project with proper attribution.

## 👤 Author

**Yashwini Ganesh**
