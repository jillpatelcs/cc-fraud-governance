# Databricks Setup

## Purpose

This document records the Databricks Free Edition configuration used for the Credit Card Fraud Data Catalog project.

## Platform

- Platform: Databricks Free Edition
- Governance layer: Unity Catalog
- SQL compute: Serverless Starter Warehouse
- Storage approach: Unity Catalog managed volume

## Unity Catalog Structure

The project uses the existing `workspace` catalog available in Databricks Free Edition.

```text
workspace
└── fraudraw
    └── fraud_files
        └── creditcar.csv
```

## Schema

Created schema:

```sql
CREATE SCHEMA IF NOT EXISTS workspace.fraudraw
COMMENT 'Raw source data for the credit card fraud governance project';
```

Schema verification:

```sql
SHOW SCHEMAS IN workspace;
```

The output confirmed that `fraudraw` exists.

## Source File Storage

Created Unity Catalog volume:

```sql
CREATE VOLUME IF NOT EXISTS workspace.fraudraw.fraud_files
COMMENT 'Source files for the credit card fraud detection project';
```

Uploaded dataset file:

```text
creditcar.csv
```

Verified source-file location:

```text
/Volumes/workspace/fraudraw/fraud_files/creditcar.csv
```

Verification command:

```sql
LIST '/Volumes/workspace/fraudraw/fraud_files/';
```

## Phase 1 Result

Phase 1 is complete. The workspace has a governed schema and volume, and the source CSV is accessible for ingestion into a Delta Lake table during Phase 2.

The planned raw Delta table is:

```text
workspace.fraudraw.transactions
```