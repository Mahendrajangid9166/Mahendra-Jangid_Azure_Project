# 🚀 Azure Data Factory – Data Engineering Project

![Azure](https://img.shields.io/badge/Microsoft_Azure-Data_Factory-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white)
![GitHub](https://img.shields.io/badge/Version_Control-GitHub-181717?style=for-the-badge&logo=github&logoColor=white)
![Data Engineering](https://img.shields.io/badge/Domain-Data_Engineering-orange?style=for-the-badge)

A hands-on **Azure Data Factory (ADF) Data Engineering Project** focused on building, orchestrating, and managing data pipelines, performing data transformations, and organizing data workflows using Microsoft Azure.

This repository contains Azure Data Factory resources, including pipelines, datasets, data flows, linked services, and integration runtime configurations.

---

## 📌 Project Overview

The objective of this project is to gain practical experience with Azure Data Factory and understand how data engineering workflows are designed and executed in a cloud environment.

The project covers:

- Data ingestion from different sources.
- Pipeline creation and orchestration.
- Data transformation using Mapping Data Flows.
- Data movement between storage systems.
- Working with different datasets and linked services.
- Implementing data processing workflows.
- GitHub integration for version control.
- Managing and publishing Azure Data Factory resources.

---

## 🏗️ Project Architecture

The project follows a modular data engineering workflow.

```text
             DATA SOURCES
                  |
          -------------------
          |        |        |
         API    SQL DB   On-Premises
          |        |        |
          -------------------
                  |
                  ▼
         AZURE DATA FACTORY
                  |
                  ▼
          DATA INGESTION
                  |
                  ▼
          MAPPING DATA FLOWS
                  |
          -------------------
          |        |        |
         Join   Filter   Aggregate
          |        |        |
          |   Derived Columns
          |        |
          -------------------
                  |
                  ▼
           DATA PROCESSING
                  |
                  ▼
             DATA SINK
                  |
                  ▼
          PROCESSED DATA
```

*Architecture represents the overall workflow; actual source and destination connections depend on the configured linked services.*

---

## 🛠️ Technologies & Services

| Technology | Purpose |
|---|---|
| Microsoft Azure | Cloud platform |
| Azure Data Factory | Data integration and orchestration |
| Azure Data Flows | Data transformation |
| Azure Data Lake Storage | Cloud data storage |
| Azure SQL Database | Relational data storage |
| GitHub | Version control |
| Integration Runtime | Data movement and connectivity |
| JSON | ADF resource definitions |

---

## 📂 Repository Structure

```text
Mahendra-Jangid_Azure_Project/
│
├── dataflow/
│   └── Data transformation configurations
│
├── dataset/
│   └── Dataset definitions
│
├── factory/
│   └── Data Factory configuration
│
├── integrationRuntime/
│   └── Integration Runtime configurations
│
├── linkedService/
│   └── Connection configurations
│
├── pipeline/
│   └── Pipeline definitions
│
├── publish_config.json
│
└── README.md
```

---

## ⚙️ Key Implementations

### 1. Data Ingestion

Working with different data ingestion approaches:

- API-based data ingestion.
- SQL database ingestion.
- On-premises data ingestion.
- Moving data into Azure storage.

### 2. Pipeline Orchestration

Creating and managing pipelines to automate data workflows.

Some pipeline resources in the project include:

- API_ingestion
- onprem_ingestion
- Parent Pipeline
- SQLToDatalake
- Silver/SliverLayer
- GoldLayer

### 3. Data Transformation

Using Azure Data Factory Mapping Data Flows to process and transform data.

Transformations explored:

| Transformation | Purpose |
|---|---|
| Select | Select required columns |
| Filter | Filter records based on conditions |
| Derived Column | Create or modify columns |
| Join | Combine multiple datasets |
| Aggregate | Calculate SUM, AVG, COUNT, etc. |
| Window | Perform ranking and analytical calculations |
| Alter Row | Define insert, update, delete and upsert operations |
| Sort | Arrange records |
| Conditional Split | Divide records based on conditions |

### 4. Data Processing Operations

Working with important data engineering operations:

- Data cleaning and filtering.
- Column selection and modification.
- Aggregations and grouping.
- Window functions and ranking.
- Handling insert and update operations.
- Managing data flow sinks.

### 5. GitHub Integration

Integrated Azure Data Factory with GitHub to maintain source control.

Key components:

- GitHub repository connection.
- Collaboration branch (`main`).
- Publishing branch (`adf_publish`).
- Version control of ADF resources.
- Importing existing resources into the repository.

---

## 🚀 Getting Started

### Prerequisites

Before working with this project, make sure you have:

1. An active Microsoft Azure subscription.
2. An Azure Data Factory instance.
3. A GitHub account.
4. Access to the required Azure storage and database resources.
5. Appropriate permissions to configure linked services.

### Setup Instructions

**Step 1: Clone the Repository**

```bash
git clone https://github.com/Mahendrajangid9166/Mahendra-Jangid_Azure_Project.git
```

**Step 2: Open Azure Data Factory**

Navigate to:

https://adf.azure.com/

Open your Azure Data Factory instance.

**Step 3: Configure GitHub Integration**

Go to:

Manage → Git Configuration

Configure:

| Setting | Value |
|---|---|
| Repository Type | GitHub |
| Repository Owner | Mahendrajangid9166 |
| Repository Name | Mahendra-Jangid_Azure_Project |
| Collaboration Branch | main |
| Publish Branch | adf_publish |
| Root Folder | / |

**Step 4: Configure Linked Services**

Configure the required linked services according to your Azure environment.

**Step 5: Validate and Execute**

- Validate pipelines.
- Configure debugging settings.
- Debug data flows.
- Execute pipelines.
- Monitor pipeline execution.

**Step 6: Publish Changes**

After successful validation, publish your changes through Azure Data Factory.

---

## 📚 Concepts Learned

Through this project, I am developing practical knowledge of:

- ETL and ELT concepts.
- Azure Data Factory architecture.
- Data ingestion and pipeline orchestration.
- Mapping Data Flows.
- Source and Sink configurations.
- Dataset and Linked Service management.
- Integration Runtime.
- Aggregation and Window Functions.
- Alter Row and Upsert operations.
- GitHub source control integration.
- Azure Data Engineering workflows.

---

## 🔐 Security & Best Practices

- Avoid storing passwords and secrets directly in source code.
- Use Azure Key Vault for secret management.
- Follow the principle of least privilege.
- Use GitHub branches to manage development changes.
- Validate pipelines before publishing.
- Use parameters to make pipelines reusable.

---

## 🎯 Project Objectives

The primary goal of this project is to strengthen practical skills in cloud-based data engineering and understand how Azure Data Factory can be used to build automated data integration workflows.

This project serves as a practical learning experience for developing skills in data ingestion, transformation, orchestration, and cloud data management.

---

## 👨‍💻 Author

**Mahendra Jangid**

B.Tech – Computer Science & Engineering

Interested in Data Engineering, Big Data, Cloud Computing, and Distributed Data Processing.

**GitHub:** [Mahendrajangid9166](https://github.com/Mahendrajangid9166)

**Project Repository:** [Azure Data Factory Project](https://github.com/Mahendrajangid9166/Mahendra-Jangid_Azure_Project)

---

⭐ If you find this project useful, consider giving the repository a star!

---
