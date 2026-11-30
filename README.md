<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/blueprint-dark.png" />
  <source media="(prefers-color-scheme: light)" srcset="docs/assets/blueprint-light.png" />
  <img alt="ifcbook — DIN/ISO architectural floor plan and elevation sheet" src="docs/assets/blueprint-light.png" width="100%" />
</picture>

<br />

[![determinism](https://github.com/chilldanil/ifcbook/actions/workflows/determinism.yml/badge.svg)](https://github.com/chilldanil/ifcbook/actions/workflows/determinism.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-lightgrey.svg)](LICENSE)

Deterministic Python pipeline converting IFC building models into DIN/ISO-styled SVG sheets (cover, index, storey floor plans, N/E/S/W elevations, capability schedules) and a byte-identical `book.pdf`.

Built around a pluggable geometry kernel: runs stdlib-only for SPF scanning and bundle replay, uses `ifcopenshell` when installed for floor-plan extraction and triangulated silhouette elevations, and upgrades automatically to exact OpenCASCADE (`pythonocc-core`) BRep sectioning and HLR hidden lines when `[occt]` is installed.

```text
model.ifc ─▶ preflight & normalize ─▶ view/schedule planner ─▶ geometry kernel (OCCT / IfcOpenShell / mesh)
                                                                       │
                                                                       ▼
book.pdf ◀── deterministic PDF assembly ◀── DIN/ISO SVG sheets ◀── typed linework (CUT / PROJ / HIDDEN)
                                                 ▲
                                                 └─ bundle replay fast-path (restyle cached geometry by profile)
```

## Quick Start

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -e ".[ifc,dev]"    # or `pip install -e ".[dev]"` without ifcopenshell
```

```bash
# Run full pipeline on an IFC file
python -m ifc_book_prototype path/to/model.ifc --out out/demo

# Launch Tkinter desktop UI (IFC runs, bundle replay & QA gates)
python -m ifc_book_prototype.ui

# Run tests
pytest tests/ -q -m "not slow"
```

## Bundle Replay & Office Profiles

Re-render cached typed linework under different built-in presets (`presentation`, `permit_set`, `coordination`) without reopening large IFC files:

```bash
python -m ifc_book_prototype.cli --list-profiles

python -m ifc_book_prototype.cli \
  --bundle out/demo \
  --out out/demo_presentation \
  --bundle-rerender-linework \
  --profile presentation

# Prove same geometry hash across office presets (writes JSON + Markdown diff)
python -m ifc_book_prototype.cli \
  --compare-profiles out/demo \
  --profiles presentation,permit_set,coordination \
  --compare-sheet A-102 \
  --out out/profile_compare
```

<details>
<summary>QA gates, OCCT validation &amp; opt-in Phase 3B/3C profiles</summary>

```bash
# Runtime acceptance gate (emits RUNTIME_GATE_JSON=<json>)
python -m ifc_book_prototype.cli \
  --runtime-gate out/job-001 \
  --max-fallback-event-rate 0.20 \
  --max-timeout-events-total 0 \
  --min-occt-coverage-rate 0.50 \
  --min-hidden-lines-total 100 \
  --min-hidden-line-ratio 0.05

# Overlay QA gate (emits OVERLAY_GATE_JSON=<json>)
python -m ifc_book_prototype.cli --overlay-gate out/profile_compare/coordination

# Multi-sample OCCT validation & summary
bash scripts/run_occt_validation.sh
python -m ifc_book_prototype.benchmark out/occt_validation --strict-gate
```

Opt-in profiles in `ifc_book_prototype/profiles/`:
- `din_iso_arch_floor_plan_v2_phase3b.json` — adds `IfcColumn`, `IfcBeam`, `IfcMember` to `cut_classes`
- `din_iso_arch_floor_plan_v3_phase3c_owned_projection.json` — owned OCCT projected linework
- `din_iso_arch_floor_plan_v3_phase3c_owned_projection_hidden.json` — owned projection + best-effort HLR hidden lines
- `din_iso_arch_floor_plan_v1_office_overlay_demo.json` — profile-driven overlay toggles & room-label policies

</details>

## Output Layout

```text
out/demo/
├── book.pdf
├── manifest.json
├── metadata/
│   ├── preflight.json
│   ├── normalized_model.json
│   ├── view_manifest.json
│   ├── view_geometry.json
│   └── geometry_runtime_summary.json
└── sheets/
    ├── A-000_cover.svg
    ├── A-001_index.svg
    ├── A-101_ground_floor.svg
    └── A-201_north_elevation.svg
```

## Docs & Status

- [docs/PROJECT_STATUS.md](docs/PROJECT_STATUS.md) — implementation snapshot
- [docs/NEXT_FEATURE_PLAN.md](docs/NEXT_FEATURE_PLAN.md) — upcoming phases
- [docs/PHASE3A_VALIDATION.md](docs/PHASE3A_VALIDATION.md) — OCCT validation measurements
- [docs/research/ifc_to_drawing_book_research.md](docs/research/ifc_to_drawing_book_research.md) — research report
- [ifc_book_prototype/geometry_backend.py](ifc_book_prototype/geometry_backend.py) — geometry backend interface

Still prototype-grade: full-class exact section cutting, automated dimensions, room polygon derivation, and IFC-backed annotation persistence. Local `.ifc` files go in `samples/` (gitignored).

## License

[MIT](LICENSE)
