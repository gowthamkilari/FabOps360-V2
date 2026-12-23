# FabOps360 V2

**Industrial automation and manufacturing operations portfolio project — Gowtham Kilari**

[![FabOps verification](https://github.com/gowthamkilari/FabOps360-V2/actions/workflows/ci.yml/badge.svg)](https://github.com/gowthamkilari/FabOps360-V2/actions/workflows/ci.yml)

FabOps360 V2 connects MES shift reporting, equipment telemetry, troubleshooting, operational excellence and equipment qualification workflows through an authenticated Python/FastAPI gateway and four independently persisted services.

## Download the complete project

[Download FabOps360 V2 source, tests, synthetic data and documentation](./FabOps360_V2.zip). Extract the archive before running. The original archive contains all 37 project files, including the full source tree, Docker Compose configuration, README, API and deployment documentation.

## Features

- MES shift records, OEE and downtime analysis, incident and root-cause analysis workflows.
- Read-only Modbus TCP lab fixture, edge integration, telemetry ingestion, anomaly detection and duplicate-safe replay.
- Equipment qualification stage gates: FAT, SAT, IQ, OQ and PQ; change tracking and audit history.
- Energy intensity, energy forecasts, investment ROI/NPV, CAPEX/OPEX analysis and approvals.
- Role-based gateway access, scoped internal tokens, isolated service databases and versioned updates.

## Architecture

Browser workbench → Gateway → Operations, Telemetry, Edge and Portfolio services → independent SQLite databases for local runs (PostgreSQL configuration for Docker Compose).

## Run locally

Requirements: Python 3.12+, npm/Node.js optional for syntax verification.

    unzip FabOps360_V2.zip
    cd FabOps360_V2
    python -m venv .venv
    source .venv/bin/activate
    python -m pip install -r requirements.txt
    python scripts/configure.py
    python scripts/run_local.py

Open http://127.0.0.1:8080 and use the randomly generated local account credentials. Never commit the generated .env. The dashboard starts empty. In a second terminal, import the provided synthetic telemetry:

    python scripts/import_telemetry.py data/pilot_telemetry.csv

## Verification

    python -m unittest discover -v
    python -m compileall -q fabops scripts
    node --check fabops/web/app.js

Seven local system test groups passed on 23 December 2026. Tests exercise five isolated live HTTP processes, four temporary SQLite databases, and a synthetic Modbus TCP fixture. GitHub Actions validates the ZIP checksum, unpacks the project, runs the tests and checks Docker Compose configuration. The workflow has read-only repository permissions.

The supplied Docker Compose configuration supports a local five-service stack backed by four PostgreSQL databases. Actual Docker/PostgreSQL operation and physical hardware commissioning are not verified; see docs/DEPLOYMENT.md, docs/VERIFICATION.md and docs/INDUSTRIAL_LAB.md inside the archive.

## Scope

An AI-assisted standalone engineering portfolio lab using synthetic data, inspired by manufacturing automation requirements. It is not a Micron implementation, paid industrial experience, production deployment, or a machine-control system. Hardware signals are read-only; no PLC writes or safety interlocks are implemented.
