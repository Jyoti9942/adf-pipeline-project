# Metadata-Driven Azure Data Factory ETL Framework

A hands-on Azure Data Engineering project that uses **Azure Data Factory (ADF)** to ingest data from SQL, REST API and ADLS Gen2 sources into a raw data lake zone. The framework is driven by metadata stored in Azure SQL and includes dependency handling, audit logging, scheduled/event-based triggers, staging logic and warehouse-processing stored procedure calls.

**Tech stack:** Azure Data Factory · ADLS Gen2 · Azure SQL · SQL Server · REST API

## ADF Architecture

![ADF Architecture](ADF-Architecture.png)

The solution is divided into two main parts:

1. **Ingestion framework:** The master pipeline reads active metadata, processes records sequentially, checks dependencies and invokes the ingestion child pipeline. A `Switch` activity routes each process to the correct source-specific copy activity.
2. **Staging and processing module:** A separate child pipeline loads ADLS files into Azure SQL staging, applies full/incremental load logic, validates record counts, updates watermarks and invokes SCD Type 1 and fact-processing stored procedures.

> **Current scope:** `pl_master_orchestration` currently invokes `pl_child_ingest_to_adls`. The staging/processing pipeline is included as a separate module and can be connected as a downstream step.

## Key Features

- **Metadata-driven execution** using `dbo.FrameworkMetadata`
- **Sequential ForEach processing** ordered by `ExecutionOrder`
- **Dependency-aware routing** using `DependencyProcessId` and previous process status
- **Multiple source patterns:** SQL Server, Azure SQL, ADLS Gen2 and a public REST API
- **Parameterized datasets and pipelines** for reusable source/target configuration
- **Raw data lake landing** with date- and process-based folder paths
- **Full and incremental staging logic** using `LoadType` and watermark values
- **Audit logging** in `dbo.ProcessLog` for started, success, failed and skipped states
- **Failure paths** using logging and `Fail` activities
- **SCD Type 1 and fact-processing orchestration** through SQL stored procedures
- **Daily schedule and ADLS blob-created triggers**

## Pipeline Design

### 1. Master orchestration — `pl_master_orchestration`

The entry point of the framework:

1. `lkp_FetchActiveMetadata` reads active records from `dbo.FrameworkMetadata`.
2. `forEach_Process` iterates through the metadata sequentially.
3. Each iteration logs the process start and checks the latest dependency status.
4. An `If Condition` runs the child pipeline when there is no dependency or the dependency completed successfully.
5. Otherwise, the process is logged as skipped.
6. Success and failure information is written back to the audit tables.

![Master orchestration pipeline](01-master-orchestration.jpg)

*1. Master orchestration — metadata lookup, then sequential `ForEach`.*

![ForEach and dependency flow](02-foreach-dependency-flow.jpg)

*2. ForEach and dependency flow — log start → check dependency → child pipeline (`True`) or skipped log (`False`).*

### 2. Source ingestion — `pl_child_ingest_to_adls`

This reusable child pipeline receives source and target details as parameters. Its `Switch` activity routes execution using `SourceType`:

| SourceType | Ingestion behavior |
|---|---|
| `OnPremSQL` | Copies data from a SQL Server source to ADLS Gen2 |
| `AzureSQL` | Copies Azure SQL data and captures the extracted row count |
| `ADLS` | Copies files into the raw/inbound ADLS structure and performs configured source cleanup |
| `PublicAPI` | Reads from the configured REST endpoint and lands the response in ADLS Gen2 |

![Source type routing](03-source-type-routing.jpg)

*3. Source type routing — one parameterized pipeline, four source patterns.*

### 3. Staging and warehouse processing — `pl_child_adls_to_staging_new`

This pipeline handles the downstream processing pattern:

1. Logs the staging start.
2. Copies delimited ADLS data into a parameterized Azure SQL staging table.
3. For `FULL` loads, truncates the target staging table; for incremental loads, applies watermark-based cleanup.
4. Logs success or failure and captures copied-row metrics.
5. Validates staging data and calculates the new watermark.
6. Updates metadata and audit logs.
7. Invokes:
   - `dbo.sp_ExecuteSCDByMetadata` for SCD Type 1 processing
   - `dbo.sp_ExecuteFactSales` for fact processing

![ADLS to staging and processing](04-adls-to-staging-processing.jpg)

*4. ADLS to staging and processing — copy, logging, watermark handling and stored procedures.*

## Execution Evidence

The monitoring view below shows a successful master-pipeline run, including metadata lookup, ForEach execution, dependency checks, child-pipeline calls and logging activities.

![Successful pipeline run](05-successful-pipeline-run.jpg)

*5. Successful pipeline run — every activity finished as `Succeeded`.*

## Triggers

| Trigger | Type | Purpose |
|---|---|---|
| `trg_scheduled_batch_ingestion` | Schedule | Runs the master orchestration daily with `TargetSourceType = ALL` |
| `trg_adls_file_arrival` | Blob event | Starts the master orchestration when a blob is created in the configured ADLS path with `TargetSourceType = ADLS` |

## Repository Structure

```text
├── ADF-Architecture.png
├── dataset/                  # Parameterized SQL, ADLS and REST datasets
├── factory/                  # ADF factory definition
├── linkedService/            # SQL, ADLS Gen2 and REST linked services
├── pipeline/                 # Master, ingestion and staging pipelines
├── trigger/                  # Schedule and blob-event triggers
├── 01-master-orchestration.jpg
├── 02-foreach-dependency-flow.jpg
├── 03-source-type-routing.jpg
├── 04-adls-to-staging-processing.jpg
├── 05-successful-pipeline-run.jpg
├── publish_config.json
└── README.md
