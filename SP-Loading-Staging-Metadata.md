For the Stored Procedure Activity “SP Loading Staging Metadata”.

Code to create the metadata.processing_log table.

```
create schema metadata;

create table metadata.processing_log
(
	pipeline_run_id varchar(255), 
	table_processed varchar(255), 
	rows_processed INT, 
	latest_processed_pickup datetime2(6),
	processed_datetime datetime2(6)
);
```

Created the Stored Procedure metadata.insert_staging_metadata in the Data Warehouse using the code below.

```
CREATE PROCEDURE metadata.insert_staging_metadata
    @pipeline_run_id VARCHAR(255),
    @table_name VARCHAR(255),
    @processed_date DATETIME2
AS
    INSERT INTO metadata.processing_log (pipeline_run_id, table_processed, rows_processed, latest_processed_pickup, processed_datetime)
    SELECT
        @pipeline_run_id AS pipeline_id,
        @table_name AS table_processed,
        COUNT(*) AS rows_processed,
        MAX(tpep_pickup_datetime) AS latest_processed_pickup,
        @processed_date AS processed_datetime
    FROM stg.nyctaxi_yellow;
```

<img width="900" height="176" alt="image" src="https://github.com/user-attachments/assets/577e8e1b-083f-43bc-bc8b-99457f09f144" />
