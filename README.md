# ONPE Actas Database Backup

Database snapshot containing voting records (actas) from Peru's National Office of Electoral Processes (ONPE - Oficina Nacional de Procesos Electorales) for the 2026 presidential election.

## Contents

This backup (`onpe_actas_202604202000.backup`) is a PostgreSQL database containing:

### `actas` Table

The main dataset of voting records from polling stations (mesas).

| Column | Type | Description |
|--------|------|-------------|
| `codigo_mesa` | string | Unique identifier for the polling station (mesa) |
| `id_mesa` | integer | Numeric identifier for the mesa |
| `has_data` | boolean | Whether polling station data was successfully retrieved |
| `success` | boolean | Whether the data retrieval operation completed successfully |
| `message` | text | Status or error message from the fetch operation |
| `payload` | jsonb | Full voting data from ONPE for this polling station |
| `fetched_at` | timestamp | When the record was fetched |

### `fetch_errors` Table

Tracks failed fetch attempts for polling stations that could not be retrieved.

| Column | Type | Description |
|--------|------|-------------|
| `codigo_mesa` | string | Unique identifier for the polling station |
| `id_mesa` | integer | Numeric identifier for the mesa |
| `error` | text | Description of the error encountered |
| `attempts` | integer | Number of fetch attempts made |
| `last_at` | timestamp | When the last failed attempt occurred |

## Restoring the Database

### Prerequisites

- PostgreSQL 18+ installed
- psql command-line utility

### Restore Steps

```bash
# Create a new database (optional)
createdb onpe_actas

# Restore from backup
pg_restore --dbname=onpe_actas onpe_actas_202604202000.backup

# Or for verbose output to monitor progress
pg_restore --verbose --dbname=onpe_actas onpe_actas_202604202000.backup
```

### Alternative: Custom Format Restore

If using a custom format backup:

```bash
pg_restore -Fc onpe_actas_202604202000.backup | psql -U postgres -d onpe_actas
```

## Data Source

All data originates from the ONPE public electoral data sources. This database represents a snapshot of voting results aggregated by polling station for analysis and archival purposes.

## Database Size & Statistics

Check the actual backup file for specific record counts and storage requirements.

## License

The underlying electoral data is public domain from ONPE. This backup is provided for research and archival purposes.

---

**Backup Created:** 2026-04-20 20:00 UTC
