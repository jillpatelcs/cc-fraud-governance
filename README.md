# Credit Card Fraud Data Catalog on Databricks

An end-to-end data governance and quality project built in **Databricks Free Edition** using **Unity Catalog**, **Delta Lake**, **PySpark**, and **Databricks SQL**.

The project ingests the Credit Card Fraud Detection dataset into a governed Delta table, profiles data quality, applies column classifications, demonstrates a least-privilege access design, and creates a curated business view with automatic Unity Catalog lineage.

## Project Overview

Financial-data projects need more than a raw dataset and a dashboard. They need trustworthy data, documented meaning, controlled access, and traceable transformations.

This project uses the Credit Card Fraud Detection dataset to demonstrate those data-engineering and governance practices. The source dataset contains **284,807 transactions** and **31 columns**:

- `Time`
- `V1` through `V28`: anonymized PCA-derived features
- `Amount`
- `Class`: fraud label where `1` is fraudulent and `0` is legitimate

## Technology Stack

- Databricks Free Edition
- Unity Catalog
- Delta Lake
- PySpark
- Databricks SQL
- GitHub

## Architecture

```text
Source CSV File
creditcar.csv
        │
        ▼
Unity Catalog Volume
workspace.fraudraw.fraud_files
        │
        ▼
Raw Managed Delta Table
workspace.fraudraw.transactions
        │
        ├───────────────────────────────┐
        ▼                               ▼
Data Quality Metrics Table        Reporting-Safe View
workspace.fraudgovernance         workspace.fraudraw
.dataqualitymetrics               .transaction_reporting_safe
        │
        ▼
Curated Business View
workspace.fraudcurated.transaction_summary
```

## Unity Catalog Assets

| Asset Type | Asset Name | Purpose |
|---|---|---|
| Schema | `workspace.fraudraw` | Stores raw fraud-data assets. |
| Volume | `workspace.fraudraw.fraud_files` | Stores the uploaded source CSV file. |
| Delta table | `workspace.fraudraw.transactions` | Governed raw transaction data. |
| Schema | `workspace.fraudgovernance` | Stores data-quality and governance outputs. |
| Delta table | `workspace.fraudgovernance.dataqualitymetrics` | Stores column and table-level profiling metrics. |
| Safe view | `workspace.fraudraw.transactions_reporting` | Reporting view that excludes the sensitive fraud label. |
| Schema | `workspace.fraudcurated` | Stores business-facing curated assets. |
| Curated view | `workspace.fraudcurated.transaction_summary` | Adds business-friendly fraud and value-tier labels. |

## Key Features

### 1. Governed Data Ingestion

The source CSV was uploaded to a Unity Catalog Volume and ingested into the managed Delta Lake table:

```text
workspace.fraudraw.transactions
```

The table was registered in Unity Catalog and documented with metadata comments for key columns.

### 2. Data Quality Profiling

A reusable PySpark profiling function was developed to calculate the following metrics for each source column:

- Column name
- Data type
- Null count
- Distinct-value count
- Minimum value
- Maximum value

The results were stored in the managed Delta table:

```text
workspace.fraudgovernance.dataqualitymetrics
```

### 3. Data Classification

Unity Catalog column comments document the following classifications:

| Columns | Classification | Reason |
|---|---|---|
| `Class` | Sensitive | Indicates whether a transaction is labelled fraudulent or legitimate. |
| `Amount` | Financial | Contains the transaction amount. |
| `V1` to `V28` | Derived feature | Anonymized PCA-derived numerical features. |

### 4. Least-Privilege Access Design

A reporting-safe view was created to demonstrate restricted data access:

```text
workspace.fraudraw.transaction_reporting_safe
```

The safe view includes:

- `Time`
- `V1` through `V28`
- `Amount`

The safe view intentionally excludes:

- `Class`

This supports the principle of least privilege: reporting users would receive access only to the fields required for reporting, while authorized fraud analysts would retain access to the raw table and fraud label.

> Note: Databricks Free Edition is a single-user environment, so live account-group role switching could not be tested. Production Unity Catalog `GRANT` statements are documented in `03-access-control-demo.ipynb`.

### 5. Curated Business View

A business-facing view was created:

```text
workspace.fraudcurated.transaction_summary
```

It converts technical fields into readable business categories.

| Source Field | Derived Field | Business Logic |
|---|---|---|
| `Class` | `fraud_status` | `1` becomes `FRAUD`; `0` becomes `LEGITIMATE`. |
| `Amount` | `transaction_tier` | Values above 1,000 become `HIGH_VALUE`; all others become `STANDARD`. |

This lets non-technical users understand fraud outcomes and transaction-value tiers without interpreting raw numerical codes.

## Results

| Metric | Result |
|---|---:|
| Source transactions | 284,807 |
| Source columns | 31 |
| Exact duplicate rows identified | 1,081 |
| Column-level profiling records | 31 |
| Total quality-metric records | 32 |
| Raw-table storage format | Delta |
| Metrics-table storage format | Delta |

The duplicate-row finding is preserved as a table-level quality metric named:

```text
DUPLICATE_ROW_SUMMARY
```

The raw source table was not altered or deduplicated, preserving the original ingested dataset.

## Unity Catalog Lineage

Unity Catalog captures the transformation path from the raw table to the curated business view:

```text
workspace.fraudraw.transactions
            ↓
workspace.fraudcurated.transaction_summary
```

![Unity Catalog lineage graph](unity-catalog-lineage.png)

## Repository Structure

```text
fraud-data-catalog-databricks/
├── README.md
├── unity-catalog-lineage.png
├── databricks-free-edition-setup.md
└── notebooks/
    ├── 01-ingest-to-delta.ipynb
    ├── 02-data-quality-profiling.ipynb
    ├── 03-access-control-demo.ipynb
    └── 04-curated-view-and-lineage.ipynb
```

## Notebooks

| Notebook | Purpose |
|---|---|
| `01-ingest-to-delta.ipynb` | Loads the CSV from a Unity Catalog Volume and writes a managed Delta table. |
| `02-data-quality-profiling.ipynb` | Profiles nulls, distinct values, numeric ranges, types, and duplicate rows. |
| `03-access-control-demo.ipynb` | Documents the least-privilege design and creates the reporting-safe view. |
| `04-curated-view-and-lineage.ipynb` | Creates the curated business view and documents Unity Catalog lineage. |

## How to Reproduce

1. Upload the source CSV to a Unity Catalog Volume.
2. Create the `workspace.fraudraw` schema and `fraud_files` volume.
3. Run `01-ingest-to-delta.ipynb`.
4. Run `02-data-quality-profiling.ipynb`.
5. Run `03-access-control-demo.ipynb`.
6. Run `04-curated-view-and-lineage.ipynb`.
7. Inspect Unity Catalog for table metadata, column comments, views, and lineage.