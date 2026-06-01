# Databricks Lakeflow Designer – End-to-End ETL Pipeline

## Introduction

Databricks Lakeflow Designer is a visual data engineering platform that enables teams to build, orchestrate, and monitor data pipelines using a low-code, drag-and-drop interface. It simplifies the development of ETL/ELT workflows while leveraging the scalability and performance of the Databricks Data Intelligence Platform.

By combining data ingestion, transformation, orchestration, analytics, and AI capabilities into a unified experience, Lakeflow Designer helps organizations accelerate data delivery and reduce development complexity.

---

## Project Overview

This Proof of Concept (POC) demonstrates an end-to-end data pipeline built using Databricks Lakeflow Designer.

The pipeline integrates data from multiple sources, enriches and transforms the data through a series of joins and aggregations, performs sentiment analysis on customer reviews, and loads curated datasets into target tables for reporting and analytics.

### Key Capabilities Demonstrated

* Multi-source data ingestion
* API and CSV integration
* Data enrichment using joins
* One Big Table (OBT) creation
* Aggregations and business reporting
* Derived column transformations
* Sorting and ranking
* AI-powered sentiment analysis
* Automated target table creation
* End-to-end ETL orchestration

---

## Workflow Architecture

```text
Orders + Order Items
          │
          ▼
Customer Enrichment
          │
          ▼
Shipment Enrichment
          │
          ▼
One Big Table (OBT)
      ┌───────────────┴───────────────┐
      ▼                               ▼
City Aggregation              Monthly Status Analysis
      │                               │
      ▼                               ▼
AggregatedOrders              OrderStatus

Reviews
   │
   ▼
Sentiment Analysis
   │
   ▼
Sentiment
```

---

## Workflow Summary

The workflow begins by ingesting order and order item data from source tables. Customer and shipment information are then integrated through a series of left joins to create a unified business dataset known as the **One Big Table (OBT)**.

From the OBT, two analytical paths are generated:

### 1. City-Level Order Analytics

* Groups orders by customer city
* Calculates total orders and revenue
* Sorts results by revenue contribution
* Stores results in the **AggregatedOrders** table

### 2. Monthly Order Status Analytics

* Derives month information from order dates
* Aggregates order counts by month and status
* Sorts records for reporting purposes
* Stores results in the **OrderStatus** table

In parallel, customer reviews are processed through a sentiment analysis stage to classify feedback as Positive, Neutral, or Negative. The enriched results are stored in the **Sentiment** table.

---

## Output Datasets

| Dataset          | Purpose                                           |
| ---------------- | ------------------------------------------------- |
| AggregatedOrders | City-wise order metrics and revenue analysis      |
| OrderStatus      | Monthly order status reporting and trend analysis |
| Sentiment        | Customer sentiment and feedback insights          |

---

## Business Value

This solution demonstrates how Databricks Lakeflow Designer can be used to build scalable, production-ready data pipelines that:

* Consolidate data from multiple systems
* Create trusted analytical datasets
* Generate business KPIs and operational metrics
* Enable AI-driven insights through sentiment analysis
* Deliver curated data products for dashboards and reporting

The POC highlights the effectiveness of Lakeflow Designer in rapidly developing modern data engineering workflows with minimal code while maintaining scalability, flexibility, and ease of maintenance.
