Topics
S3, Athena, Lambda, SNS, CloudWatch, Redshift
----------------------------------------------------
Task 1: Athena on S3 Logs
Bucket: student-data-lake/log/2025/11/
Columns: user_id, login_time, region, device_type
Steps:
1. Upload CSV to S3 log path
2. Set Athena result location: s3://student-data-lake/athena-results/
3. Create external table:
CREATE EXTERNAL TABLE logs (
user_id string,
login_time string,
region string,
device_type string
)
ROW FORMAT SERDE 'org.apache.hadoop.hive.serde2.lazy.LazySimpleSerDe'
WITH SERDEPROPERTIES ('field.delim'=',')
LOCATION 's3://student-data-lake/log/2025/11/'
TBLPROPERTIES ('skip.header.line.count'='1');
4. Query logins per region:
SELECT region, COUNT(*) AS logins FROM logs GROUP BY region;
----------------------------------------------------
Task 2: S3 ® Lambda ® SNS Metadata Alert
Trigger: S3 PUT on prefix reports/daily/
Lambda extracts file name, size, time ® publishes to SNS topic daily-report-alerts
Errors logged in CloudWatch
----------------------------------------------------
Task 3: Data Quality Pipeline (Lambda + Athena + SNS)
CSV in incoming/
Check missing order_id OR price < 0 using Athena
If bad rows > 0 ® SNS alert (data-quality-alerts)
Log metrics in CloudWatch
----------------------------------------------------
Task 4: Redshift Migration
DB: sales_dw | Table: fact_sales
Columns:
sale_id INT, store_id VARCHAR, product_id VARCHAR, quantity INT,
unit_price NUMERIC, sale_timestamp TIMESTAMP, channel VARCHAR
COPY from S3 using AWS Academy credentials
Queries:
- Revenue per store
- Top 3 products by revenue
- Revenue by channel
DistKey: store_id (store-based queries)
SortKey: sale_timestamp (time-based analytics)
----------------------------------------------------
End of README
