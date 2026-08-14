# Airbyte + DuckDB + dbt Local Data Stack

**Source:** `C:\Users\Sasidhar_Mopuru\airbyte-duckdb-dbt-local\README.md`
**Migration Date:** August 14, 2026
**Original Repository:** airbyte-duckdb-dbt-local
**Knowledge Type:** Tutorial, Setup Instructions, Architecture Documentation
**Priority:** P1 (Must Preserve)
**Knowledge Value:** 9/10

---

A fully local, reproducible modern ELT pipeline using **Airbyte** for ingestion, **DuckDB** for storage, and **dbt** for transformation.

This repository accompanies the article *"Build a Fully Local Modern Data Stack with Airbyte, DuckDB, and dbt in Under an Hour"*.

## What You Will Build

```
Postgres (sample data)
    |
    v
Airbyte (local)
    |
    v
DuckDB (.duckdb file)
    |
    v
dbt (staging + mart models)
    |
    v
Business-ready analytics tables
```

## Prerequisites

- Docker or Podman
- Python 3.9+
- 4 GB+ RAM free
- `abctl` installed (Airbyte local control tool) or Docker Compose
- `dbt-duckdb` installed

## Quick Start

1. **Clone or download this repository.**
2. **Start the sample Postgres source:**

   ```bash
   docker compose up -d postgres
   ```

3. **Install Airbyte locally:**

   ```bash
   abctl local install
   ```

   Then open http://localhost:8000 and sign in (default credentials are `airbyte` / `password`).

4. **Install dbt dependencies:**

   ```bash
   cd dbt_project
   python -m venv .venv
   source .venv/bin/activate  # On Windows: .venv\Scripts\activate
   pip install -r requirements.txt
   dbt debug
   ```

5. **Configure Airbyte:**
   - **Source:** Postgres on `localhost:5432` (`postgres` / `postgres`)
   - **Destination:** DuckDB pointing to `./data/jaffle.duckdb`
   - **Streams:** `customers`, `orders`, `payments`

6. **Run the sync** in the Airbyte UI.

7. **Run dbt (from the `dbt_project` directory):**

   ```bash
   cd dbt_project
   dbt build
   dbt docs generate
   dbt docs serve
   ```

## Repository Structure

```
airbyte-duckdb-dbt-local/
├── README.md
├── docker-compose.yml        # Postgres source container
├── .env.example              # Environment variables template
├── data/                     # Seed CSV files
├── scripts/                  # SQL scripts to seed Postgres
├── dbt_project/              # dbt models and configuration
├── ARTICLE.md                # Publication-ready article draft
├── RESEARCH.md               # Research and best-practice notes
├── SUBMISSION_PACKAGE.md     # Submission assets and email template
└── QUALITY_REVIEW.md         # Editorial scoring
```

## Data Model

### Staging Models

- `stg_customers`
- `stg_orders`
- `stg_payments`

### Mart Models

- `customers`
- `orders`

## License

MIT
