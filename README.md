# FDE\_LAB6\_1RVU23CSE244

Airflow Pipeline for Loading CSV to Postgres

Project Overview

This project implements an Airflow pipeline (dagselt\_pipeline\_postgres) to automate the process of loading a CSV file containing user metadata into a PostgreSQL database. The solution is containerized and orchestrated using multiple services.

Features

Task Flow: Two PythonOperator tasks:

\- create\_table: creates metadata table in Postgres

\- load\_csv: loads CSV data into table



Airflow UI Visualization: Success and failure runs tracked in Airflow Tree, Graph, and Gantt views.

Containerized Setup: Redis, Postgres, Airflow Scheduler, Webserver, Worker, and Triggerer shown as separate containers/services.

Folder Structure

/dags/ : Contains DAG Python files

/data/ : CSV files for metadata upload

/scripts/ : Python scripts for table creation and data loading

Prerequisites

Docker and Docker Compose installed

Python 3.8+

CSV file with 6-column user metadata

Setup Instructions

1\. Clone repository:

git clone <repo-url>

cd <project-folder>

2\. Configure environment:

Set required variables in .env (e.g., database URL, Airflow configs).

3\. Build and start containers:

docker-compose up --build

4\. Access Airflow UI:

Navigate to http://localhost:8080 (Webserver shown as running on port 8080)

5\. Trigger the DAG:

In Airflow UI, find dagselt\_pipeline\_postgres and click run.

DAG Workflow

Task	Operator	Description

create\_table	PythonOperator	Creates Postgres metadata table

load\_csv	PythonOperator	Loads CSV into Postgres table

Tasks execute in sequence. Success is shown in Airflow's DAG Tree and Graph views.

Troubleshooting

Inspect logs from the Airflow UI or container logs if tasks fail.

Ensure database/container health and proper network configuration.

Credits

Built with Apache Airflow, Docker Compose, PostgreSQL, Redis.

This README covers the architecture and setup derived from your images, making it suitable for academic or practical deployment of a basic ETL pipeline using Airflow and Postgres.



