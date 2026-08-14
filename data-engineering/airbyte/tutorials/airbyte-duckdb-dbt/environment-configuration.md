# Environment Configuration Template

**Source:** `C:\Users\Sasidhar_Mopuru\airbyte-duckdb-dbt-local\.env.example`
**Migration Date:** August 14, 2026
**Original Repository:** airbyte-duckdb-dbt-local
**Knowledge Type:** Configuration Management, Environment Setup
**Priority:** P1 (Must Preserve)
**Knowledge Value:** 7/10

---

## Environment Variables Template

Copy this file to `.env` and adjust values as needed for your local environment.

### Configuration Template

```bash
# Copy to .env and adjust if needed
POSTGRES_HOST=localhost
POSTGRES_PORT=5432
POSTGRES_USER=postgres
POSTGRES_PASSWORD=postgres
POSTGRES_DB=jaffle_shop
DUCKDB_PATH=./data/jaffle.duckdb
```

### Environment Variables

#### PostgreSQL Configuration
- **POSTGRES_HOST:** Database host (default: localhost)
- **POSTGRES_PORT:** Database port (default: 5432)
- **POSTGRES_USER:** Database username (default: postgres)
- **POSTGRES_PASSWORD:** Database password (default: postgres)
- **POSTGRES_DB:** Database name (default: jaffle_shop)

#### DuckDB Configuration
- **DUCKDB_PATH:** Path to DuckDB database file (default: ./data/jaffle.duckdb)

### Setup Instructions

1. Copy the example file:
   ```bash
   cp .env.example .env
   ```

2. Edit the `.env` file with your specific configuration:
   ```bash
   # Edit with your preferred editor
   nano .env
   # or
   vim .env
   ```

3. Ensure the `.env` file is excluded from version control (already in `.gitignore`)

### Configuration Management Best Practices

- **Security:** Never commit `.env` files with sensitive credentials
- **Documentation:** Use `.env.example` to document required variables
- **Validation:** Validate environment variables before application startup
- **Defaults:** Provide sensible defaults in application code
- **Separation:** Separate development, staging, and production configurations

### Usage in Applications

Load environment variables in your application:

```python
import os
from dotenv import load_dotenv

# Load environment variables from .env file
load_dotenv()

# Access configuration
postgres_host = os.getenv('POSTGRES_HOST', 'localhost')
postgres_port = os.getenv('POSTGRES_PORT', '5432')
duckdb_path = os.getenv('DUCKDB_PATH', './data/jaffle.duckdb')
```

### Docker Integration

For Docker Compose integration, reference environment variables:

```yaml
services:
  app:
    environment:
      - POSTGRES_HOST=${POSTGRES_HOST}
      - POSTGRES_PORT=${POSTGRES_PORT}
      - POSTGRES_USER=${POSTGRES_USER}
      - POSTGRES_PASSWORD=${POSTGRES_PASSWORD}
      - POSTGRES_DB=${POSTGRES_DB}
      - DUCKDB_PATH=${DUCKDB_PATH}
```

### Environment-Specific Configurations

Create different `.env` files for different environments:

- `.env` - Local development
- `.env.staging` - Staging environment
- `.env.production` - Production environment

Load specific environment file:

```bash
# Load staging environment
load_dotenv('.env.staging')
```

### Validation

Validate required environment variables:

```python
def validate_env():
    required_vars = ['POSTGRES_HOST', 'POSTGRES_PORT', 'POSTGRES_USER', 
                    'POSTGRES_PASSWORD', 'POSTGRES_DB', 'DUCKDB_PATH']
    missing = [var for var in required_vars if not os.getenv(var)]
    if missing:
        raise ValueError(f"Missing required environment variables: {missing}")
```

This configuration management approach ensures:
- **Security:** Credentials are not committed to version control
- **Flexibility:** Easy to switch between environments
- **Documentation:** Clear documentation of required configuration
- **Validation:** Early detection of missing configuration
