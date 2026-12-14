# Benny Wambua

I build data pipelines and warehouses with Python, SQL, DuckDB, Polars, dbt and Docker, with a focus on clean ingestion, clear schemas and tested SQL. I also work on change data capture (CDC), async backends and developer tools.

I'm open to data engineering and analytics internships, junior roles and pipeline projects. I'm based in Nairobi, Kenya.

![Python 3.11+](https://img.shields.io/badge/Python_3.11%2B-24292e?style=flat-square&logo=python&logoColor=white)
![AsyncIO](https://img.shields.io/badge/AsyncIO-24292e?style=flat-square&logo=python&logoColor=white)
![DuckDB](https://img.shields.io/badge/DuckDB-24292e?style=flat-square&logo=duckdb&logoColor=white)
![Polars](https://img.shields.io/badge/Polars-24292e?style=flat-square&logo=polars&logoColor=white)
![dbt](https://img.shields.io/badge/dbt--core-24292e?style=flat-square&logo=dbt&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-24292e?style=flat-square&logo=fastapi&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-24292e?style=flat-square&logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-24292e?style=flat-square&logo=docker&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-24292e?style=flat-square&logo=typescript&logoColor=white)

## Projects

### Stream processing and CDC

- [async-cdc-engine](https://github.com/BenWam254/async-cdc-engine): reads CDC log events with AsyncIO and applies the changes to state without blocking the event loop.
- [data-stream-pipeline](https://github.com/BenWam254/data-stream-pipeline): takes data in through FastAPI, transforms it with Polars LazyFrames and writes it to DuckDB.
- [scraper-engine](https://github.com/BenWam254/scraper-engine) and [scraper_tracker](https://github.com/BenWam254/scraper_tracker): async crawlers built on Crawl4AI that save their crawl state in SQLite and DuckDB.

### Analytics

- [analytics-dbt-duckdb](https://github.com/BenWam254/analytics-dbt-duckdb): dbt models that run on DuckDB, with no warehouse server to manage.
- [local-elt-pipeline](https://github.com/BenWam254/local-elt-pipeline): a full ELT pipeline in Docker Compose that starts with one command.

### Data quality and monitoring

- [schema-guard](https://github.com/BenWam254/schema-guard): checks incoming JSON against a schema contract before it is stored.
- [data-ops-dashboard](https://github.com/BenWam254/data-ops-dashboard): a dashboard for pipeline health and latency.

## Design notes

### async-cdc-engine

- I used AsyncIO instead of threads because the work is mostly waiting: reading log events from a socket and making small state updates. One event loop avoids the memory cost of extra threads, GIL contention and locks around shared state. Any CPU-heavy step goes to an executor so it doesn't stall the loop.
- Changes are applied in log order, one at a time per stream, so a replay after reconnecting gives the same result.
- The trade-off: one blocking call in a handler stalls every consumer, so handlers must never block.

### schema-guard

- Records are checked before they are loaded. Bad ones are rejected or quarantined so they don't corrupt tables downstream.
- A changed or missing field is caught on the record that has it, instead of showing up later as a failed batch.
- The trade-off: checking every record costs CPU. I accept that to catch schema drift early.

### analytics-dbt-duckdb

- DuckDB runs inside the dbt process against local files, so there is no server, connection pool or network delay.
- It stores data by column, so aggregations on wide tables read only the columns they need.
- It can read Parquet and Arrow data without making extra copies between stages.
- The trade-off: DuckDB suits a single writer. For many concurrent writers and transactional work, I use PostgreSQL.

### data-stream-pipeline

- I chose Polars LazyFrames over Pandas because Polars plans the whole query and optimizes it before running, for example by reading only the columns and rows it needs. Pandas runs each step immediately and keeps the intermediate results in memory.
- FastAPI handles incoming data because it is async and shares the event loop with the rest of the pipeline.
- DuckDB stores the output, so it can be queried right away without a separate load step.

## Stack

| Area | Tools |
| --- | --- |
| Languages | Python 3.11+, SQL, TypeScript, JavaScript (ES6+), HTML5, CSS3 |
| Async and ingestion | AsyncIO, FastAPI, Crawl4AI |
| Analytics and databases | DuckDB, Polars, dbt-core, PostgreSQL, SQLite |
| Infrastructure | Docker, Docker Compose, WSL (Ubuntu), Git, Vercel |
| Frontend | Next.js (App Router), React, Tailwind CSS |

## Client work

I run Forge Digital Solutions, a design and development studio. I build web interfaces with Next.js, React and Tailwind, deployed on Vercel, as well as data automation and API integrations.

## Contact

- Site: [benwam.vercel.app](https://benwam.vercel.app/)
- LinkedIn: [in/wambuabenny-007](https://www.linkedin.com/in/wambuabenny-007)
- GitHub: [github.com/BenWam254](https://github.com/BenWam254)
