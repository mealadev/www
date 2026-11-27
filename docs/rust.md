---
layout: docs
title: Rust Edge CLI & Library
description: Single-binary MAVLink .tlog parser, Parquet + SQLite normalizer, and companion-computer server uploader.
---

## Build from Source

```bash
git clone https://github.com/mealadev/meala-rs.git
cd meala-rs
cargo test
cargo build --release
```

The compiled `./target/release/meala-rs` binary requires zero Python or Julia runtime dependencies, making it ideal for Raspberry Pi, NVIDIA Jetson, and CubePilot companion boards.

## CLI Examples

```bash
# Seed local demo SQLite + Parquet store
./target/release/meala-rs seed

# Query cold-weather anomaly flights from SQLite
./target/release/meala-rs query --max-temp -18 --alerts

# Parse a MAVLink .tlog into canonical Snappy Parquet + SQLite
./target/release/meala-rs ingest flight_042.tlog \
  --flight-id FLT-2026-0601 \
  --vehicle TailSitter-VTOL-01 \
  --stack ArduPilot \
  --temp-c -12.4

# Inspect Parquet summary statistics
./target/release/meala-rs inspect FLT-2026-0601

# Push a flight log directly to a self-hosted mealadev/meala server
./target/release/meala-rs push flight_042.tlog \
  --server http://localhost:8000 \
  --api-key change_me_org_ingestion_key
```
