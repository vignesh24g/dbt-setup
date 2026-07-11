# dbt + Databricks Setup

This repository contains a simple dbt project configured to run against Databricks from a VS Code Dev Container environment.

## 🚀 Environment setup

The project uses a containerized development environment defined in [.devcontainer/devcontainer.json](.devcontainer/devcontainer.json).

### Dev Container / Docker details
- Base image: `mcr.microsoft.com/devcontainers/python:3.11`
- Post-create step installs:
  - `dbt-core`
  - `dbt-databricks`
  - `dbt-postgres`

This gives us a clean Python + dbt environment without needing to install dependencies manually on the host machine.

## 🔑 Databricks values used

The dbt profile in [profiles.yml](profiles.yml) was configured with the following Databricks details:

- Host: your Databricks workspace host
- HTTP path: your SQL warehouse HTTP path
- Catalog: `workspace`
- Schema: `default`
- Token: loaded securely from an environment variable

These values are what connect dbt to your Databricks SQL warehouse.

## ⚙️ Environment variables

The project relies on these environment variables:

- `DATABRICKS_TOKEN` → your Databricks personal access token
- `DBT_PROFILES_DIR` → points dbt to the repo root where [profiles.yml](profiles.yml) lives

Example:

```bash
export DBT_PROFILES_DIR=/workspaces/dbt-setup
export DATABRICKS_TOKEN="your-databricks-token"
```

## 🧩 How the dbt profile was set up

The project profile is defined in [profiles.yml](profiles.yml) and uses a Databricks target named `dev`.

Key configuration points:
- `type: databricks`
- `host` points to your Databricks workspace
- `http_path` points to the SQL warehouse
- `token` is read using `{{ env_var('DATABRICKS_TOKEN') }}`

## ▶️ How to run the model

From the repository root:

```bash
export DBT_PROFILES_DIR=/workspaces/dbt-setup
export DATABRICKS_TOKEN="your-databricks-token"

cd dbt_exp
dbt debug
dbt run
```

### What happens during the run
- dbt connects to Databricks using the profile settings
- The models in [dbt_exp/models/example](dbt_exp/models/example) are compiled and executed
- Results are written to the configured Databricks target schema

## 📁 Project structure

- [dbt_exp/](dbt_exp/) → main dbt project folder
- [profiles.yml](profiles.yml) → dbt connection settings
- [dbt_exp/models/example](dbt_exp/models/example) → example dbt models

## ✅ Notes

If you open this repo in the provided Dev Container, the required dbt packages are installed automatically, so you only need to set the environment variables and run the commands above.