# IPL Data Analysis with PySpark, Delta Lake, and Databricks

## Overview
This project analyzes **Indian Premier League (IPL)** cricket data using **PySpark** on **Databricks**, with raw data stored in **Amazon S3** and processed data saved as **Delta Lake** tables.

The analysis focuses on batting, bowling, match outcomes, and team performance using Spark SQL and visualizations with Matplotlib and Seaborn.

## Data Sources
The following datasets (in CSV format) are stored in S3:
- `Ball_By_Ball.csv`
- `Match.csv`
- `Player.csv`
- `Player_match.csv`
- `Team.csv`

## Processing Steps
1. **Data Ingestion**
   - Load CSV files from S3 into Spark DataFrames with predefined schemas.

2. **Data Cleaning & Transformation**
   - Remove wides and no-balls.
   - Add calculated columns (e.g., running totals, high-impact deliveries).
   - Categorize win margins and toss-match winner relationships.
   - Standardize player names and handle missing values.
   - Add veteran status and years since debut for players.

3. **Delta Lake Integration**
   - Store all transformed DataFrames as Delta tables under `my_catalog.ipl_data`.

4. **Analysis Queries**
   - Top scoring batsmen per season.
   - Most economical bowlers in powerplay overs.
   - Toss impact on match outcomes.
   - Average runs scored by players in winning matches.
   - Venue-wise scoring patterns.
   - Most frequent dismissal types.
   - Team performance after winning toss.

5. **Visualizations**
   - Bar plots for economical bowlers, toss impact, scoring trends, dismissal types, and team performances.

## Technologies Used
- **Apache Spark (PySpark)** for distributed data processing.
- **Amazon S3** for data storage.
- **Delta Lake** for reliable, ACID-compliant table storage.
- **Databricks** for execution environment and table management.
- **Matplotlib & Seaborn** for visualizations.

## How to Run
1. Upload the CSV files to an S3 bucket.
2. Open Databricks and create a PySpark notebook or job.
3. Run the provided script to:
   - Load data from S3
   - Transform and store as Delta tables
   - Run SQL queries
   - Generate visualizations

## Outputs
- Delta tables saved in `my_catalog.ipl_data`.
- Query results displayed in Spark.
- Visualizations showing key insights into batting, bowling, and match outcomes.

