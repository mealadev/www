---
layout: docs
title: Overview & Concepts
description: How Meala standardizes heterogeneous UAV telemetry into SQL-queryable Apache Parquet datasets across Docker, Python, Julia, and Rust.
---

## Why Meala Exists

Small UAV engineering teams often lose critical flight logs across personal laptops, overwritten SD cards, and unindexed cloud folders. When an aircraft experiences an intermittent failure—such as an electrolytic capacitor losing capacitance at `-20°C`—manually opening hundreds of binary logs one by one is slow and error-prone.

Meala solves this by separating **flight summary metadata** from **high-frequency time-series streams**:

1. **Summary Metadata (PostgreSQL / SQLite):** One row per flight containing vehicle ID, battery UID, pilot, controller parameters (`JSONB` / `JSON`), anomaly flags, and historical takeoff weather.
2. **Normalized Telemetry (Apache Parquet):** Every log (`.bin`, `.ulg`, `.tlog`, `.bbl`, `.csv`) is normalized into a canonical SI-unit schema and saved as a Snappy-compressed `.parquet` file—reducing storage size by 70–85% and enabling millisecond column-selective loading.

## Polyglot Ecosystem

Because all four Meala repositories share the exact same SQL + Apache Parquet data contract, you can ingest a flight with one tool and analyze it with another:

* **[Self-Hosted Server (`mealadev/meala`)](/docs/self-hosted/):** Multi-user Docker Compose deployment (`PostgreSQL 16` + `FastAPI` + `Nginx`) with prebuilt `ghcr.io` container images and a web overlay dashboard.
* **[Jupyter & Python (`mealadev/meala-jupyter`)](/docs/jupyter/):** Local-first SQLite + Pandas + SciPy forensics toolkit with the `meala-ingest` CLI.
* **[Julia GNC & Spectral (`mealadev/meala-julia`)](/docs/julia/):** Native `MealaCore.jl` package for `DataFrames.jl` queries and `DSP.jl` Welch PSD vibration analysis.
* **[Rust Edge CLI (`mealadev/meala-rs`)](/docs/rust/):** Single-binary MAVLink `.tlog` ingestor, CLI query engine, and companion-computer uploader (`meala-rs push`).
* **[Canonical Parquet Schema](/docs/schema/):** Standardized column names, Arrow/Parquet types, and SI units shared across every toolkit.
