# Tharwat Farag | Data Engineer

<p align="center">
  <strong>Data Engineering • SQL & Database Engineering • Modern Data Platforms</strong>
</p>

<p align="center">
  Microsoft Certified: DP-700 • DP-600 • DP-800 • DP-900
</p>

<p align="center">
  Building Reliable Data Pipelines, Quality Data Platforms, and Analytics-Ready Datasets
</p>

<p align="center">
  <a href="https://learn.microsoft.com/api/credentials/share/en-us/TharwatFarag-3502/D3D26BEF79BD7428?sharingId=D49385F06DD6DF6F">
    <img src="https://img.shields.io/badge/DP--700-Fabric_Data_Engineer-0078D4?style=for-the-badge&logo=microsoft&logoColor=white" alt="DP-700"/>
  </a>
  <a href="https://learn.microsoft.com/api/credentials/share/en-us/TharwatFarag-8189/99E761347FF421FC?sharingId=7133F8B6DECF797C">
    <img src="https://img.shields.io/badge/DP--600-Fabric_Analytics_Engineer-5C2D91?style=for-the-badge&logo=microsoft&logoColor=white" alt="DP-600"/>
  </a>
  <a href="https://learn.microsoft.com/api/credentials/share/en-us/TharwatFarag-8189/D62027E6DB724E80?sharingId=7133F8B6DECF797C">
    <img src="https://img.shields.io/badge/DP--800-SQL_AI_Developer-107C10?style=for-the-badge&logo=microsoft&logoColor=white" alt="DP-800"/>
  </a>
  <a href="https://learn.microsoft.com/api/credentials/share/en-us/TharwatFarag-8189/28425FC1CDA1EB98?sharingId=7133F8B6DECF797C">
    <img src="https://img.shields.io/badge/DP--900-Azure_Data_Fundamentals-0089D6?style=for-the-badge&logo=microsoft&logoColor=white" alt="DP-900"/>
  </a>
</p>

---

## 👨‍💻 About Me

I'm a **Data Engineer with a professional background in SQL, database administration, technical leadership, and production support**, complemented by hands-on Data Engineering projects and Microsoft certifications.

My background combines practical experience supporting real-world software platforms with the technical skills needed to build reliable data pipelines, transform raw data, validate data quality, and prepare analytics-ready datasets.

Previously, I worked in technical leadership and database-related roles supporting Learning Management Systems and EdTech platforms serving **130,000+ active users**. My responsibilities included troubleshooting technical and database issues, supporting clients after delivery, following problems through resolution, and coordinating with technical teams to maintain reliable systems.

I completed the **Digilians Data Engineering Program** at the Egyptian Military Academy in collaboration with the **Ministry of Communications and Information Technology (MCIT)**, developing practical skills in ETL/ELT, Microsoft Fabric, data modeling, data quality, and data warehousing.

I'm particularly interested in applying Data Engineering to real business problems, including retail data platforms, product and sales analytics, and scalable data integration.

**My approach:** Understand the business problem, build reliable data processes, validate the results, and deliver datasets that can support informed decisions.

---

## 🎯 Core Expertise

- End-to-End ETL/ELT Pipeline Development
- SQL Development, Database Administration & Troubleshooting
- Data Cleaning, Transformation & Validation
- Data Quality Testing and Business Rules
- Data Modeling & Star Schema Design
- Data Warehouse and Lakehouse Architecture
- Medallion Architecture: Bronze → Silver → Gold
- Microsoft Fabric & Delta Lake
- Python, Pandas, PySpark & Spark SQL
- SQL Server Integration Services (SSIS)
- Apache Airflow Workflow Orchestration
- PostgreSQL & SQL Server
- Docker-Based Data Engineering Environments
- Production Issue Resolution & Technical Support
- Client Follow-Up and Cross-Team Coordination

---

## 🛠️ Tech Stack

<p align="center">
  <img src="https://skillicons.dev/icons?i=python,mysql,postgres,git,github,linux,docker,azure,vscode&theme=dark" alt="Technology stack"/>
</p>

<p align="center">
  <strong>Languages:</strong> Python, SQL
  <br/>
  <strong>Data Engineering:</strong> Microsoft Fabric, Apache Spark, PySpark, Delta Lake, Apache Airflow, SSIS
  <br/>
  <strong>Databases:</strong> SQL Server, PostgreSQL, MySQL, SQLite
  <br/>
  <strong>Big Data:</strong> Hadoop, Hive
  <br/>
  <strong>Tools:</strong> Docker, Git, GitHub, pytest
  <br/>
  <strong>Cloud & Analytics:</strong> Azure, Power BI
