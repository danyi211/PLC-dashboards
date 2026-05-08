# PLC Grafana Dashboards

Grafana dashboards for monitoring PLC data stored in a remote PostgreSQL database.

The dashboards connect to:

| Field    | Value           |
|----------|-----------------|
| Host     | 128.111.19.78   |
| Port     | 5432            |
| Database | plcdb           |
| User     | postgres        |

## Requirements

- [Docker](https://docs.docker.com/get-docker/) with the Compose plugin

## Quick start

```bash
# 1. Clone the repository
git clone <repo-url>
cd PLC-dashboards

# 2. Create your environment file
cp .env.example .env

# 3. Start Grafana
docker compose up -d
```

## Access Grafana

Open **http://localhost:3001** in your browser.

Default credentials (set in `.env`):

| Field    | Value   |
|----------|---------|
| Username | hep     |
| Password | hepuser |

## Stop

```bash
docker compose down
```

## Dashboard files

| File | Description |
|------|-------------|
| `grafana/dashboards/all_parameters.json` | All PLC parameters overview |
| `grafana/dashboards/dmt_dashboard.json`  | DMT subsystem dashboard     |
| `grafana/dashboards/rtd_dashboard.json`  | RTD subsystem dashboard     |
