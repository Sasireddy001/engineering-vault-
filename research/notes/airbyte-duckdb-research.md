# Research Notes

**Source:** `C:\Users\Sasidhar_Mopuru\airbyte-duckdb-dbt-local\RESEARCH.md`
**Migration Date:** August 14, 2026
**Original Repository:** airbyte-duckdb-dbt-local
**Knowledge Type:** Research Notes, Best Practices, Integration Patterns
**Priority:** P1 (Must Preserve)
**Knowledge Value:** 8/10

---

## Airbyte Setup Method

- Current recommended local install for Airbyte is `abctl local install` (Airbyte Command Line Tool).
- Airbyte web UI is available at `http://localhost:8000` with default credentials `airbyte` / `password`.
- Airbyte runs as a set of Docker containers orchestrated by `abctl`.
- The open-source Airbyte project documentation is available at https://docs.airbyte.com.

## DuckDB Destination Setup

- DuckDB is available as a destination connector in Airbyte.
- The destination only needs a file path; DuckDB is an in-process analytical database.
- Raw tables from the sync are stored in the `main` schema unless configured otherwise.
- The same DuckDB file can be accessed by dbt through the `dbt-duckdb` adapter.

## dbt Integration Workflow

- Use `dbt-duckdb` as the adapter.
- `profiles.yml` points to the DuckDB file path.
- dbt sources reference the tables created by Airbyte.
- Staging models handle light cleaning; mart models handle joins and metrics.
- Run `dbt build` to execute models, tests, and snapshots in one command.

## Best Practices

- Keep raw data in DuckDB; do all transformations in dbt.
- Use `dbt sources` for Airbyte-loaded tables to capture lineage.
- Pin Python and adapter versions.
- Exclude `.duckdb` files from Git.
- Validate outputs with SQL queries before generating dbt docs.

## Airbyte Community Writing Requirements

- Submissions must be principally human-generated; AI-generated content is not eligible for payment.
- Submit a draft for an unassigned topic from the content board.
- Payment is $300–$500 per article plus a $200 view bonus for 1,000+ views in the first month.
- Payment is processed through Deel after publication.
