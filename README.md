# Manufacturing-Data-Pipeline-Quality-Analytics


🏭 Manufacturing Data Pipeline & Quality Analytics

End-to-End Data Engineering Project | Databricks | PySpark | Lakeflow Spark Declarative Pipelines

📌 Project Overview

This project turns raw manufacturing CSV files into validated tables and an AI/BI dashboard. It follows the Medallion Architecture (Bronze, Silver, Gold) to analyze production output, machine performance, product quality and downtime.

🎯 Objectives
Ingest CSV files incrementally with Auto Loader.
Clean, type-cast and validate every dataset.
Separate rejected records and store the reason for rejection.
Build business-ready Gold tables.
Visualize the results in a three-page dashboard.
🛠️ Technology Stack
Technology	Purpose
Databricks (Free Edition)	Data engineering platform
PySpark	Data transformation
Lakeflow Spark Declarative Pipelines	Pipeline development
Auto Loader	Incremental CSV ingestion
Unity Catalog	Tables and volume storage
Databricks AI/BI Dashboards	Visualization
🏗️ Data Architecture
🥇 Gold: business
🥈 Silver: clean
🥉 Bronze: raw
CSV files Unity Catalog Volume
bronze_machines
bronze_production
bronze_quality_inspections
bronze_machine_downtime
silver_machines
silver_production
silver_quality_inspections
silver_machine_downtime
gold_daily_production
gold_machine_performance
gold_quality_analysis
gold_downtime_analysis
AI/BI Dashboard

Each Silver dataset is first checked in a _validated view, which splits into the clean table shown above and a _rejected table.

Databricks pipeline graph

Pipeline graph

📥 Source Data
File	Content
machines.csv	Machine master data: factory, production line, type, capacity
production.csv	Production runs: product, shift, minutes, units
quality_inspections.csv	Inspected, good and defective units, defect type
machine_downtime.csv	Downtime period, reason, maintenance flag
⚙️ Data Engineering Workflow

The pipeline creates 20 tables: 4 Bronze, 12 Silver and 4 Gold.

🥉 1. Bronze Layer: Raw Data Ingestion

Four streaming tables (bronze_machines, bronze_production, bronze_quality_inspections, bronze_machine_downtime) load the CSV files with all source columns read as strings. Each row gets ingestion_timestamp and source_file_name.

🥈 2. Silver Layer: Data Cleaning & Validation

Each dataset produces three materialized views:

silver_<name>_validated: all records, with record_status and validation_reason.
silver_<name>: valid records only.
silver_<name>_rejected: failed records, with rejected_timestamp.

Cleaning includes trimming spaces, standardizing capitalization, converting data types and turning maintenance flags into true/false.

Dataset	Main validation rules
Machines	Required IDs and name, valid installation date, non-negative capacity
Production	Required IDs, valid date and timestamps, end after start, non-negative units and minutes
Quality	Inspected units above 0, defective not above inspected, good + defective = inspected
Downtime	Required IDs, end after start, non-negative minutes, valid maintenance flag

Every dataset also checks for duplicate IDs. All records sharing a duplicated ID are rejected, so no copy is chosen arbitrarily.

🥇 3. Gold Layer: Business Analytics
Table	Purpose
gold_daily_production	Output by date, factory and product
gold_machine_performance	Output, run time and downtime by machine
gold_quality_analysis	Defects by product, defect type and inspection result
gold_downtime_analysis	Downtime by machine, reason and maintenance flag

Key formulas

Output vs Ideal % = units produced / ideal units × 100
Defect Rate % = defective units / inspected units × 100
📈 Dashboard

Global filters cover production date, factory, product category, machine, production line, defect type and downtime reason.

1. Production Overview

Production Overview

2. Machine Performance

Machine Performance

3. Quality & Downtime Analysis

Quality and Downtime

💡 Key Results
Metric	Value
Units produced	629.93K
Ideal units	716.03K
Output vs ideal	87.98%
Machines	12
Run minutes	431.93K
Downtime minutes	18.1K
Defective units	18.57K
Defect rate	2.95%
🗂️ Databricks Catalog Structure
Item	Name
Catalog	manufacturing
Table schema	manufacturing_schema
Volume	landing (in the default schema)

Tables (20)

Bronze (4): bronze_machines, bronze_production, bronze_quality_inspections, bronze_machine_downtime
Silver clean (4): silver_machines, silver_production, silver_quality_inspections, silver_machine_downtime
Silver validated (4): silver_machines_validated, silver_production_validated, silver_quality_inspections_validated, silver_machine_downtime_validated
Silver rejected (4): silver_machines_rejected, silver_production_rejected, silver_quality_inspections_rejected, silver_machine_downtime_rejected
Gold (4): gold_daily_production, gold_machine_performance, gold_quality_analysis, gold_downtime_analysis

Databricks Catalog Structure

📂 Project Structure
Manufacturing_Analytics_ETL_SDP/
├── DASHBOARD/
│   ├── dashboard_1.png
│   ├── dashboard_2.png
│   └── dashboard_3.png
├── Data/
│   ├── machines.csv
│   ├── production.csv
│   ├── quality_inspections.csv
│   └── machine_downtime.csv
├── transformations/
│   ├── Bronze_manufacturing_sdp.py
│   ├── Silver_manufacturing_sdp.py
│   ├── gold_daily_production.py
│   ├── gold_machine_performanc.py
│   ├── gold_quality_analysis.py
│   └── gold_downtime_analysis.py
├── Images/
│   ├── Medallion_View_png.png
│   └── catalog_structure_png_png.png
├── Manufacturing_validation.py
└── README.md
🚀 How to Run
Create the catalog manufacturing, the schema manufacturing_schema and the volume manufacturing.default.landing.
Upload the four CSV files to the volume.
Create a Lakeflow pipeline with manufacturing.manufacturing_schema as its target.
Add the files in transformations/ as the pipeline source and run it.
Run Manufacturing_validation.py separately to profile the source files and count Bronze rows.
Build or connect the dashboard using the Gold tables.
🔮 Future Enhancements
Reconcile Bronze, clean and rejected record counts.
Add pipeline expectations for data quality monitoring.
Calculate OEE (availability × performance × quality).
Schedule pipeline runs and add failure alerts.
👨‍💻 Author

Sathish Addala, aspiring Data Engineer

GitHub | LinkedIn
