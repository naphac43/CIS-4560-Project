# Command Lines, Scripts, and SQL Used

## 1. Transferring Local CSV to HDFS

#### Verify Local CSV Location
```bash
cd ~/Downloads
ls -lh 'Daily_Census_Tract-Level_PM2.5_Concentrations,_2016_-_2020_20260116.csv'
```
#### Log into Server
```
ssh nchapha@137.131.31.52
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




