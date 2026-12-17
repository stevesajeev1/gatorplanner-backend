# GatorPlanner Backend

Backend for [GatorPlanner](https://gatorplanner.com/), a tool to help you plan your degree at UF.

Go REST API built with the [Chi](https://go-chi.io/) router and [Huma](https://huma.rocks/) for automatically generated OpenAPI docs.

🔗 [Documentation](https://api.gatorplanner.com/docs)

**Related Projects**:
- [Frontend](https://github.com/stevesajeev1/gatorplanner-frontend)
- [Infrastructure](https://github.com/stevesajeev1/gatorplanner-infra)

## Quickstart

1. Install [Docker Compose](https://docs.docker.com/compose/).

2. Install Go tools.
```console
$ cd api
api $ go install .
```

2. Run migrations (first time or after updates).
```console
$ cd api
api $ make migrate-up
```

3. Setup environment.
```console
$ cp api/.env.example api/.env
$ cp jobs/.env.example jobs/.env
$ cp optimizer/.env.example optimizer/.env
```

4. Start!
```console
$ docker compose up
```

5. Initialize Elasticsearch indexes (first time or after updates).
```console
$ cd elasticsearch
elasticsearch $ ELASTICSEARCH_URL=<URL> sh init.sh
```

### Data

Scrapers for data are found in `jobs/`.

To scrape course data:
```console
usage: scrape_uf.py [-h] [--authenticated] [--database-url DATABASE_URL] {spring,summer,fall} year

Ingest UF course data into PostgreSQL.

positional arguments:
  {spring,summer,fall}  Term to ingest: spring, summer, or fall
  year                  Two-digit year, e.g. 26 for 2026

options:
  -h, --help            show this help message and exit
  --authenticated       Makes authenticated requests, requires ONEUF_SESSION to be set. Defaults to False.
  --database-url DATABASE_URL
                        PostgreSQL connection URL. Defaults to DATABASE_URL.
```

To scrape building data:
```console
usage: scrape_buildings.py [-h] [--database-url DATABASE_URL]

Ingest building data into PostgreSQL.

options:
  -h, --help            show this help message and exit
  --database-url DATABASE_URL
                        PostgreSQL connection URL. Defaults to DATABASE_URL.
```

To scrape instructor data:
```console
usage: scrape_rmp.py [-h] [--database-url DATABASE_URL] [--school-id SCHOOL_ID]

Ingest RMP data into PostgreSQL.

options:
  -h, --help            show this help message and exit
  --database-url DATABASE_URL
                        PostgreSQL connection URL. Defaults to DATABASE_URL.
  --school-id SCHOOL_ID
                        RMP School ID. Defaults to RMP_SCHOOL_ID.
```

To sync Elasticsearch after scraping:
```console
usage: sync-elasticsearch.py [-h] [--database-url DATABASE_URL] [--elasticsearch-url ELASTICSEARCH_URL] {spring,summer,fall} year                                 
                 
Sync Elasticsearch.

positional arguments:
  {spring,summer,fall}  Term to ingest: spring, summer, or fall
  year                  Two-digit year, e.g. 26 for 2026

options:
  -h, --help            show this help message and exit
  --database-url DATABASE_URL
                        PostgreSQL connection URL. Defaults to DATABASE_URL.
  --elasticsearch-url ELASTICSEARCH_URL
                        Elasticsearch URL. Defaults to ELASTICSEARCH_URL.
```

## Overview

```mermaid
flowchart TD
    subgraph Ingestion["Data Ingestion"]
        Scrapers["Scrapers"]
        Postgres[("PostgreSQL")]
        Scrapers -->|Ingest data| Postgres
    end

    subgraph Sync["Search Indexing"]
        SyncJob["Elasticsearch Sync Job"]
        Elasticsearch[("Elasticsearch")]
        Postgres -->|Read data| SyncJob
        SyncJob -->|Index data| Elasticsearch
    end

    subgraph Application["Application"]
        API["Go API"]
        Redis[("Redis")]
        Optimizer["Python Optimizer"]

        API -->|Requests| Redis
        Redis -->|Forward requests| Optimizer
    end

    Postgres -->|Queries| API
    Elasticsearch -->|Searches| API
    Optimizer -->|Schedule results| API

    classDef service fill:#2563eb,color:#fff,stroke:#1d4ed8
    classDef database fill:#0f766e,color:#fff,stroke:#115e59
    classDef job fill:#7c3aed,color:#fff,stroke:#6d28d9

    class API,Optimizer service
    class Postgres,Elasticsearch,Redis database
    class Scrapers,SyncJob job
```

Data is scraped for courses from the [UF API](https://github.com/Rolstenhouse/uf_api) and for instructors from [Rate My Professors](https://www.ratemyprofessors.com/) using scheduled Python jobs in `jobs/`.

Schedules are optimized using a separate Optimizer [gRPC](https://grpc.io/) service found in `optimizer/`. The Optimizer module uses [Google OR-Tools](https://developers.google.com/optimization) CP-SAT solver to generate the schedules, caching results in [Redis](https://redis.io/).

`elasticsearch/` stores Elasticsearch indexes.

## Development

For local development, the API is automatically hot-reloaded using [Air](https://github.com/air-verse/air).

Postgres as a local container is used as the database. [Goose](https://pressly.github.io/goose/) is used to manage migrations and [sqlc](https://sqlc.dev/) is used to automatically generate type-safe Go bindings from queries.

### Migrations

To create a migration:
```console
$ cd api
api $ make migrate-create name=<NAME>
```

### Queries

To generate bindings:
```console
$ cd api
api $ make generate-sql
```

### Protobuf

[Buf](https://buf.build/docs/bsr/generated-sdks/go/) is used to generate Go bindings:
```console
$ cd api
api $ make generate-proto
```

[betterproto2](https://github.com/betterproto/python-betterproto2) is used to generate Python bindings:
```console
$ cd optimizer
optimizer $ make generate
```

### Linting/Formatting

Linting/Formatting is required in order to pass CI.

Go API:
```console
$ cd api
api $ make lint-fix && make fmt
```

Protobuf:
```console
$ cd api
api $ make lint-proto && make fmt-proto
```

Jobs:
```console
$ cd jobs
jobs $ make lint-fix && make fmt
```

Optimizer:
```console
$ cd optimizer
optimizer $ make lint-fix && make fmt
```

### Testing

Tests must succeed in order to pass CI.

Go API:
```console
$ cd api
api $ make test
```

## Deployment

Changes are automatically deployed once successfully merged into `main`. Docker images are automatically created and published to the [GHCR registry](https://github.com/stevesajeev1?tab=packages&repo_name=gatorplanner-backend) and are automatically pulled and updated on the server through SSH.