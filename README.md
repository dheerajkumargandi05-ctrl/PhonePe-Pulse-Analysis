📱 PhonePe Pulse Analysis

An end-to-end data analytics project focused on analyzing India's digital payment ecosystem using PhonePe Pulse data. The project involves JSON data extraction, data transformation, SQL database integration using SQLAlchemy, and interactive Power BI dashboards to uncover transaction trends, user growth, merchant adoption, and regional payment insights.

🎯 Project Overview

This project focuses on exploring India's digital payment landscape through the PhonePe Pulse dataset.

The project starts with extracting raw JSON data and transforming it into structured tabular formats using Python and Pandas. The processed datasets are then loaded into SQL database tables using SQLAlchemy for structured data storage and management.

Finally, Power BI is used to develop interactive dashboards that provide insights into digital transactions, registered users, merchant growth, and state-wise and district-wise performance across India.

The primary goal is to transform raw JSON data into meaningful business insights and understand the growth and distribution of digital payments across different regions of India.

🎯 Project Objectives

Extract transaction, user, and merchant data from JSON files.

Transform nested JSON data into structured tabular formats.

Perform data processing and manipulation using Python and Pandas.

Establish database connectivity using SQLAlchemy.

Store transformed datasets in SQL database tables.

Analyze transaction trends and digital payment growth.

Evaluate state-wise and district-wise user and merchant distribution.

Develop interactive Power BI dashboards for business analysis.

Identify regional digital payment patterns and growth opportunities.

📊 Dataset

Source: PhonePe Pulse Public Dataset (JSON files).

Data Format: JSON.

Data Processing: Extracted and transformed into tabular datasets using Python and Pandas.

Database: SQL.

Analysis Period: 2018 – 2026 Q2.

Key Features:

State

District

Year

Quarter

Transaction Type

Transaction Count

Transaction Amount

Registered Users

Registered Merchants

🛠️ Tools & Technologies

Tool

Purpose

VS Code

Development environment

Python

JSON extraction and data processing

Pandas

Data cleaning and transformation

JSON

Raw data extraction source

SQLAlchemy

Python-to-SQL database connectivity

SQL

Data storage and querying

Microsoft Power BI

Interactive dashboard development

DAX

Measures, KPIs, and growth calculations

Data Modeling

Relationships and filter management

🔍 Methodology

1. JSON Data Extraction

Extracted raw JSON files from the PhonePe Pulse dataset.

Explored the nested JSON structure.

Retrieved transaction, user, and merchant information.

2. Data Transformation

Converted nested JSON data into structured tabular formats.

Used Python and Pandas for data manipulation.

Organized the extracted information into analysis-ready datasets.

3. SQL Database Integration

Established database connectivity between Python and SQL using SQLAlchemy.

Loaded the transformed datasets into SQL database tables.

Organized data for structured storage and further analysis.

4. Data Analysis

Analyzed transaction counts and transaction amounts.

Evaluated yearly and quarterly transaction trends.

Examined user registration and merchant growth.

Identified top-performing states and districts.

Compared cumulative totals with yearly additions.

5. Power BI Dashboard Development

Connected structured data for dashboard development.

Created DAX measures and calculated KPIs.

Developed interactive charts, tables, and geographical maps.

Implemented state and district slicers.

Designed five interactive dashboard pages for detailed analysis.

📊 Dashboard Pages

1. Home – Overall Insights

Analyzed 50.71M registered merchants and 711.65M registered users.

Tracked 38.66 billion transactions.

Monitored total transaction amount of approximately ₹45.496 trillion.

Evaluated average transaction amount of ₹1.177K.

Visualized yearly growth trends and state-wise performance.

Implemented interactive geographical maps and filters.

2. Transaction Analysis

Analyzed transaction counts and transaction amounts across different years.

Compared P2P, Retail, and Utility transaction categories.

Identified the top 10 states and districts by transaction volume.

Evaluated state-wise transaction performance.

Explored yearly transaction trends.

3. User Analysis

Analyzed registered user growth, reaching approximately 711.65M.

Evaluated state-wise and district-wise user distribution.

Identified the top 10 states and districts based on registered users.

Explored regional digital payment adoption patterns.

4. Merchant Analysis

Analyzed registered merchant growth, reaching approximately 50.71M.

Compared yearly merchant registration trends.

Identified the top 10 states and districts based on registered merchants.

Evaluated regional merchant adoption patterns.

5. Info – Detailed Growth Analysis

Analyzed yearly and cumulative merchant registration.

Evaluated yearly and cumulative user registration.

Examined transaction counts and transaction amounts.

Calculated yearly additions and growth percentages.

Compared historical performance across different years.

Displayed average merchant, user, and transaction growth indicators.

💡 Key Insights

The dashboard highlights the following findings:

Digital Payment Activity: Approximately 38.66 billion transactions were recorded, with a total transaction amount of ₹45.496 trillion.

User Adoption: Registered users reached approximately 711.65M.

Merchant Adoption: Registered merchants reached approximately 50.71M.

Transaction Categories: Retail contributed approximately 63.86% of total transactions, followed by P2P at 30.75% and Utility at 5.39%.

Regional Performance: State-wise and district-wise comparisons highlight differences in transaction activity, user adoption, and merchant registrations.

Growth Trends: Yearly and cumulative comparisons provide insights into the development of India's digital payment ecosystem.

📈 Business Recommendations

Based on the analysis, potential business recommendations include:

Focus on regions with lower digital payment adoption to expand service reach.

Strengthen merchant onboarding in regions with growth opportunities.

Analyze transaction behavior to understand customer payment preferences.

Identify high-performing districts for targeted business expansion.

Monitor yearly user and merchant growth to evaluate market penetration.

Use regional transaction trends to support data-driven business strategies.

📅 Dataset Coverage & Notes

Analysis Period: 2018 – 2026 Q2.

The dataset contains cumulative year-end totals along with yearly additions.

2018 is considered the baseline year; therefore, yearly additions and growth percentages are zero.

The analysis includes data up to the second quarter of 2026.
