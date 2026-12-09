# 📱 PhonePe Pulse Analysis

An end-to-end data analytics project focused on analyzing India's digital payment ecosystem, transaction trends, user growth, merchant adoption, and regional payment performance using Python, SQL, SQLAlchemy, and Power BI.


## 🎯 Project Overview

This project focuses on analyzing PhonePe Pulse data to understand the growth and patterns of digital payments across India.

The project involves extracting raw JSON data, transforming it into structured tabular formats using Python and Pandas, and loading the processed datasets into SQL database tables using SQLAlchemy.

The analysis covers transaction performance, user registration, merchant growth, and state-wise and district-wise digital payment trends through interactive Power BI dashboards.

The primary goal is to transform raw JSON data into meaningful business insights to understand digital payment adoption and regional performance across India.


## 🎯 Project Objectives

- Extract transaction, user, and merchant data from JSON files.
- Transform nested JSON data into structured tabular formats.
- Perform data cleaning and manipulation using Python and Pandas.
- Establish database connectivity using SQLAlchemy.
- Store transformed datasets in SQL database tables.
- Analyze transaction trends and transaction amounts.
- Evaluate user registration and merchant growth.
- Identify top-performing states and districts.
- Develop interactive Power BI dashboards to generate business insights.


## 📊 Dataset

- **Source:** PhonePe Pulse Public Dataset (GitHub: https://github.com/Phonepe/pulse.git).
- **Data Format:** JSON.
- **Analysis Period:** 2018 – 2026 Q2.
- **Data Processing:** Extracted and transformed into tabular format using Python and Pandas.
- **Database:** SQL.

**Key Features:**
  - State
  - District
  - Year
  - Quarter
  - Transaction Type
  - Transaction Count
  - Transaction Amount
  - Registered Users
  - Registered Merchants


## 🛠️ Tools & Technologies

| Tool | Purpose |
|---|---|
| VS Code | Development environment |
| Python | JSON data extraction and processing |
| Pandas | Data cleaning and transformation |
| JSON | Raw data source |
| SQLAlchemy | Python-to-SQL database connectivity |
| SQL | Data storage and querying |
| Power BI | Interactive dashboard development |
| DAX | KPI calculations and growth analysis |

## 🔍 Methodology

**1. Data Extraction**
- Extracted raw JSON files from the PhonePe Pulse dataset.
- Explored nested JSON structures.
- Retrieved transaction, user, and merchant information.

**2. Data Transformation**
- Converted nested JSON data into structured tabular formats.
- Used Python and Pandas for data manipulation.
- Organized extracted information into analysis-ready datasets.

**3. SQL Database Integration**
- Established database connectivity between Python and SQL using SQLAlchemy.
- Loaded transformed datasets into SQL database tables.
- Organized data for structured storage and further analysis.

**4. PhonePe Pulse Analysis**
- Analyzed transaction counts and transaction amounts.
- Evaluated yearly and quarterly transaction trends.
- Examined user registration and merchant growth.
- Identified top-performing states and districts.
- Compared cumulative totals with yearly additions and growth percentages.

**5. Data Visualization**
- Developed five interactive Power BI dashboard pages.
- Created KPI cards, bar charts, donut charts, tables, and geographical maps.
- Implemented state and district slicers for dynamic analysis.
- Used DAX measures to calculate business metrics and growth percentages.

## 💡 Key Insights

The analysis focuses on identifying insights related to:

- Digital transaction growth and transaction amount across India.
- Distribution of transactions across P2P, Retail, and Utility categories.
- State-wise and district-wise transaction performance.
- Growth in registered users and merchant adoption.
- Top-performing states and districts based on users and merchants.
- Yearly and cumulative growth trends in digital payment activities.

## Screenshots

**Home – Overall Insights:** https://github.com/dheerajkumargandi05-ctrl/PhonePe-Pulse-Analysis/blob/main/Home.png

**Transaction Analysis:** (https://github.com/dheerajkumargandi05-ctrl/PhonePe-Pulse-Analysis/blob/main/Transaction.png)

**User Analysis:** https://github.com/dheerajkumargandi05-ctrl/PhonePe-Pulse-Analysis/blob/main/User.png

**Merchant Analysis:** https://github.com/dheerajkumargandi05-ctrl/PhonePe-Pulse-Analysis/blob/main/Merchant.png

**Info – Detailed Growth Analysis:** https://github.com/dheerajkumargandi05-ctrl/PhonePe-Pulse-Analysis/blob/main/Info.png
