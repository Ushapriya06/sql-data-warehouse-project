🚀 SQL Data Warehouse Project

"SQL Server" (https://img.shields.io/badge/SQL_Server-CC2927?style=for-the-badge&logo=microsoftsqlserver&logoColor=white)
"T-SQL" (https://img.shields.io/badge/T--SQL-4479A1?style=for-the-badge&logo=microsoftsqlserver&logoColor=white)
"Git" (https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
"GitHub" (https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)

Welcome to my SQL Data Warehouse Project repository! This project demonstrates the development of a modern data warehouse using Microsoft SQL Server.

The project integrates sales data from two source systems, CRM and ERP, and transforms raw data into clean, structured, and business-ready information using the Medallion Architecture (Bronze, Silver, and Gold).

The goal is to build a centralized data warehouse that supports analytical reporting and business decision-making.

---

📂 Repository Structure

sql-data-warehouse-project/
│
├── datasets/
│   ├── source_crm/
│   │   ├── cust_info.csv
│   │   ├── prd_info.csv
│   │   └── sales_details.csv
│   │
│   └── source_erp/
│       ├── CUST_AZ12.csv
│       ├── LOC_A101.csv
│       └── PX_CAT_G1V2.csv
│
├── docs/
│   ├── data_architecture.jpeg
│   ├── data_flow.jpeg
│   ├── data_model.jpeg
│   ├── ETL_methods.jpeg
│   ├── data_catalog.md
│   ├── data_layers.pdf
│   ├── naming_conventions.md
│   └── requirements.md
│
├── scripts/
│   ├── bronze/
│   │   └── proc_load_bronze.sql
│   │
│   ├── silver/
│   │   ├── ddl_silver.sql
│   │   └── proc_load_silver.sql
│   │
│   └── gold/
│       └── ddl_gold.sql
│
├── tests/
│   ├── quality_checks_silver.sql
│   └── quality_checks_gold.sql
│
└── README.md

---

🏗️ Data Architecture

The data warehouse follows the Medallion Architecture, which consists of three layers:

"Data Architecture" (docs/data_architecture.jpeg)

Bronze Layer

- Stores raw data from CRM and ERP source systems.
- Loads CSV files into SQL Server using BULK INSERT.
- Preserves the original source data.

Silver Layer

- Cleans and standardizes the raw data.
- Handles missing values and duplicate records.
- Performs data type conversions.
- Applies data quality checks and business transformation rules.

Gold Layer

- Stores business-ready analytical views.
- Integrates customer, product, and sales information.
- Provides data for reporting and analysis.
- Implements a Star Schema-style dimensional model.

---

📊 Project Overview

Objective

The main objective of this project is to develop a modern SQL Server data warehouse that consolidates sales information from multiple source systems into a unified structure for analytical reporting.

Data Sources

The project uses six CSV files from two source systems.

CRM System

File| Description
"cust_info.csv"| Customer information
"prd_info.csv"| Product information
"sales_details.csv"| Sales transaction details

ERP System

File| Description
"CUST_AZ12.csv"| Customer demographic information
"LOC_A101.csv"| Customer location information
"PX_CAT_G1V2.csv"| Product category information

ETL Process

The project follows an Extract, Transform, and Load process.

1. Extract: Load CRM and ERP CSV files into the Bronze layer.
2. Transform: Clean, standardize, and integrate data in the Silver layer.
3. Load: Create analytical views in the Gold layer.

Data Modeling

The Gold layer contains three analytical views:

View| Description
"gold.dim_customers"| Combines customer information from CRM and ERP
"gold.dim_products"| Combines product details and category information
"gold.fact_sales"| Contains sales transactions connected to customers and products

The model follows a Star Schema-style design, with a central fact view connected to customer and product dimension views.

"Data Model" (docs/data_model.jpeg)

Data Flow

The following diagram illustrates how data moves through the warehouse layers.

"Data Flow" (docs/data_flow.jpeg)

ETL Methods

The project uses SQL Server stored procedures and BULK INSERT for data ingestion and transformation.

"ETL Methods" (docs/ETL_methods.jpeg)

---

🛠️ Important Links & Tools

Resource| Link
GitHub Repository| "SQL Data Warehouse Project" (https://github.com/Ushapriya06/sql-data-warehouse-project)
Microsoft SQL Server| "Download SQL Server" (https://www.microsoft.com/en-us/sql-server/sql-server-downloads)
SQL Server Management Studio| "Download SSMS" (https://learn.microsoft.com/en-us/ssms/install/install)
Git| "Download Git" (https://git-scm.com/)
GitHub| "Visit GitHub" (https://github.com/)

---

📋 Requirements

To work with this project, you need:

- Microsoft SQL Server
- SQL Server Management Studio (SSMS)
- Git
- Basic knowledge of SQL
- Basic understanding of databases and ETL concepts

Getting Started

1. Clone the repository

git clone https://github.com/Ushapriya06/sql-data-warehouse-project.git

2. Open SQL Server Management Studio

Connect to your SQL Server instance.

3. Review the project scripts

Explore the "scripts/" directory and review the Bronze, Silver, and Gold SQL scripts.

4. Configure the data paths

Update the CSV file paths in the Bronze loading procedure according to your local project directory.

5. Execute the ETL process

Run the required database setup and loading scripts in the correct order: Bronze, Silver, and Gold.

6. Perform data quality checks

Execute the SQL scripts available in the "tests/" directory to validate the transformed data.

---

🧪 Data Quality Checks

Data quality is an important part of this project.

The following checks are implemented:

- Null value validation.
- Duplicate record detection.
- Primary key uniqueness.
- Data standardization.
- Invalid and negative product cost checks.
- Product date validation.
- Sales date validation.
- Referential integrity between fact and dimension views.

Test scripts:

- "quality_checks_silver.sql"
- "quality_checks_gold.sql"

---

📚 Additional Documentation

Detailed project documentation is available in the "docs/" folder.

- "Data Catalog" (docs/data_catalog.md)
- "Data Layers" (docs/data_layers.pdf)
- "Naming Conventions" (docs/naming_conventions.md)
- "Project Requirements" (docs/requirements.md)

---

🎯 What I Learned

Through this project, I gained practical experience in:

- SQL querying and data manipulation.
- Microsoft SQL Server.
- ETL processes.
- Medallion Architecture.
- Data cleaning and transformation.
- Data integration from multiple source systems.
- Dimensional data modeling.
- Data quality testing.
- Git and GitHub project management.

---

🙌 Acknowledgment

I would like to acknowledge Data with Baraa for the learning inspiration and guidance that helped me understand data warehousing concepts and work on this project.

---

👩‍💻 About Me

Hi, I'm G Ushapriya, an Engineering graduate from Hyderabad, India, aspiring to become a Data Analyst.

I'm passionate about data analysis, finding meaningful insights, and solving problems using data.

Currently, I'm strengthening my skills in:

- SQL
- Python
- Microsoft Excel
- Power BI
- Exploratory Data Analysis
- Data Cleaning and Transformation
- Data Visualization
- Statistical Analysis

My goal is to build a career as a Data Analyst and turn raw data into meaningful business insights.

---

🔗 Connect With Me

- GitHub: "Ushapriya06" (https://github.com/Ushapriya06)
- LinkedIn: "G Ushapriya" (https://www.linkedin.com/in/usha-priya-3830072a9/)

---

📄 License

This project is intended for educational and portfolio purposes.
