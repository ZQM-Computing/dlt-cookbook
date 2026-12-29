# dlt Cookbook — load API and file sources into Postgres or DuckDB

<!-- ZQM-START -->
<!-- markdownlint-disable MD033 -->
<p align="center">
  <strong>ZQM Computing — Geospatial Engineering & Scientific Computing</strong><br>
  <a href="https://github.com/ZQM-Computing">ZQM Computing</a>
</p>
<!-- markdownlint-enable MD033 -->
<!-- ZQM-END -->

![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)

## Purpose and scope

A **dlt cookbook** for ELT pipelines from Python into Postgres and DuckDB. Patterns are drawn from the ZQM fleet's dlt 1.31.0 installs (as of Oct 2026; verify against the current fleet) and its USGS demo pipelines (191 rows kept on Node-1 and Node-3). It is intended for Data engineers who load APIs and files into queryable tables with minimal boilerplate. Validate each pattern against your own data, software versions, and operating environment before adopting it.

## Status

**Status:** Active, public — first pattern pass written (design-only, gate 1 target; runtime validation pending). The table below lists what is written; no pattern has been runtime-validated yet.

**What this repository is:** dlt patterns — see the table below.

**What it contributes:** Part of the ZQM Computing geospatial portfolio. The umbrella index for the series is [geospatial-cookbooks](https://github.com/ZQM-Computing/geospatial-cookbooks).

**Standing:** This repository is maintained independently and has no GitHub Actions workflow. Its local layout test checks that documented example paths and repository files exist; it does not execute dlt pipelines, validate Postgres/DuckDB destinations, or establish production readiness.

## Who this is for

Data engineers who load APIs and files into queryable tables with minimal boilerplate.

## Prerequisites

- dlt 1.31.0
- Python 3.11+
- Postgres or DuckDB as a destination

## Quickstart

<badge color="warning">No runtime-validated quickstart</badge>

All four patterns are explicitly design-only and the repository has no GitHub Actions workflow. Pattern 01's script loads ten synthetic earthquake rows into a local DuckDB file, but its exact dlt 1.31.0 dependency resolution and verification query still require confirmation. Review [pattern 01](examples/01-first-pipeline/README.md) before running it. The example uses `write_disposition="replace"` and writes `quakes.duckdb` in the working directory; run only in a disposable directory and delete only that generated file after confirming its identity. Do not infer Postgres, Prefect, or production destination support from the first pattern.

## Patterns

| # | Example | Status | What it demonstrates |
|---|---------|--------|----------------------|
| 01 | [01-first-pipeline](examples/01-first-pipeline/README.md) | Written (design-only) | A first pipeline: source, resource, and destination |
| 02 | [02-postgres-dest](examples/02-postgres-dest/README.md) | Written (design-only) | Loading into Postgres with merge and replace semantics |
| 03 | [03-duckdb-dest](examples/03-duckdb-dest/README.md) | Written (design-only) | Loading into DuckDB for analytical queries |
| 04 | [04-prefect-schedule](examples/04-prefect-schedule/README.md) | Written (design-only) | Scheduling a dlt pipeline under Prefect (see prefect-cookbook) |

## Repository layout

```text
dlt-cookbook/
├── examples/01-first-pipeline/    # first pipeline into DuckDB
├── examples/02-postgres-dest/     # merge and replace semantics
├── examples/03-duckdb-dest/       # analytical queries
├── examples/04-prefect-schedule/  # Prefect flow + deployment
├── README.md
└── LICENSE
```

## Roadmap

- First pattern pass: complete (all 4 patterns, design-only).
- Next: gate-3 runtime validation against the fleet's dlt installs.

## Contributing

A contributing guide lands with the first pattern pass. Report security issues to <zqmcomputing@gmail.com> — please do not open a public issue for those.

## More from this series

- [prefect-cookbook](https://github.com/ZQM-Computing/prefect-cookbook) — Workflow orchestration, schedules, and deployments
- [duckdb-spatial-cookbook](https://github.com/ZQM-Computing/duckdb-spatial-cookbook) — Analytical geospatial SQL with DuckDB Spatial
- [postgis-cookbook](https://github.com/ZQM-Computing/postgis-cookbook) — Spatial indexing, joins & KNN, SRID management, vector tiles

## Validation

The repository has no GitHub Actions workflow. Its local layout test checks documented paths and repository files only; it does not execute dlt, load DuckDB/Postgres, verify row counts, test merge/replace semantics, or run the Prefect schedule. The ten-row example's expected output is documented but remains design-only until a gate-3 runtime run records exact dependency versions and destination results.

## Coordinate reference systems and spatial semantics

Pattern 01's synthetic earthquake rows include fixed longitude/latitude pairs, but no CRS transformation or spatial analysis is performed. Treat those coordinates as fixture values only; confirm longitude/latitude order and WGS 84 semantics before using the schema for real data. Future spatial pipelines must record source CRS/SRID, coordinate order, units, reprojection, and geometry validation separately from dlt's load success.

## Data provenance and licensing

Pattern 01 uses ten fixed synthetic earthquake records (IDs q01–q10); they are not USGS observations. The README separately reports historical fleet demo row counts; those counts are not the expected output of this fixture. Future API/file pipelines must retain source/provider, request time, license, raw response or checksum, schema version, and transformation lineage. Repository code is MIT-licensed; dlt, DuckDB, PostgreSQL adapters, and external datasets retain their own terms.

## Performance and operational limits

No throughput, memory, batch-size, retry, schema-evolution, incremental loading, or production destination benchmark is established. The ten-row fixture is a functional teaching example, not a scale test. Measure extraction rate, load latency, destination write behavior, and recovery from partial loads using representative data before selecting operational settings.

## Security

Keep source API tokens, database URLs, passwords, and private endpoint details outside code and committed profiles. Use environment-based or managed secrets and least-privilege destination roles. Review raw payloads, logs, and exported JSONL for personal or sensitive fields. Validate merge/replace semantics on disposable destinations before applying them to retained datasets. The static layout test does not establish credential safety or destination authorization.

## Relationships

- **Orchestration:** [Prefect cookbook](https://github.com/ZQM-Computing/prefect-cookbook) documents a separately tested synthetic Prefect + dlt + DuckDB path; that does not validate this repository's dlt examples.
- **Destination patterns:** [PostGIS cookbook](https://github.com/ZQM-Computing/postgis-cookbook) and [DuckDB Spatial cookbook](https://github.com/ZQM-Computing/duckdb-spatial-cookbook) cover database destinations and analytical SQL.
- **Visual ingestion:** [NiFi cookbook](https://github.com/ZQM-Computing/nifi-cookbook) documents a separate visual dataflow approach.
- **Documentation relationship:** [geospatial-cookbooks](https://github.com/ZQM-Computing/geospatial-cookbooks) indexes the series.

## Maintenance

Maintained independently by ZQM Computing. The documented target is dlt 1.31.0 with Python 3.11+; the fleet snapshot records Python 3.12 and DuckDB 2.0.0 for the example shape. The exact dependency set and on-disk dataset/table naming remain to confirm. No Actions workflow is configured; run the local layout test explicitly and record any runtime evidence separately.

## License

MIT — see [LICENSE](LICENSE). Third-party software and datasets retain their own terms.

## Additional validation notes

The repository has no GitHub Actions workflow. Its local layout test checks documented paths and repository files only; it does not execute dlt, load DuckDB/Postgres, verify row counts, test merge/replace semantics, or run the Prefect schedule. The ten-row example's expected output is documented but remains design-only until a gate-3 runtime run records exact dependency versions and destination results.

## Additional coordinate-semantics notes

Pattern 01's synthetic earthquake rows include fixed longitude/latitude pairs, but no CRS transformation or spatial analysis is performed. Treat those coordinates as fixture values only; confirm longitude/latitude order and WGS 84 semantics before using the schema for real data. Future spatial pipelines must record source CRS/SRID, coordinate order, units, reprojection, and geometry validation separately from dlt's load success.

## Additional provenance and licensing notes

Pattern 01 uses ten fixed synthetic earthquake records (IDs q01–q10); they are not USGS observations. The README separately reports historical fleet demo row counts; those counts are not the expected output of this fixture. Future API/file pipelines must retain source/provider, request time, license, raw response or checksum, schema version, and transformation lineage. Repository code is MIT-licensed; dlt, DuckDB, PostgreSQL adapters, and external datasets retain their own terms.

## Additional performance limits

No throughput, memory, batch-size, retry, schema-evolution, incremental loading, or production destination benchmark is established. The ten-row fixture is a functional teaching example, not a scale test. Measure extraction rate, load latency, destination write behavior, and recovery from partial loads using representative data before selecting operational settings.

## Additional security notes

Keep source API tokens, database URLs, passwords, and private endpoint details outside code and committed profiles. Use environment-based or managed secrets and least-privilege destination roles. Review raw payloads, logs, and exported JSONL for personal or sensitive fields. Validate merge/replace semantics on disposable destinations before applying them to retained datasets. The static layout test does not establish credential safety or destination authorization.

## Additional repository relationships

- **Orchestration:** [Prefect cookbook](https://github.com/ZQM-Computing/prefect-cookbook) documents a separately tested synthetic Prefect + dlt + DuckDB path; that does not validate this repository's dlt examples.
- **Destination patterns:** [PostGIS cookbook](https://github.com/ZQM-Computing/postgis-cookbook) and [DuckDB Spatial cookbook](https://github.com/ZQM-Computing/duckdb-spatial-cookbook) cover database destinations and analytical SQL.
- **Visual ingestion:** [NiFi cookbook](https://github.com/ZQM-Computing/nifi-cookbook) documents a separate visual dataflow approach.
- **Documentation relationship:** [geospatial-cookbooks](https://github.com/ZQM-Computing/geospatial-cookbooks) indexes the series.

## Additional maintenance notes

Maintained independently by ZQM Computing. The documented target is dlt 1.31.0 with Python 3.11+; the fleet snapshot records Python 3.12 and DuckDB 2.0.0 for the example shape. The exact dependency set and on-disk dataset/table naming remain to confirm. No Actions workflow is configured; run the local layout test explicitly and record any runtime evidence separately.

## Additional license notes

MIT — see [LICENSE](LICENSE). Third-party software and datasets retain their own terms.