</p>

---

## 🚀 Featured Projects

### 1. OpsPulse — Retail & Distribution Business Operations Intelligence Platform

**Technologies:** Python, PostgreSQL, Apache Airflow, FastAPI, SQLAlchemy, Next.js, TypeScript, Tailwind CSS, Docker, Neon, Vercel

An end-to-end business operations intelligence platform that integrates retail and distribution data across sales, inventory, procurement, goods receipts, suppliers, warehouses, and operating expenses.

- Designed a Medallion data architecture: Raw → Bronze → Silver → Gold.
- Built Python-based ingestion and transformation workflows to prepare reliable analytical data.
- Orchestrated the pipeline with Apache Airflow, including a DAG containing 30 tasks.
- Implemented data quality checks and automated validation across the pipeline.
- Designed a PostgreSQL dimensional warehouse with 8 dimensions, 2 bridge tables, and 5 fact tables.
- Developed 12 analytical API endpoints using FastAPI.
- Built a Next.js and TypeScript dashboard with 9 operational views.
- Added automated tests and documented 129 passing tests in the project README.
- Deployed the frontend and API, with a cloud PostgreSQL database.

🔗 **[View OpsPulse on GitHub](https://github.com/tharwat-farag/OpsPulse)**  
🌐 **[Live Dashboard](https://opspulse-frontend-seven.vercel.app)**  
📘 **[API Documentation](https://ops-pulse-lake.vercel.app/docs)**

---

### 2. StreamSight — Real-Time Streaming & Cloud Observability Platform

**Technologies:** Apache Kafka, Apache Flink, Python, ClickHouse, MinIO, Apache Iceberg, Apache Airflow, FastAPI, Next.js, TypeScript, Docker, Vercel

An end-to-end streaming data engineering and observability platform designed to ingest, process, store, and explore application telemetry across logs, metrics, and distributed traces.

- Built an event-driven ingestion pipeline using Apache Kafka and Python.
- Implemented stream processing with Apache Flink to transform and prepare telemetry events.
- Stored and queried observability data in ClickHouse, with MinIO and Apache Iceberg supporting the lakehouse storage layer.
- Integrated Apache Airflow for workflow orchestration and pipeline operations.
- Developed a FastAPI data-serving layer with endpoints for overview analytics, logs, metrics, traces, services, data quality, and pipeline health.
- Built a Next.js and TypeScript observability dashboard with dedicated views for Metrics Explorer, Logs Explorer, Distributed Tracing, Services Monitoring, Pipeline Health, and Data Quality.
- Added reliability and data-quality safeguards, including duplicate visibility, regression tests, and accurate handling of sparse time-series gaps.
- Deployed the public dashboard and API on Vercel. The public deployment currently uses a read-only static demo snapshot; the live streaming infrastructure runs in the local Docker environment.

🔗 **[View StreamSight on GitHub](https://github.com/tharwat-farag/StreamSight)**  
🌐 **[Live Dashboard Demo](https://stream-sight.vercel.app)**  
📘 **[API Documentation](https://streamsight-api-sooty.vercel.app/docs)**

---

### 3. B.Laban Retail Customer & Sales Analytics Platform

**Technologies:** PySpark, Microsoft Fabric, Delta Lake, SQL, pytest

An end-to-end retail data project demonstrating how raw transaction data can be transformed into structured, analytics-ready datasets.

- Implemented a **Bronze → Silver → Gold Medallion Architecture**.
- Processed a 7,000-row transactional dataset containing 28 columns.
- Implemented data cleaning, standardization, anomaly flagging, and business-rule validation.
- Identified 48 invalid transactions while preserving source-data traceability.
- Produced Gold datasets for branch, product, channel, customer, and daily sales analytics.
- Added automated data and business-rule validation using pytest.
- Documented 8 passing automated tests in the project results.

🔗 **[View B.Laban Retail Analytics on GitHub](https://github.com/tharwat-farag/BLaban-Retail-Analytics)**

---

### 4. RetailFlow — Supply Chain & Inventory Data Engineering

**Technologies:** Python, PostgreSQL, Docker, SQL, ETL, Data Quality Testing

A hands-on Data Engineering portfolio project designed around retail supply chain and inventory analytics.

- Built a structured pipeline for processing raw data through Bronze and Silver layers.
- Designed a PostgreSQL analytical warehouse with dimensional tables and inventory-related fact tables.
- Developed data ingestion, transformation, validation, and warehouse-loading components.
- Implemented data quality checks and a quarantine approach for invalid records.
- Designed repeatable ingestion and transactional upsert workflows.
- Used Docker Compose to support a reproducible local development environment.
- Added automated tests to validate pipeline behavior and data quality.

🔗 **[View RetailFlow on GitHub](https://github.com/tharwat-farag/retailflow-data-engineering)**

---

### 5. SQL Server Data Warehouse & SSIS ETL Pipeline

**Technologies:** SQL Server, SSIS, Star Schema, SSAS, SSRS

- Designed a dimensional data warehouse using Star Schema principles.
- Developed ETL workflows using SQL Server Integration Services.
- Implemented Slowly Changing Dimensions (SCD) Type 1 and Type 2.
- Integrated the warehouse design with SSAS and SSRS reporting components.

🔗 **[View SSIS Data Warehouse Project](https://github.com/tharwat-farag/ssis-data-warehouse-etl-pipeline)**

---

### 6. Apache Airflow ETL Pipeline

**Technologies:** Apache Airflow, Python, Docker, Astronomer

- Built automated ETL workflows with scheduled execution.
- Structured pipeline tasks for repeatable data processing.
- Used Dockerized deployment for the development environment.
- Explored workflow orchestration, monitoring, and dependency management.

🔗 **[View Airflow ETL Pipeline](https://github.com/tharwat-farag/airflow-etl-pipeline)**

---

## 🏅 Microsoft Certifications

- **Microsoft Certified: Fabric Data Engineer Associate (DP-700)**  
  [View Credential](https://learn.microsoft.com/api/credentials/share/en-us/TharwatFarag-3502/D3D26BEF79BD7428?sharingId=D49385F06DD6DF6F)

- **Microsoft Certified: Fabric Analytics Engineer Associate (DP-600)**  
  [View Credential](https://learn.microsoft.com/api/credentials/share/en-us/TharwatFarag-8189/99E761347FF421FC?sharingId=7133F8B6DECF797C)

- **Microsoft Certified: SQL AI Developer Associate (DP-800)**  
  [View Credential](https://learn.microsoft.com/api/credentials/share/en-us/TharwatFarag-8189/D62027E6DB724E80?sharingId=7133F8B6DECF797C)

- **Microsoft Certified: Azure Data Fundamentals (DP-900)**  
  [View Credential](https://learn.microsoft.com/api/credentials/share/en-us/TharwatFarag-8189/28425FC1CDA1EB98?sharingId=7133F8B6DECF797C)

---

## 🎓 Education & Professional Development

**Digilians Data Engineering Program**  
Egyptian Military Academy in collaboration with the Ministry of Communications and Information Technology (MCIT)

Focused on developing practical skills in data engineering, Python, SQL, data transformation, ETL/ELT, data warehousing, and modern data platforms.

**Professional Background:** Technical Leadership, SQL & Database Administration, Software Platform Support, Client Follow-Up, and Production Troubleshooting.

---

## 📌 Current Focus

- Building reliable and testable ETL/ELT pipelines
- Microsoft Fabric and modern data platform architecture
- Data quality, validation, and pipeline observability
- Event streaming, real-time processing, and cloud observability platforms
- Dimensional modeling and analytical data warehouses
- Retail data engineering and business-ready datasets
- Scalable and maintainable data processing workflows

---

## 🤝 Let's Connect

I'm open to discussing Data Engineering opportunities, SQL and database engineering, modern data platforms, and projects where reliable data processing can support business operations and decision-making.

<p align="center">
  <a href="https://www.linkedin.com/in/tharwat-farag">
    <img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/>
  </a>
  <a href="mailto:tharwatbadreldin@gmail.com">
    <img src="https://img.shields.io/badge/Gmail-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/>
  </a>
  <a href="https://github.com/tharwat-farag">
    <img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"/>
  </a>
</p>

<p align="center">
  <em>Turning raw data into reliable, structured, and business-ready datasets.</em>
</p>
