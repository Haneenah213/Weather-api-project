# Weather API Data Pipeline

This project pulls current weather data from the Weatherstack API, stores the response in PostgreSQL, and uses Airflow to schedule ingestion and dbt to transform the data.

The goal was to build a pipeline that takes data from an external API and makes it easier to query and analyze.

## Tools

- Python – API requests and data loading
- PostgreSQL – storing weather records
- Apache Airflow – scheduling and orchestration
- dbt – SQL transformations
- Docker – running the services
- Apache Superset – data exploration and visualization

## How it works

1. Python requests current weather data from the Weatherstack API.
2. The response is loaded into a PostgreSQL table.
3. Airflow runs the ingestion and transformation workflow on a scheduled basis.
4. dbt cleans the raw records and builds reporting models.
5. The transformed data can be queried and explored in Superset.

## dbt Models

**Staging – `stg_weather_data`**

Prepares the raw weather records and handles duplicate observations.

**Mart – `daily_average`**

Calculates daily average temperature and wind speed for each city.

**Mart – `weather_report`**

Provides weather observations in a format suitable for reporting.

## Project Structure

```text
airflow/       Airflow DAG
api-request/   API extraction and database loading
dbt/           dbt models and configuration
docker/        Docker-related configuration
docker-compose.yml
```

## Running the project

The project uses Docker Compose to manage its services. A Weatherstack API key and the required database and service configurations must be provided locally before running it.

## What I'm working on next

- Moving credentials into environment variables
- Improving error handling for API requests
- Adding dbt tests
- Testing the complete workflow locally
