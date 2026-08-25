# Credit Card Fraud Data Catalog

A data governance and quality project built in Databricks Free Edition using Unity Catalog, Delta Lake, SQL, and PySpark.

The project uses the Credit Card Fraud Detection dataset to demonstrate a practical end-to-end workflow: ingesting raw data into a governed Delta table, documenting metadata, profiling data quality, applying column classifications, demonstrating access controls, and creating a curated view with lineage.

## Project Goals

- Store source data in a Unity Catalog volume.
- Ingest the CSV dataset into a Delta Lake table.
- Register and document data assets in Unity Catalog.
- Profile data quality, including nulls, distinct values, ranges, and duplicates.
- Apply data classifications to sensitive, financial, and derived-feature columns.
- Demonstrate governed access and build a curated business-facing view.

## Technology Stack

- Databricks Free Edition
- Unity Catalog
- Delta Lake
- Databricks SQL
- PySpark
- GitHub

## Dataset

This project uses the Credit Card Fraud Detection dataset.

Expected fields include:

- `Time`: Seconds elapsed between the first transaction and the current transaction.
- `V1` to `V28`: Anonymized PCA-derived numerical features.
- `Amount`: Transaction amount.
- `Class`: Fraud label, where `1` represents a fraudulent transaction and `0` represents a legitimate transaction.

## Current Architecture

```text
Unity Catalog
└── workspace
    └── fraudraw
        └── fraud_files
            └── creditcar.csv
```

## Phase 1 Complete: Workspace and Source Storage

Completed setup in Databricks Free Edition:

- Created the Unity Catalog schema: `workspace.fraudraw`
- Created the Unity Catalog volume: `workspace.fraudraw.fraud_files`
- Uploaded the source dataset: `creditcar.csv`
- Verified the uploaded file through the Databricks SQL `LIST` command

Source file path:

```text
/Volumes/workspace/fraudraw/fraud_files/creditcar.csv
```

## Next Step

Phase 2 will load the source CSV into a Delta Lake table named:

```text
workspace.fraudraw.transactions
```

## Planned Repository Structure

```text
fraud-data-catalog-databricks/
├── README.md
├── setup/
│   └── databricks-free-edition-setup.md
├── notebooks/
│   ├── 01-ingest-to-delta.ipynb
│   ├── 02-data-quality-profiling.ipynb
│   ├── 03-access-control-demo.ipynb
│   └── 04-curated-view-and-lineage.ipynb
├── src/
│   └── profiling.py
└── screenshots/
```