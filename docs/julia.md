---
layout: docs
title: Julia GNC & Spectral Toolkit
description: Query SQLite flight metadata, load column-selective Apache Parquet streams into DataFrames.jl, and run Welch PSD analysis with DSP.jl.
---

## Installation

```bash
git clone https://github.com/mealadev/meala-julia.git
cd meala-julia
julia --project=. -e 'using Pkg; Pkg.instantiate(); Pkg.test()'
```

## Example Workflow (`MealaCore.jl`)

Point `TelemetryStore` at any existing Meala `data/` directory (including stores created by `meala-jupyter` or `meala-rs`) to analyze flights natively in Julia with zero format conversion:

```julia
using MealaCore, DataFrames

store = TelemetryStore("./data")
seed_demo_store!(store)

# 1. Query SQLite flight index
cold_alerts = query_flights(store; max_temp_c = -18.0, only_alerts = true)

# 2. Stream only selected Parquet columns into a typed DataFrame
df = load_series(store, "FLT-2019-0114"; columns = [:vbat_v, :vibe_z])

# 3. Run Welch power spectral density (PSD) vibration analysis via DSP.jl
psd = compute_vibration_psd(df; signal_col = :vibe_z)
println("Sampling rate: ", psd.fs_hz, " Hz | Peak PSD: ", maximum(psd.power))
```

## CLI CSV Ingestion

```bash
julia scripts/ingest_csv.jl flight_042.csv FLT-2026-0601 TailSitter-VTOL-01 ArduPilot -12.4
```
