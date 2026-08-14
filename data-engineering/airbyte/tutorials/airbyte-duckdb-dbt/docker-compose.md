# Docker Compose Configuration

**Source:** `C:\Users\Sasidhar_Mopuru\airbyte-duckdb-dbt-local\docker-compose.yml`
**Migration Date:** August 14, 2026
**Original Repository:** airbyte-duckdb-dbt-local
**Knowledge Type:** Infrastructure Patterns, Containerization
**Priority:** P1 (Must Preserve)
**Knowledge Value:** 7/10

---

## Docker Compose Configuration for Postgres Source

This docker-compose.yml file sets up a PostgreSQL database as the data source for the Airbyte + DuckDB + dbt ELT pipeline.

### Configuration

```yaml
services:
  postgres:
    image: postgres:15
    container_name: jaffle-postgres
    environment:
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: postgres
      POSTGRES_DB: jaffle_shop
    ports:
      - "5432:5432"
    volumes:
      - ./scripts/seed_postgres.sql:/docker-entrypoint-initdb.d/seed.sql
      - postgres_data:/var/lib/postgresql/data

volumes:
  postgres_data:
```

### Key Components

#### Service Configuration
- **Image:** postgres:15 (PostgreSQL version 15)
- **Container Name:** jaffle-postgres
- **Port Mapping:** 5432:5432 (host:container)

#### Environment Variables
- **POSTGRES_USER:** postgres
- **POSTGRES_PASSWORD:** postgres
- **POSTGRES_DB:** jaffle_shop

#### Volumes
- **Seed Script:** Maps `./scripts/seed_postgres.sql` to container initialization
- **Data Volume:** `postgres_data` for persistent data storage

### Usage

Start the PostgreSQL container:

```bash
docker compose up -d postgres
```

This will:
1. Pull the PostgreSQL 15 image if not already present
2. Create a container named `jaffle-postgres`
3. Set up the database with the specified credentials
4. Execute the seed script to populate initial data
5. Expose the database on port 5432

### Connection Details

- **Host:** localhost
- **Port:** 5432
- **Database:** jaffle_shop
- **Username:** postgres
- **Password:** postgres

### Infrastructure Patterns

This configuration demonstrates:
- Containerized database setup
- Environment variable configuration
- Volume mounting for initialization scripts
- Persistent data storage with named volumes
- Port mapping for external access

### Best Practices

- Use specific version tags (postgres:15) for reproducibility
- Separate data persistence with named volumes
- Use environment variables for sensitive configuration
- Initialize databases with seed scripts for consistent testing
