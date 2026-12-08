# Data Warehouse and Analytics Project

[![SQL Server](https://img.shields.io/badge/SQL_Server-CC2927?style=for-the-badge&logo=microsoftsqlserver&logoColor=white)](#)
[![T-SQL](https://img.shields.io/badge/T--SQL-4479A1?style=for-the-badge)](#)
[![Medallion](https://img.shields.io/badge/Architecture-Medallion-F5B301?style=for-the-badge)](#)
[![License](https://img.shields.io/badge/License-MIT-2EA043?style=for-the-badge)](LICENSE)

A modern data warehouse built in **SQL Server** that consolidates raw sales data from two source systems, a **CRM** and an **ERP**, into one clean, analytics-ready star schema using the **Medallion Architecture** (Bronze → Silver → Gold).

⭐ If you find this project useful, consider starring the repository.

---

## 📂 Repository Structure

```
sql-data-warehouse-project/
├── datasets/               source CSV files
│   ├── source_crm/         files from the CRM system
│   └── source_erp/         files from the ERP system
├── docs/                   documentation and diagrams
│   ├── data_architecture.jpeg
│   ├── data_layers.pdf
│   ├── ETL_methods.jpeg
│   ├── data_flow.jpeg
│   ├── data_integration.jpeg
│   ├── data_model.jpeg     star schema
│   ├── data_catalog.md     gold layer column-level documentation
│   ├── naming_conventions.md
│   └── requirements.md
├── scripts/
│   ├── init_database.sql   creates the database and schemas (run first)
│   ├── bronze/
│   │   ├── ddl_bronze.sql
│   │   └── proc_load_bronze.sql
│   ├── silver/
│   │   ├── ddl_silver.sql
│   │   └── proc_load_silver.sql
│   └── gold/
│       └── ddl_gold.sql
├── tests/
│   ├── quality_checks_silver.sql
│   └── quality_checks_gold.sql
├── .gitignore
├── LICENSE
└── README.md
```

---

## 🏗️ Data Architecture

The project follows the **Medallion Architecture**:

![Data Architecture](docs/data_architecture.jpeg)

| Layer | Purpose | Load Method |
|:--|:--|:--|
| **Bronze** | Raw data stored as-is from the source CSV files | `BULK INSERT` (truncate and load) |
| **Silver** | Cleansed, standardized and normalized data | Stored procedure (truncate and insert) |
| **Gold** | Business-ready star schema for reporting and analytics | Views |

Layer details: [docs/data_layers.pdf](docs/data_layers.pdf)

---

## 📖 Project Overview

1. **Architecture:** designed a three-layer data warehouse.
2. **ETL pipelines:** extracted, transformed and loaded data from the CRM and ERP sources through every layer.
3. **Data modeling:** built fact and dimension tables in a star schema.
4. **Analytics:** wrote SQL queries to answer business questions.

### ETL Methods

![ETL Methods](docs/ETL_methods.jpeg)

### Data Flow

![Data Flow](docs/data_flow.jpeg)

### Data Integration

![Data Integration](docs/data_integration.jpeg)

---

## 🚀 Project Requirements

### Data Engineering: Building the Data Warehouse

**Objective:** Develop a modern data warehouse in SQL Server to consolidate sales data and support analytical reporting and decision-making.

- **Data Sources:** two systems (ERP and CRM), provided as CSV files
- **Data Quality:** cleanse and resolve data quality issues before analysis
- **Integration:** combine both sources into a single, user-friendly data model
- **Scope:** latest dataset only; no historization required
- **Documentation:** clear documentation of the data model for business and analytics teams

### Data Analysis: BI, Analytics and Reporting

**Objective:** Develop SQL-based analytics to deliver insights into:

- **Customer behavior**
- **Product performance**
- **Sales trends**

Full details: [docs/requirements.md](docs/requirements.md)

---

## 🧹 Data Cleansing Highlights (Silver Layer)

- Removed duplicate records using `ROW_NUMBER()`
- Trimmed unwanted spaces in string columns
- Standardized coded values (e.g. gender `M/F` → `Male/Female`, marital status, country codes)
- Handled `NULL` and invalid values, and derived missing columns
- Fixed invalid dates and converted integer dates to `DATE`
- Recalculated sales, price and quantity where values were inconsistent
- Derived end dates for product history using `LEAD()`

---

## ⭐ Gold Layer: Star Schema

![Data Model](docs/data_model.jpeg)

| Object | Type | Description |
|:--|:--|:--|
| `gold.dim_customers` | Dimension | Customer details merged from CRM and ERP |
| `gold.dim_products` | Dimension | Product details with category information |
| `gold.fact_sales` | Fact | Sales transactions linked to both dimensions via surrogate keys |

Column definitions: [docs/data_catalog.md](docs/data_catalog.md)
Naming rules: [docs/naming_conventions.md](docs/naming_conventions.md)

---

## ✅ Data Quality Checks

Located in `tests/`:

- `quality_checks_silver.sql`: duplicates, nulls, unwanted spaces, invalid dates, standardization and consistency
- `quality_checks_gold.sql`: surrogate key uniqueness and referential integrity between the fact and dimension tables

---

## ⚙️ Getting Started

### Prerequisites

- SQL Server (Express or Developer edition)
- SQL Server Management Studio (SSMS) or Azure Data Studio
- Git

### Setup

1. Clone the repository:
   ```bash
   git clone https://github.com/Ushapriya06/sql-data-warehouse-project.git
   ```
2. Update the CSV file paths in `scripts/bronze/proc_load_bronze.sql` to point to your local `datasets` folder.
3. Run the scripts **in this order**:

```sql
-- 1. Create database and schemas
scripts/init_database.sql

-- 2. Bronze layer
scripts/bronze/ddl_bronze.sql
scripts/bronze/proc_load_bronze.sql
EXEC bronze.load_bronze;

-- 3. Silver layer
scripts/silver/ddl_silver.sql
scripts/silver/proc_load_silver.sql
EXEC silver.load_silver;

-- 4. Gold layer
scripts/gold/ddl_gold.sql

-- 5. Validate
tests/quality_checks_silver.sql
tests/quality_checks_gold.sql
```

---

<details>
<summary><b>📋 Script Reference</b>: what each file does</summary>

| Layer | File | Purpose |
|:--|:--|:--|
| Setup | `init_database.sql` | Creates the `DataWarehouse` database and `bronze`, `silver`, `gold` schemas |
| Bronze | `ddl_bronze.sql` | Creates raw tables for the source files |
| Bronze | `proc_load_bronze.sql` | Stored procedure that bulk loads CSVs and logs load duration |
| Silver | `ddl_silver.sql` | Creates cleansed tables with audit column `dwh_create_date` |
| Silver | `proc_load_silver.sql` | Stored procedure that transforms and loads data from bronze |
| Gold | `ddl_gold.sql` | Creates dimension and fact views |
| Tests | `quality_checks_silver.sql` | Silver layer validation queries |
| Tests | `quality_checks_gold.sql` | Gold layer validation queries |

</details>

---

## 📊 Sample Analytics

```sql
-- Top 5 products by revenue
SELECT TOP 5
    p.product_name,
    SUM(f.sales_amount) AS total_revenue
FROM gold.fact_sales f
LEFT JOIN gold.dim_products p ON p.product_key = f.product_key
GROUP BY p.product_name
ORDER BY total_revenue DESC;

-- Monthly sales trend
SELECT
    YEAR(order_date)  AS order_year,
    MONTH(order_date) AS order_month,
    SUM(sales_amount) AS total_sales,
    COUNT(DISTINCT customer_key) AS total_customers
FROM gold.fact_sales
WHERE order_date IS NOT NULL
GROUP BY YEAR(order_date), MONTH(order_date)
ORDER BY order_year, order_month;
```

---

## 💡 Skills Demonstrated

- Data warehousing and Medallion Architecture
- ETL pipeline design with T-SQL stored procedures
- Data cleansing, standardization and integration
- Dimensional modeling (star schema, surrogate keys)
- Data quality testing
- Technical documentation (data catalog, naming conventions, architecture diagrams)

---

## 🔮 Future Improvements

- Incremental loading instead of full refresh
- Orchestration with Airflow or SQL Server Agent
- BI dashboard in Power BI or Tableau on top of the gold layer
- Automated CI checks for data quality tests

---

## 🌟 About Me

Hi, I'm **G Ushapriya** 👋, an Engineering graduate from **Hyderabad, India**, aspiring to become a **Data Analyst**.

I'm passionate about data analysis, uncovering meaningful insights, and solving real problems with data. This project is part of my journey to turn raw data into clean, reliable, decision-ready information.

### 🛠️ Skills I'm Building

| Area | Focus |
|:--|:--|
| **Databases** | SQL, data warehousing, ETL |
| **Programming** | Python |
| **Analysis** | Exploratory Data Analysis, Statistical Analysis |
| **Data Prep** | Data Cleaning and Transformation |
| **Tools & Visualization** | Microsoft Excel, Power BI, Data Visualization |

### 🎯 My Goal

To build a career as a Data Analyst and turn raw data into meaningful business insights.

### 📫 Connect With Me

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/g-ushapriya-3830072a9/)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Ushapriya06)
[![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:<ushapriya006@gmail.com>)

---

## 🛡️ License

This project is licensed under the [MIT License](LICENSE).
