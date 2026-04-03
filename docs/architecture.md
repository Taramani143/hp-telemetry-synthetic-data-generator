# Synthetic Telemetry Data Generator Architecture

## Overview
This architecture orchestrates the dynamic conversion of sample telemetry JSON configurations into a fully interleaved, 50-schema 20GB dataset required for lossless compression analytics.

## Core Pipelines

### 1. Data-Driven Schema Engine
Instead of manually typing telemetry definitions, this pipeline runs a pre-computation step across baseline data payloads:
- Identifies JSON-in-string blocks mechanically.
- Tallies property prefix counts (`coffeeMachine_`, `brew_`, `roast_`).
- Generates 50 distinct permutations via stochastic node dropping and duplication while protecting key prefixes.

### 2. Output & File Management
Using bounded generators, memory footprints run flawlessly under ~200MB Python constraints:
- Evaluates total target megabytes globally.
- Splices execution limits into native 1GB flat files (`part_00.jsonl` -> `part_19.jsonl`).
- Handles local warm-ups structurally requiring 100% schema rendering prior to massive scale looping.

### 3. Reproducibility & State Governance
A `RandomProvider` overrides OS-state ensuring the exact identical bytes are generated on identical seeds (Seed 42).
The `DeviceState` system captures logical device associations logically matching synthetic MACs/UUIDs exactly identically across sub-elements.
