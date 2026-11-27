---
layout: docs
title: Self-Hosted Server Quickstart
description: Deploy Meala with Docker Compose using prebuilt GitHub Container Registry (GHCR) images.
---

## Prerequisites

* Docker Engine 24+ and Docker Compose v2
* At least 2 GB RAM and disk storage for raw binary logs + compressed Parquet files

## 1. Clone & Configure

```bash
git clone https://github.com/mealadev/meala.git
cd meala
cp .env.example .env
```

Edit `.env` to set your database credentials, organization ingestion API key (`ORG_API_KEY`), and optional image tag (`MEALA_VERSION=latest` or `0.1.0`).

## 2. Launch the Stack (Prebuilt GHCR Images)

```bash
docker compose up -d
```

This pulls prebuilt container images from `ghcr.io/mealadev` and starts three services:

* **`meala-web` (`ghcr.io/mealadev/meala-web` at `http://localhost:8080`):** Multi-user dark-mode web dashboard for uploading, filtering, and overlaying up to 4 flight logs.
* **`meala-api` (`ghcr.io/mealadev/meala-api` at `http://localhost:8000`):** FastAPI ingestion and query service with OpenAPI Swagger docs at `/docs`.
* **`meala-postgres` (`postgres:16-alpine`):** PostgreSQL 16 database storing indexed flight rows, takeoff weather, and controller parameters (`JSONB`).

*(Prefer building locally from source? Run `docker compose up --build -d` instead.)*

## 3. Automated Hardware / CLI Upload

Any ground station script, Rust edge binary (`meala-rs push`), or onboard ESP32-S3 Wi-Fi bridge can push logs directly over HTTP:

```bash
curl -X POST http://localhost:8000/api/v1/flights/upload \
  -H "X-API-Key: your_org_api_key" \
  -F "file=@flight_042.bin" \
  -F "vehicle_uid=TailSitter-VTOL-01" \
  -F "battery_uid=BAT-6S-009" \
  -F "autopilot_type=ArduPilot" \
  -F "pilot=Brandon"
```
