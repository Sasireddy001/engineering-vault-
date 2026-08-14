# Build a Fully Local Modern Data Stack with Airbyte, DuckDB, and dbt in Under an Hour

**Source:** `C:\Users\Sasidhar_Mopuru\airbyte-duckdb-dbt-local\ARTICLE.md`
**Migration Date:** August 14, 2026
**Original Repository:** airbyte-duckdb-dbt-local
**Knowledge Type:** Technical Writing, Tutorial, Architecture Documentation
**Priority:** P1 (Must Preserve)
**Knowledge Value:** 9/10

---

## Introduction

If you are a data engineer looking to prototype an ELT pipeline without cloud bills, a fully local modern data stack built from open-source tools is the fastest way to learn and deliver value. In this tutorial, we will build a complete data engineering workflow using **Airbyte** for data ingestion, **DuckDB** for analytical storage, and **dbt** for transformation. The entire stack runs on your laptop, costs nothing beyond Docker and electricity, and mirrors the architecture you would deploy in production.

This guide is designed for data engineers and analytics engineers who want a hands-on, reproducible project. By the end, you will have synced data from a Postgres source into DuckDB, modeled it with dbt, and produced business-ready tables. We will also cover best practices for local development and explain why this combination is becoming a popular local data stack for small teams and proofs-of-concept.

This walkthrough mirrors the same ELT pattern many teams use in production, but runs entirely on a local machine. By the end, you will have synced data from a Postgres source into DuckDB, modeled it with dbt, and produced business-ready tables.

## Architecture

Our local data stack follows the classic **ELT** pattern: extract and load with Airbyte, then transform inside DuckDB using dbt.

The flow is:

1. A Postgres database containing sample e-commerce data acts as the source.
2. Airbyte connects to Postgres and loads the `customers`, `orders`, and `payments` tables into a local DuckDB file.
3. DuckDB stores the raw and modeled data in a single `.duckdb` file.
4. dbt reads the raw tables, builds staging views, and materializes mart tables.
5. The final `customers` and `orders` tables are queryable with SQL.

This architecture is ideal for data engineering experiments because DuckDB is an in-process analytical database with no external server. Airbyte handles the ingestion plumbing, and dbt enforces transformations as version-controlled SQL. Together they give you a production-like pipeline on a single machine, which is perfect for learning, demos, and early-stage data stack decisions.

## Prerequisites

Before starting, make sure you have the following installed:

- Docker or Podman
- Python 3.9 or newer
- 4 GB of free RAM
- `abctl`, the Airbyte local control tool
- A terminal with `git` and `pip`

You will also need the `dbt-duckdb` adapter. We will install it in a virtual environment later in the tutorial.

If you are on Windows, I recommend using PowerShell with WSL2 or a terminal that supports bash, because many dbt and Docker commands are easier to run in a Unix-like shell. The paths in this guide use forward slashes for clarity; adjust them for Windows as needed.

## Setup Airbyte

Airbyte provides `abctl` to install a local Airbyte instance in minutes. Run the following command in your terminal:

```bash
abctl local install
```

This command pulls the Airbyte Docker images and starts the web UI at `http://localhost:8000`. The default credentials are `airbyte` for both username and password.

While Airbyte starts, seed your sample Postgres source. This repository includes a `docker-compose.yml` file that launches a Postgres container and loads the Jaffle Shop sample data. Run:

```bash
docker compose up -d postgres
```

This creates `customers`, `orders`, and `payments` tables on `localhost:5432` with the user `postgres` and password `postgres`. The sample data is intentionally small so the tutorial stays fast and easy to follow.

## Setup DuckDB

DuckDB does not need a server. Airbyte will create the database file for us when we configure the destination. Later, dbt will connect to the same file.

For now, create a `data` directory in your project root so the file has a predictable location:

```bash
mkdir data
```

The DuckDB file will appear as `data/jaffle.duckdb` after the first Airbyte sync. No additional setup is required, which is one of the reasons DuckDB is so appealing for local data engineering work.

## Configure the Source

Open `http://localhost:8000` and sign in. Click **Sources**, then **New Source**. Search for **Postgres** and select it.

Use the following values:

- Host: `localhost` (or `host.docker.internal` if you are on Windows and Airbyte runs inside Docker)
- Port: `5432`
- Database: `jaffle_shop`
- Username: `postgres`
- Password: `postgres`

