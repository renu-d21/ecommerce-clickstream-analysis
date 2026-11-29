# 🛒 E-Commerce Clickstream Analysis

An end-to-end data engineering project to analyse customer shopping behaviour across multiple e-commerce platforms using batch processing and simulated real-time data streaming.

## 📌 Project Overview

This project focuses on understanding how customers interact with e-commerce platforms, from browsing products to completing purchases. It aims to identify shopping patterns, user engagement, conversion trends and revenue insights through data analysis.

The project uses historical e-commerce session data, which will be streamed through **Apache Kafka** to simulate real-time data ingestion. **Apache Spark** will handle data processing and transformations, while **Delta Lake** will be used for reliable data storage and analytics.

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| Apache Kafka | Real-time data streaming |
| Python & PySpark | Data processing and transformation |
| Apache Airflow | Workflow orchestration and scheduling |
| Databricks & Delta Lake | Data processing and storage |
| Streamlit | Interactive analytics dashboard |
| Git & GitHub | Version control and collaboration |

## 🔄 Project Architecture

Historical Session Data → Kafka Producer → Kafka Broker → Spark Structured Streaming → Delta Lake → Analytics Dashboard

⚙️ **Apache Airflow** will coordinate pipeline tasks, manage execution workflows and support data quality checks.

## 📂 Repository Structure

ecommerce-clickstream-analysis/
│
├── data/           # Dataset details and documentation
├── kafka/          # Kafka producer and streaming code
├── spark/          # Data processing and transformations
├── airflow/        # Airflow DAGs and workflows
├── dashboard/      # Interactive dashboard
├── docs/           # Project documentation
│
└── README.md

## 🎯 Project Objectives

- Analyse customer shopping and browsing behaviour.
- Understand conversion rates and shopping patterns.
- Build a simulated real-time data streaming pipeline.
- Process and store data using scalable data engineering tools.
- Create an interactive dashboard to present useful insights.
- Automate pipeline workflows using Apache Airflow.

  
