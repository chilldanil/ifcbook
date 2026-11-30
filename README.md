<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/hero-dark.png" />
  <source media="(prefers-color-scheme: light)" srcset="docs/assets/hero-light.png" />
  <img alt="IFC Book — Deterministic IFC to architectural drawing book pipeline" src="docs/assets/hero-light.png" width="100%" />
</picture>

<br />
<br />

[![Determinism Gate](https://github.com/chilldanil/ifcbook/actions/workflows/determinism.yml/badge.svg)](https://github.com/chilldanil/ifcbook/actions/workflows/determinism.yml)
![Python](https://img.shields.io/badge/Python-3.9%2B-0f172a?style=flat-square&logo=python&logoColor=38bdf8)
![Geometry](https://img.shields.io/badge/Geometry-OCCT%20%7C%20IfcOpenShell-0284c7?style=flat-square)
![Output](https://img.shields.io/badge/Output-DIN%2FISO%20SVG%20%E2%86%92%20PDF-b45309?style=flat-square)
[![License: MIT](https://img.shields.io/badge/License-MIT-475569?style=flat-square)](LICENSE)

<br />

[Overview](#overview) · [Pipeline](#pipeline) · [Quick Start](#quick-start) · [Bundle Replay & Presets](#bundle-replay--office-presets) · [QA Gates](#qa-gates--benchmarking) · [Docs](#documentation)

</div>

---

## Overview

**IFC Book** is a deterministic Python pipeline that converts **IFC building models** into structured architectural drawing sets — cover sheets, sheet indexes, storey floor plans, N/E/S/W elevations, and capability-driven schedules — rendered **SVG-first** and compiled into a byte-identical `book.pdf`.

Built around a **replaceable geometry kernel** (`CompositeGeometryBackend` with OpenCASCADE BRep sectioning, IfcOpenShell floor-plan serialization, and mesh-footprint fallback), the pipeline runs cleanly even with zero third-party dependencies for SPF scanning and bundle replay, and progressively unlocks richer geometry as `ifcopenshell` and `pythonocc-core` are installed.

### Core Capabilities

| Area | What's implemented |
| :--- | :--- |
| **Typed Linework Model** | Explicit `LineKind` (`CUT` / `PROJECTED` / `HIDDEN` / `OUTLINE`) and `LineweightClass` (`HEAVY` / `MEDIUM` / `LIGHT` / `FINE`) driven by JSON DIN/ISO style profiles. |
| **Multi-Tier Geometry Kernel** | Exact OCCT BRep section cuts with per-element wall-clock budgets, owned projection + HLR hidden-line extraction (Phase 3C), triangulated silhouette elevations, and deterministic fallback telemetry. |
| **Semantic Feature Overlays** | IFC-anchored door symbols with swing arcs (`OperationType`), stair `UP` arrows, and room tags (`sequential` / `numeric` / `ifc_name` / `keyed_legend`) with collision avoidance. |
| **Bundle Replay & Office Presets** | Re-render cached typed linework across built-in presets (`presentation`, `permit_set`, `coordination`) and prove geometry-hash equivalence without reopening large IFC files. |
| **Capability-Driven Schedules** | Automatically generates space, opening (`IfcDoor`/`IfcWindow`), circulation (`IfcStair`/`IfcRamp`), and structural element schedules strictly from entities present in the model. |
| **Byte-Identical Determinism & QA Gates** | CI-enforced byte-identical SVG, PDF, and manifest outputs plus machine-readable `--runtime-gate`, `--overlay-gate`, and `--plan-next` checks. |

---

## Pipeline

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/assets/pipeline-dark.png" />
    <source media="(prefers-color-scheme: light)" srcset="docs/assets/pipeline-light.png" />
    <img alt="Deterministic IFC to Drawing Book Pipeline diagram" src="docs/assets/pipeline-light.png" width="100%" />
  </picture>
</p>

---

## Quick Start

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -e ".[ifc,dev]"         # or `pip install -e ".[dev]"` for SPF-only / replay mode
```

### Generate a Drawing Book

```bash
# Run full pipeline on an IFC file
python -m ifc_book_prototype path/to/model.ifc --out out/demo

# Launch the desktop Tkinter UI (supports IFC runs, bundle replay, and QA gates)
python -m ifc_book_prototype.ui
```

### Run Tests

```bash
pytest tests/ -q -m "not slow"
```

---

## Bundle Replay & Office Presets

For large professional BIM models, replay a generated bundle or restyle cached typed linework under a different office standard **without reopening the IFC**:

```bash
# List available built-in office profiles
python -m ifc_book_prototype.cli --list-profiles

# Re-render cached linework with an office preset (presentation | permit_set | coordination)
python -m ifc_book_prototype.cli \
  --bundle out/demo \
  --out out/demo_presentation \
  --bundle-rerender-linework \
  --profile presentation

# Prove identical geometry hash produces styled profile variants (writes JSON + Markdown diff)
python -m ifc_book_prototype.cli \
  --compare-profiles out/demo \
  --profiles presentation,permit_set,coordination \
  --compare-sheet A-102 \
  --out out/profile_compare
```

---

## QA Gates & Benchmarking

<details>
<summary><strong>Runtime Gate, Overlay Gate, OCCT Benchmark &amp; Phase 3B/3C Profiles</strong></summary>

<br />

**Runtime acceptance gate** (emits `RUNTIME_GATE_JSON=<json>` for CI, exits non-zero on threshold violations):

```bash
python -m ifc_book_prototype.cli \
  --runtime-gate out/job-001 \
  --max-fallback-event-rate 0.20 \
  --max-timeout-events-total 0 \
  --min-occt-coverage-rate 0.50 \
  --min-hidden-lines-total 100 \
  --min-hidden-line-ratio 0.05
```

**Overlay QA gate** (verifies rendered SVG overlay counts match `metadata/view_geometry.json` anchors):

```bash
python -m ifc_book_prototype.cli --overlay-gate out/profile_compare/coordination
```

**Multi-sample OCCT validation & next-step dashboard:**

```bash
bash scripts/run_occt_validation.sh
python -m ifc_book_prototype.benchmark out/occt_validation --strict-gate
```

**Opt-in geometry profiles:**

| Profile | Description |
| :--- | :--- |
| `din_iso_arch_floor_plan_v2_phase3b.json` | Expands `cut_classes` to `IfcColumn`, `IfcBeam`, `IfcMember` |
| `din_iso_arch_floor_plan_v3_phase3c_owned_projection.json` | Suppresses serializer projection; uses owned OCCT projected edges |
| `din_iso_arch_floor_plan_v3_phase3c_owned_projection_hidden.json` | Owned projection + best-effort HLR hidden-line extraction |
| `din_iso_arch_floor_plan_v1_office_overlay_demo.json` | Demonstrates profile-driven feature toggles & room-label policies |

</details>

<details>
<summary><strong>Output Bundle Structure</strong></summary>

<br />

```text
out/demo/
├── book.pdf                           # Canonical PDF compiled from sheet SVGs
├── manifest.json                      # Deterministic run manifest & cache keys
├── metadata/
│   ├── preflight.json                 # Schema, entity counts & scanner diagnostics
│   ├── normalized_model.json          # Canonical storeys & semantic inventory
│   ├── view_manifest.json             # Planned floor plans & N/E/S/W elevations
│   ├── view_geometry.json             # Serialized typed linework & feature anchors
│   └── geometry_runtime_summary.json  # Per-backend usage & fallback telemetry
└── sheets/
    ├── A-000_cover.svg
    ├── A-001_index.svg
    ├── A-101_ground_floor.svg
    └── A-201_north_elevation.svg
```

</details>

---

## Documentation

| Document | Scope |
| :--- | :--- |
| [docs/PROJECT_STATUS.md](docs/PROJECT_STATUS.md) | Implementation snapshot across core pipeline, OCCT, overlays, and schedules |
| [docs/NEXT_FEATURE_PLAN.md](docs/NEXT_FEATURE_PLAN.md) | Upcoming architectural drafting milestones |
| [docs/PHASE3A_VALIDATION.md](docs/PHASE3A_VALIDATION.md) | Measured OCCT fallback & runtime validation record |
| [docs/research/ifc_to_drawing_book_research.md](docs/research/ifc_to_drawing_book_research.md) | Original technical research report & design rationale |
| [ifc_book_prototype/geometry_backend.py](ifc_book_prototype/geometry_backend.py) | Pluggable geometry backend interface & fallback ladder |

> [!NOTE]
> **Current Prototype Boundaries**
> Full-class exact section cutting, automated dimension chains, room polygon derivation, and IFC-backed annotation persistence remain on the roadmap. Local test `.ifc` files placed in `samples/` are gitignored by default.

---

<div align="center">

Released under the [MIT License](LICENSE)

</div>