Click **Test and Save**. If the connection fails, make sure the Postgres container is running and that Airbyte can reach the host. On Windows, you may need to use `host.docker.internal` instead of `localhost` because Airbyte runs inside a Docker container.

## Configure the Destination

Next, click **Destinations**, then **New Destination**. Search for **DuckDB** and select it.

Set the path to the DuckDB file. Since Airbyte runs inside a Docker container, the path must be reachable by the container. If you mounted the project directory into the Airbyte workspace, use a container path like `/local/jaffle.duckdb`. For a first local test, place the file in a directory that Airbyte is allowed to write to and reference it from the Airbyte destination configuration.

For this tutorial, the destination path is `data/jaffle.duckdb`. Adjust the mounting or destination path based on how you launched Airbyte. The goal is to have a single file that both Airbyte and dbt can access.

Click **Test and Save**.

## Create the Connection and Run the Sync

Go to **Connections**, choose the Postgres source and the DuckDB destination. Select the `customers`, `orders`, and `payments` streams. Set the sync mode to **Full Refresh | Overwrite** for simplicity.

Click **Save & Sync Now**. Airbyte will extract the data from Postgres and load it into DuckDB. You should see three new tables in the `main` schema of `jaffle.duckdb`.

You can verify the sync from the command line with:

```bash
duckdb data/jaffle.duckdb -c "SELECT * FROM customers LIMIT 5;"
```

If you see the customer rows, the E and L of ELT are complete.

## Configure dbt

Now we transform the raw data. In the `dbt_project` directory of this repository, you will find a preconfigured dbt project.

Install the dependencies:

```bash
cd dbt_project
python -m venv .venv
source .venv/bin/activate  # On Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

Run `dbt debug` to confirm that dbt can connect to the same DuckDB file:

```bash
dbt debug
```

The `profiles.yml` file points dbt to `../data/jaffle.duckdb`. If your DuckDB file is in a different location, update the path in `profiles.yml` before running dbt commands.

## Build the Models

The dbt project uses two layers: staging and marts.

- **Staging models** rename columns and cast types without changing business logic.
- **Mart models** join staging models to answer business questions.

The staging models `stg_customers`, `stg_orders`, and `stg_payments` reference the raw Airbyte tables as dbt sources. The mart models `customers` and `orders` calculate metrics such as total amount spent and number of orders.

Run the full pipeline:

```bash
dbt build
```

This command compiles sources, runs staging and mart models, and executes any tests. When it finishes, the `customers` and `orders` tables are available in DuckDB.

## Validate the Results

Query the final tables to confirm everything worked:

```bash
duckdb ../data/jaffle.duckdb -c "SELECT * FROM customers;"
duckdb ../data/jaffle.duckdb -c "SELECT * FROM orders;"
```

You should see a `customers` table with columns `customer_id`, `first_name`, `last_name`, `first_order_date`, `most_recent_order_date`, `number_of_orders`, and `total_amount`. The `orders` table should show `order_id`, `customer_id`, `order_date`, `status`, `total_amount`, and `number_of_payments`.

You can also generate dbt documentation:

```bash
dbt docs generate
dbt docs serve
```

Open the served URL to explore the lineage from raw Airbyte tables to final marts. This is a powerful way to communicate your data engineering work to stakeholders.

## Best Practices for This Stack

Here are a few best practices to keep the local data stack maintainable:

- Keep raw data in DuckDB immutable and do transformations only in dbt. This preserves the ELT pattern and makes debugging easier.
- Use `dbt sources` to reference Airbyte-loaded tables so that lineage is tracked in dbt docs.
- Pin the versions of `dbt-duckdb` and DuckDB in `requirements.txt` to avoid surprises.
- Store the DuckDB file in `data/` and exclude it from Git with `.gitignore`.
- Run `dbt build` rather than `dbt run` so tests and snapshots are executed in one command.

## Conclusion

You now have a fully local ELT data stack. Airbyte ingests data, DuckDB stores it, and dbt transforms it. This pattern scales from a laptop prototype to a production Lakehouse on object storage, with the same core principles: declarative ingestion, fast analytical queries, and version-controlled transformations.

If you want to extend this project, try adding a new source, converting the sync to incremental mode, or swapping DuckDB for a cloud warehouse. The skills you practiced here — source configuration, destination setup, dbt modeling, and validation — are the same ones you will use in any modern data engineering role.
