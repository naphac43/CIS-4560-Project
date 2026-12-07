# Command Lines, Scripts, and SQL Used

## 1. Transferring Local CSV to Server

#### Create a new folder in server
```bash
ssh [username]@137.131.31.52
mkdir -p ~/term_project 
```

#### Verify Local CSV Location
```bash
cd ~/Downloads
ls -lh “Daily_Census_Tract-Level_PM2.5_Concentrations,_2016_-_2020_20260116.csv”
```

#### Initiate Transfer to Server
```bash
scp "Daily_Census_Tract-Level_PM2.5_Concentrations,_2016_-_2020_20260116.csv" [username]@137.131.31.52:term_project/pm25.csv
```

#### Verify File on Server
```bash
cd ~/term_project
ls -lh pm25.csv
head -n 5 pm25.csv
```
---

## 2. Upload into Hadoop's HDFS
```bash
hdfs dfs -mkdir -p /user/[username]/term_project/raw
hdfs dfs -put ~/term_project/pm25.csv /user/[username]/term_project/raw/
```

#### Verify
```bash
hdfs dfs -ls -h /user/[username]/term_project/raw/
hdfs dfs -du -h /user/[username]/term_project/raw/
```
Should be able to see: **/user/nchapha/term_project/raw/pm25.csv**

---

## 3. Create Table in Beeline
#### Initiate Beeline
```bash
beeline
```

#### Use Database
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
External table points directly to the CSV in HDFS.

#### Verify Table
```sql
-- show all tables
SHOW TABLES; 

-- see the data types and columns
DESCRIBE FORMATTED pm25_raw;

-- display records
SELECT *
FROM pm25_raw
LIMIT 5;
```



