# AWS Data Engineering Pipeline

## Project Overview

This project demonstrates an end-to-end serverless data engineering pipeline built using AWS services. It generates synthetic healthcare datasets for Healthcare Organizations (HCO), Healthcare Professionals (HCP), and patient visits, stores them in Amazon S3, transforms them for analytics, and enables visualization through Power BI dashboards.

## Architecture

Flask -> AWS Lambda -> Amazon S3 -> AWS Glue -> Amazon Athena -> Power BI

## Tech Stack

- Python
- AWS Lambda
- Amazon S3
- AWS Glue
- Amazon Athena
- Amazon EventBridge Scheduler
- Power BI
- Faker
- Boto3

## Workflow

1. Synthetic healthcare data is generated using Python and the Faker library.
2. AWS Lambda processes requests and uploads datasets to Amazon S3.
3. Data is stored in a partitioned structure based on year, month, and day.
4. AWS Glue crawlers catalog the datasets stored in S3.
5. Amazon Athena is used as the query layer for analytics.
6. Power BI connects to Athena to build dashboards and reports.

## S3 Data Structure

```text
s3://<bucket-name>/raw/
    hco/year=YYYY/month=MM/day=DD/
    hcp/year=YYYY/month=MM/day=DD/
    visits/year=YYYY/month=MM/day=DD/
