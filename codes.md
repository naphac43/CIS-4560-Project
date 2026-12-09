# Command Lines, Scripts, and SQL Used

## 1. Transferring Local CSV to HDFS

#### Verify Local CSV Location
```bash
cd ~/Downloads
ls -lh 'Daily_Census_Tract-Level_PM2.5_Concentrations,_2016_-_2020_20260116.csv'
```
#### Log into Server
```
ssh [username]@137.131.31.52
```

#### Create the HDFS Directory 
```bash
hdfs dfs -mkdir -p /user/[username]/term_project/raw
```

#### Upload into Hadoop's HDFS
Return to Local GitBash and run:
```bash
ssh -C -T [username]@137.131.31.52 "hdfs dfs -put - /user/[username]/term_project/raw/pm25.csv" < "Daily_Census_Tract-Level_PM2.5_Concentrations,_2016_-_2020_20260116.csv"
```

#### Verify
Within the Server, run:
```bash
hdfs dfs -ls -h /user/[username]/term_project/raw/
```
You should be able to see **pm25.csv**

---

## 2. Create Table in Beeline
#### Initiate Beeline
```bash
beeline
```

#### Use Database and Verify Current Database
```sql
use [username];
SELECT current_database();
```

#### Create Table
```sql
CREATE EXTERNAL TABLE pm25_raw (
    `year` STRING,
    `date` STRING,
    statefips STRING,
    countyfips STRING,
    ctfips STRING,
    latitude STRING,
    longitude STRING,
    ds_pm_pred STRING,
    ds_pm_stdd STRING
)
ROW FORMAT SERDE
    'org.apache.hadoop.hive.serde2.OpenCSVSerde'
STORED AS TEXTFILE
LOCATION '/user/[username]/term_project/raw/'
TBLPROPERTIES (
    'skip.header.line.count'='1',
    'external.table.purge'='false'
);
```
The external table points directly to the CSV in HDFS.

#### Verify Table
```sql
-- see the data types and columns
DESCRIBE FORMATTED pm25_raw;

-- display records
SELECT *
FROM pm25_raw
LIMIT 5;
```
  
---
## 3. Queries
2 CSVs will be exported.

#### 1. Monthly Result
```sql
-- ensure hive does not compress results when exporting
SET hive.exec.compress.output=false;

-- use double to ensure precise analysis
WITH prepared AS (
    SELECT
        CAST(TRIM(`year`) AS INT) AS `year`,
        UPPER(SUBSTRING(TRIM(`date`), 3, 3)) AS `month`,
        CAST(TRIM(ds_pm_pred) AS DOUBLE) AS pm25
    FROM pm25_raw
)
INSERT OVERWRITE DIRECTORY
    '/user/[username]/term_project/results/monthly_pm25'
ROW FORMAT DELIMITED
FIELDS TERMINATED BY ','
STORED AS TEXTFILE
SELECT
    `year`,
    `month`,
    FIELD(
        `month`,
        'JAN', 'FEB', 'MAR', 'APR', 'MAY', 'JUN',
        'JUL', 'AUG', 'SEP', 'OCT', 'NOV', 'DEC'
    ) AS month_number,
    ROUND(AVG(pm25), 3) AS avg_pm25
FROM prepared
WHERE pm25 IS NOT NULL
GROUP BY
    `year`,
    `month`
ORDER BY
    `year`,
    month_number;
```

#### Top 10 Avg 
```
INSERT OVERWRITE DIRECTORY
    '/user/[username]/term_project/results/top10_locations_pm25'
ROW FORMAT DELIMITED
FIELDS TERMINATED BY ','
STORED AS TEXTFILE
SELECT
    statefips,
    countyfips,
    ctfips,
    CAST(TRIM(latitude) AS DOUBLE) AS latitude,
    CAST(TRIM(longitude) AS DOUBLE) AS longitude,
    AVG(CAST(TRIM(ds_pm_pred) AS DOUBLE)) AS avg_pm25
FROM pm25_raw
WHERE CAST(TRIM(ds_pm_pred) AS DOUBLE) IS NOT NULL
GROUP BY
    statefips,
    countyfips,
    ctfips,
    CAST(TRIM(latitude) AS DOUBLE),
    CAST(TRIM(longitude) AS DOUBLE)
ORDER BY avg_pm25 DESC
LIMIT 10;
```
## 4. Export

#### Create A New Folder
Within the Server, run:
```bash
mkdir -p ~/term_project/results
```

Merge files just in case Hive created multiple files for queries.
```bash
hdfs dfs -getmerge /user/[username]/term_project/results/monthly_pm25/ ~/term_project/results/monthly_pm25_rows.csv
hdfs dfs -getmerge /user/[username]/term_project/results/top10_locations_pm25/ ~/term_project/results/top10_locations_pm25_rows.csv
```
#### Download CSV Locally

```bash
cd ~/Downloads
```
```bash
scp [username]@137.131.31.52:term_project/results/monthly_pm25.csv .
```
```bash
scp [username]@137.131.31.52:term_project/results/top10_locations_pm25.csv .
```
