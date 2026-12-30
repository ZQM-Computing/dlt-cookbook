# Installation and runtime prerequisites

## Current scope

The README targets dlt 1.31.0 and Python 3.11+. All four patterns remain design-only. Pattern 01 writes ten synthetic rows to a local DuckDB file using replace semantics; run only in a disposable working directory. This is not evidence of Postgres or Prefect integration.

## Create an isolated Python environment

Linux/macOS:

```bash
python3.11 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install "dlt[duckdb]==1.31.0"
python -c "import dlt; print(dlt.__version__)"
```

Windows PowerShell:

```powershell
py -3.11 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install "dlt[duckdb]==1.31.0"
python -c "import dlt; print(dlt.__version__)"
```

This is an isolated package setup, not a claim that the examples are runtime-tested. Before publishing a reproducible install, pin the resolved DuckDB version and all optional adapters in a lockfile and add clean-environment execution evidence.

## Optional destinations

PostgreSQL requires a separately provisioned disposable database and the dlt Postgres destination dependencies. Prefect scheduling is a separate service/integration (see Prefect cookbook). Do not point test runs at shared or production destinations. Review source licenses and use synthetic data for the first pass.

**Status: dlt 1.31.0 isolated setup documented; pipeline examples and destinations remain runtime-unverified.**
