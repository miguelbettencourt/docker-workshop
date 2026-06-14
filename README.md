# Docker Workshop

Docker workshop codespace notes.

## What is Docker?

Docker is a way to separate what you have on your host machine from the code you run in an isolated environment.

## Core Concepts

### Docker Image

A **Docker image** is the blueprint of a container.

It contains everything needed to run an application, such as:

- Operating system dependencies
- Runtime environment
- Libraries
- Application code
- Configuration

### Docker Container

A **Docker container** is a running instance of a Docker image.

In simple terms:

```text
Docker image -> Blueprint
Docker container -> Running instance of that blueprint
```

## Containers Are Stateless

Docker containers are usually **stateless**.

This means that when a container is removed, the data inside it is lost unless it is stored somewhere outside the container.

To persist data, we can use **volumes**.

## Useful Docker Commands

### List all containers

```bash
docker ps -a
```

This command shows all containers, including containers that are currently running and containers that have already stopped.

## Volumes

Volumes allow data to be shared between the host machine and a Docker container.

This is useful when you want to:

- Persist data after a container stops
- Share files between your computer and the container
- Avoid losing important output files

Example:

```bash
docker run -it -v $(pwd)/test:/test python:3.13.11-slim bash
```

In this example, a folder from the host machine is mounted inside the container.

## Data Pipelines

A **data pipeline** is a service or process that receives data as input, transforms it, and outputs more data.

For example, a data pipeline can:

1. Read a CSV file
2. Transform the data
3. Store the transformed data in a PostgreSQL database

## Example Data Pipeline

```text
CSV file -> Data pipeline -> Parquet file
                         -> PostgreSQL database
                         -> Data warehouse
```

A data pipeline can output data to different destinations, such as:

- Parquet files
- PostgreSQL databases
- Data warehouses

Virtual environments are created to segregate dependencies of a project from the host machine and other projects.

Python lives in the .venv folder.

Environment variables are ways to configure a docker application.

UV lets you configure dependencies for different environments. (Dev vs Prod).

To study: Port mapping and volume mapping.

It is always a good practice to enforce an explicit schema when working with structured data.

Docker compose is a way to combine multiple containers together.

This command: uv run jupyter nbconvert --to=script notebook.ipynb.
It turns the jupyter notebook into an executable python file.

The next step will be to make the pipeline run configurable through the command line.
Using the click library - for CLI.