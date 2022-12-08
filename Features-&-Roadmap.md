Twitter Stream API is developed in multiple phases and each proceeding phase would provide additional capabilities and enhancements to the application. 

## Phase 1 - Standalone Python Scripting

**Goal**: To develop a standalone package that anyone can execute on their local setup or standalone virtual machine
This is possible using Python libraries including Pandas, Matplotlib etc. to carry out all tasks

**Start Date** - 04/12/2022 ((DD/MM/YYY)

**Releases and Timeline** 
* Feature 000 - Connectivity with Twitter Application (ETA - 4/12/2022) - DONE 
* Feature 001 - Enable timed streaming (ETA - 5/12/2022) - DONE 
* Feature 002 - Tweets to CSV - RAW File (ETA - 6/12/2022) - DONE 
* Feature 003 - Error Logging for Analysis (ETA - 7/12/2022) - WIP
* Feature 004 - Unit Tests Integrations (ETA 8/12/2022)
* Feature 005 - Tweets to CSV - Cleaned Data File (ETA - 10/12/2022)
* Feature 006 - Tweets to CSV - Drivers Aggregation (ETA - 11/12/2022)
* Feature 007 - Tweets to CSV - Team Names Aggregated by Mentions & Drivers (ETA - 11/12/2022)
* Feature 008- Tweets to CSV - Country Aggregation (ETA - 11/12/2022)
* Feature 009 - Github Actions - CI to validate Unit Tests (ETA 14/12/2022)
* Feature 010 - Tweets to CSV - Collect Visualization Metrics (ETA 17/12/2022)
* Feature 011 - Visualization - Drivers & Teams by Followers (ETA 18/12/2022)
* Feature 012 - Visualization - Drivers & Teams Mentions (ETA 18/12/2022)
* Feature 013 - Add E2E HowTo Documentation (ETA 20/12/2022)

## Phase 2 - Spark Managed Runtime 

**Goal**: Serverless Processing using Sparked Structured Streaming with managed services stack of AWS Glue, Kinesis, S3, CloudWatch and Athena 

**Releases and Timeline** 
* Feature 0 - AWS Infra - Terraform AWS Connectivity IAM Roles, Policies (ETA - TBD)
* Feature 1 - AWS Infra - IAM Roles and Policies Definition (ETA - TBD)
* Feature 2 - AWS Infra - S3 Bucket, Kinesis Data Stream and Glue Deployment & Connectivity (ETA - TBD)
* Feature 3 - Twitter Stream Generator (ETA - TBD)
* Feature 4 - Spark Streaming for Twitter Stream Listener (ETA - TBD)
* Feature 5 - Tweets to CSV - RAW Zone  (ETA - TBD)
* Feature 6 - Tweets to CSV - Refined Zone (ETA - TBD)
* Feature 7 - Tweets to CSV - Aggregations (ETA - TBD)
* Feature 8 - Github Actions - CI to validate Unit Tests (ETA - TBD)
* Feature 9 - Github Actions - Continuous Deployment using Terraform for IaC and Spark Scripts (ETA - TBD)
* Feature 10 - Add E2E HowTo Documentation (ETA 20/12/2022)

## Phase 3 - Spark Runtime on ECS with Airflow 
**Goal**: The goal of this phase is to host Spark Runtime on Docker containers and manage and orchestrate Spark workloads using Apache Airflow

**Releases and Timeline** 
Work in Progress



