🚀 Data Warehouse and Analytics Project

"SQL Server" (https://img.shields.io/badge/SQL%20Server-CC2927?style=for-the-badge&logo=microsoftsqlserver&logoColor=white)
"SQL" (https://img.shields.io/badge/SQL-4479A1?style=for-the-badge&logo=databricks&logoColor=white)
"Git" (https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
"GitHub" (https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)

Welcome to my Data Warehouse and Analytics Project repository! 🚀

This project demonstrates the development of a modern data warehouse using Microsoft SQL Server, integrating sales data from two source systems: CRM and ERP.

The project transforms raw data into clean, structured, and meaningful information using the Medallion Architecture (Bronze, Silver, and Gold layers).

It covers the complete data warehousing process, including data ingestion, ETL pipelines, data cleansing, data integration, dimensional modeling, and SQL-based analytics.

---

📌 Project Overview

The primary objective is to develop a modern SQL Server data warehouse that consolidates sales information from multiple source systems into a unified structure for analytical reporting and business decision-making.

The project focuses on:

- Importing data from CRM and ERP source systems.
- Building a structured data warehouse.
- Implementing Bronze, Silver, and Gold layers.
- Developing ETL pipelines using SQL.
- Cleaning and standardizing raw data.
- Integrating multiple source systems.
- Creating analytical views using Star Schema modeling.
- Performing data quality checks.
- Supporting customer, product, and sales analysis.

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
│   ├── ETL_methods.jpeg
│   ├── data_architecture.jpeg
│   ├── data_catalog.md
│   ├── data_flow.jpeg
│   ├── data_layers.pdf
│   ├── data_model.jpeg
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
├── .gitignore
├── LICENSE
└── README.md

---

🏗️ Data Architecture

This project follows the Medallion Architecture, which consists of three layers: Bronze, Silver, and Gold.

"Data Architecture" (docs/data_architecture.jpeg)

🥉 1. Bronze Layer – Raw Data

The Bronze Layer stores raw data directly from the CRM and ERP source systems.

Key activities:

- Importing raw data from CSV files.
- Loading data into SQL Server tables.
- Preserving the original source data structure.
- Using BULK INSERT for data ingestion.
- Implementing stored procedures for loading data.

🥈 2. Silver Layer – Cleaned Data

The Silver Layer focuses on data cleansing, standardization, and transformation.

Key activities:

- Removing unwanted spaces.
- Handling NULL and missing values.
- Removing duplicate records.
- Standardizing gender and marital status.
- Converting data into appropriate SQL data types.
- Handling invalid dates and inconsistent values.
- Integrating CRM and ERP datasets.

The Silver Layer contains six tables:

Source| Silver Table
CRM| crm_cust_info
CRM| crm_prd_info
CRM| crm_sales_details
ERP| erp_cust_az12
ERP| erp_loc_a101
ERP| erp_px_cat_g1v2

🥇 3. Gold Layer – Business-Ready Data

The Gold Layer contains business-ready analytical views created by integrating the cleaned Silver Layer data.

It follows a Star Schema approach consisting of:

Gold View| Description
gold.dim_customers| Customer details enriched with demographic and location information
gold.dim_products| Product details with category and subcategory information
gold.fact_sales| Sales transactions connected to customer and product dimensions

Note: These Gold objects are implemented as SQL views rather than physical tables.

---

🔄 ETL Process

ETL stands for Extract, Transform, and Load.

"ETL Methods" (docs/ETL_methods.jpeg)

The ETL process follows these stages:

1. Extract: Collect raw sales data from CRM and ERP CSV files.
2. Load: Import the raw data into the Bronze Layer.
3. Transform: Clean, standardize, and integrate data in the Silver Layer.
4. Model: Create analytical views in the Gold Layer.

---

🔁 Data Flow

The project follows a structured data flow from source systems to business-ready analytical views.

"Data Flow" (docs/data_flow.jpeg)

- CRM and ERP provide the source data.
- Bronze stores the raw imported data.
- Silver cleans and transforms the data.
- Gold provides the final analytical data model.

---

📐 Data Modeling – Star Schema

The Gold Layer uses a Star Schema structure to organize business data efficiently.

"Data Model" (docs/data_model.jpeg)

Dimension Views

1. Customer Dimension – gold.dim_customers

Contains:

- Customer ID and customer number.
- First name and last name.
- Country.
- Gender and marital status.
- Birthdate.
- Customer creation date.

2. Product Dimension – gold.dim_products

Contains:

- Product ID and product number.
- Product name.
- Category and subcategory.
- Product cost.
- Product line.
- Start date.

Fact View

Sales Fact – gold.fact_sales

Contains:

- Order number.
- Customer key.
- Product key.
- Order date.
- Shipping date.
- Due date.
- Sales amount.
- Quantity.
- Price.

The fact view connects sales transactions with customer and product information.

---

🎯 Project Requirements

1. Data Engineering – Building the Data Warehouse

Objective:

Develop a modern data warehouse using SQL Server to consolidate sales data and enable analytical reporting.

Specifications:

- Data Sources: Import data from CRM and ERP systems using CSV files.
- Data Quality: Clean and resolve data quality issues before analysis.
- Integration: Combine multiple source systems into a unified data model.
- Scope: Focus on the latest dataset; historization is not required.
- Documentation: Maintain clear documentation of the data model.

2. Business Intelligence – Analytics and Reporting

Objective:

Develop SQL-based analytics to generate meaningful business insights.

The analysis focuses on:

- Customer Behavior
- Product Performance
- Sales Trends

These insights support business understanding and informed decision-making.

For more details, refer to "Project Requirements" (docs/requirements.md).

---

🛠️ Technologies Used

Technology| Purpose
Microsoft SQL Server| Database management
SQL| Data querying and transformation
SQL Server Management Studio (SSMS)| Database development
Git| Version control
GitHub| Project hosting
CSV| Source data
Draw.io| Architecture and data modeling diagrams

---

🧪 Data Quality Testing

Data quality checks are performed to ensure the reliability and consistency of the warehouse data.

Silver Layer Testing

The "quality_checks_silver.sql" script validates:

- NULL and duplicate primary keys.
- Unwanted spaces in string columns.
- Data standardization and consistency.
- Invalid product costs.
- Invalid product date ranges.
- Sales date validation.
- Data consistency between related columns.

Gold Layer Testing

The "quality_checks_gold.sql" script validates:

- Customer key uniqueness.
- Product key uniqueness.
- Fact and dimension relationships.
- Referential integrity.
- Data consistency across Gold views.

---

📚 Project Documentation

Detailed project documentation is available in the "docs/" directory.

Document| Description
ETL_methods.jpeg| ETL process documentation
data_architecture.jpeg| Data warehouse architecture
data_catalog.md| Data catalog and metadata
data_flow.jpeg| Data flow diagram
data_layers.pdf| Medallion architecture layers
data_model.jpeg| Star Schema data model
naming_conventions.md| Database naming standards
requirements.md| Project requirements

---

🚀 Getting Started

Follow these steps to explore and execute the project.

Prerequisites

- Microsoft SQL Server.
- SQL Server Management Studio (SSMS).
- Git.
- Project source datasets.

Step 1: Clone the Repository

git clone https://github.com/Ushapriya06/sql-data-warehouse-project.git

Step 2: Open the Project

Open the cloned repository in your preferred code editor.

Step 3: Configure Source File Paths

Update the CSV file paths in the Bronze loading procedure according to your local system.

Ensure that SQL Server has permission to access the source files.

Step 4: Create Database and Tables

Execute the database initialization and table creation scripts available in your project.

Step 5: Load the Bronze Layer

Execute the Bronze loading procedure:

EXEC bronze.load_bronze;

Step 6: Load the Silver Layer

Execute the Silver loading procedure:

EXEC silver.load_silver;

Step 7: Create Gold Views

Execute the SQL script:

scripts/gold/ddl_gold.sql

This creates the customer, product, and sales analytical views.

Step 8: Run Data Quality Checks

Execute the Silver and Gold quality-check scripts available in the "tests/" directory.

---

📈 Key Learnings

Through this project, I gained practical experience in:

- Data Warehouse concepts.
- Medallion Architecture.
- SQL Server database development.
- ETL pipeline development.
- Data cleansing and transformation.
- CRM and ERP data integration.
- SQL joins and stored procedures.
- Star Schema data modeling.
- Fact and Dimension design.
- SQL views.
- Data quality validation.
- Git and GitHub version control.

---

🙏 Acknowledgements

Special thanks to "Data With Baraa" (https://www.youtube.com/@datawithbaraa) for the educational resources and project guidance that helped me understand modern data warehousing concepts and practical SQL development.

Original learning repository:

"Data With Baraa – SQL Data Warehouse Project" (https://github.com/DataWithBaraa/sql-data-warehouse-project)

---

👩‍💻 About Me

Hi, I'm G Ushapriya, an Engineering graduate from Hyderabad, India, aspiring to build my career as a Data Analyst.

I'm passionate about working with data, uncovering meaningful insights, and solving real-world problems through data analysis.

Currently, I'm focusing on strengthening my skills in:

- SQL
- Python
- Microsoft Excel
- Power BI
- Data Cleaning and Data Transformation
- Exploratory Data Analysis (EDA)
- Data Visualization
- Statistical Analysis

I enjoy working on practical projects and continuously improving my analytical and problem-solving skills.

My goal is to become a skilled Data Analyst and turn data into meaningful business insights.

- GitHub: "Ushapriya06" (https://github.com/Ushapriya06)
- LinkedIn: "Connect with me" (https://www.linkedin.com/in/usha-priya-3830072a9/)

---

⭐ If you find this project useful, feel free to explore the repository and give it a star!

Thank you for visiting my repository! ❤️
