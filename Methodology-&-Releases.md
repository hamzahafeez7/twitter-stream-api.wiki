# Methodology 
Twitter Stream API is developed in multiple phases and each proceeding phase would provide additional capabilities and enhancements to the application. 

## Phase 1 - Standalone Python Scripting

**Goal**: To develop a standalone package that anyone can execute on their local setup or standalone virtual machine
Optional - Upload CSV files to S3 for analysis via Athena 

The of this phase is to utilize Python libraries including Numpy, Pandas, Matplotlib etc. to carry out all tasks

**Start Date - ** 04/12/2022 ((DD/MM/YYY)
**Releases with Capabilities** 
* Feature 0 - Connectivity with Twitter Application (ETA - 4/12/2022)
* Feature 1 - Enable timed streaming (ETA - 5/12/2022)
* Feature 2 - Tweets to CSV - RAW File (ETA - 6/12/2022)
* Feature 3 - Error Logging for Analysis (ETA - 7/12/2022)
* Feature 4 - Unit Tests Integrations (ETA 8/12/2022)
* Feature 4 - Tweets to CSV - Cleaned Data File (ETA - 10/12/2022)
* Feature 5 - Tweets to CSV - Drivers Aggregation (ETA - 11/12/2022)
* Feature 6 - Tweets to CSV - Team Names Aggregated by Mentions & Drivers (ETA - 11/12/2022)
* Feature 7 - Tweets to CSV - Country Aggregation (ETA - 11/12/2022)
* Feature 8 - Github Actions - CI to validate Unit Tests (ETA 14/12/2022)
* Feature 9 - Visualization - Drivers & Teams by Followers (ETA 14/12/2022)
* Feature 10 - Visualization - Drivers & Teams Mentions (ETA 14/12/2022)


## Phase 2 - Spark Managed Runtime
**Goal**: Utilize Glue managed Spark 

## Phase 3 - Spark on EKS with MWAA Airflow
**Goal**: 


