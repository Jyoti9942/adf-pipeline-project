Metadata-Driven Azure Data Factory ETL Framework

A hands-on Azure Data Engineering project that uses Azure Data Factory (ADF) to ingest data from SQL, REST API and ADLS Gen2 sources into a raw data lake zone. The framework is driven by metadata stored in Azure SQL and includes dependency handling, audit logging, scheduled/event-based triggers, staging logic and warehouse-processing stored procedure calls.
Azure Data Factory,
Azure SQL,
ADLS Gen2 and REST APIADLS Gen2Azure SQLPattern
## ADF Architecture

![ADF Architecture](ADF-Architecture.png)

The solution is divided into two main parts:

Ingestion framework: The master pipeline reads active metadata, processes records sequentially, checks dependencies and invokes the ingestion child pipeline. A Switch activity routes each process to the correct source-specific copy activity.
Staging and processing module: A separate child pipeline loads ADLS files into Azure SQL staging, applies full/incremental load logic, validates record counts, updates watermarks and invokes SCD Type 1 and fact-processing stored procedures.

Current scope: pl_master_orchestration currently invokes pl_child_ingest_to_adls. The staging/processing pipeline is included as a separate module and can be connected as a downstream step.

Key Features
- Metadata-driven execution using dbo.FrameworkMetadata
- Sequential ForEach processing ordered by ExecutionOrder
- Dependency-aware routing using DependencyProcessId and previous process status
- Multiple source patterns: SQL Server, Azure SQL, ADLS Gen2 and a public REST API
- Parameterized datasets and pipelines for reusable source/target configuration
- Raw data lake landing with date- and process-based folder paths
- Full and incremental staging logic using LoadType and watermark values
- Audit logging in dbo.ProcessLog for started, success, failed and skipped states
- Failure paths using logging and Fail activities
- SCD Type 1 and fact-processing orchestration through SQL stored procedures
- Daily schedule and ADLS blob-created triggers

## Pipeline Design
### 1. Master orchestration — pl_master_orchestration
The entry point of the framework:

lkp_FetchActiveMetadata reads active records from dbo.FrameworkMetadata.
forEach_Process iterates through the metadata sequentially.
Each iteration logs the process start and checks the latest dependency status.
An If Condition runs the child pipeline when there is no dependency or the dependency completed successfully.
Otherwise, the process is logged as skipped.
Success and failure information is written back to the audit tables.
### 1. Master orchestration

![Master orchestration pipeline](01-master-orchestration.jpg)

### 2. ForEach and dependency flow

![ForEach and dependency flow](02-foreach-dependency-flow.jpg)

### 2. Source ingestion — pl_child_ingest_to_adls
This reusable child pipeline receives source and target details as parameters. Its Switch activity routes execution using SourceType:

SourceType	Ingestion behavior
OnPremSQL	Copies data from a SQL Server source to ADLS Gen2
AzureSQL	Copies Azure SQL data and captures the extracted row count
ADLS	Copies files into the raw/inbound ADLS structure and performs configured source cleanup
PublicAPI	Reads from the configured REST endpoint and lands the response in ADLS Gen2

### 3. Source type routing

![Source type routing](03-source-type-routing.jpg)

### 3. Staging and warehouse processing — pl_child_adls_to_staging_new
This pipeline handles the downstream processing pattern:

Logs the staging start.
Copies delimited ADLS data into a parameterized Azure SQL staging table.
For FULL loads, truncates the target staging table; for incremental loads, applies watermark-based cleanup.
Logs success or failure and captures copied-row metrics.
Validates staging data and calculates the new watermark.
Updates metadata and audit logs.
Invokes:
dbo.sp_ExecuteSCDByMetadata for SCD Type 1 processing
dbo.sp_ExecuteFactSales for fact processing

### 4. ADLS to staging and processing

![ADLS to staging and processing](04-adls-to-staging-processing.jpg)

## Execution Evidence
The monitoring view below shows a successful master-pipeline run, including metadata lookup, ForEach execution, dependency checks, child-pipeline calls and logging activities.

### 5. Successful pipeline run

![Successful pipeline run](05-successful-pipeline-run.jpg)
