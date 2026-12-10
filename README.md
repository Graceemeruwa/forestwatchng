# ForestSight

Methods, parameters and results: see `METHODS.md`.

Early warning and hotspot prioritisation for Nigerian forest reserves (Wale Lab Hackathon 2026).
Pilot: Omo Forest Reserve (Ogun). Independent test: Gambari Forest Reserve (Oyo).

This repository mirrors the Earth Engine Code Editor repository
`users/forestwatchng/forestwatchng`. Scripts have no file extension, as in the Code Editor.

## One-time setup

1. In `lib/config`, set `ASSET_ROOT` to your Cloud project (`projects/<id>/assets/forestwatch`).
2. In the Code Editor Assets tab, create the folder `forestwatch` in that project.

## Run order

| Task | Script | Owner | Output asset |
| --- | --- | --- | --- |
| S3 | `S3_boundaries` | Abiodun | `boundary_omo`, `boundary_gambari` |
| D1 | `D1_forest_baseline` | Member 2 | `forest2025_<site>` |
| D2/D3 | `D2_D3_composites` | Member 2 | `comp_<site>_<window>` |
| D5a | `D5_candidate_points` | Abiodun | `cand_<site>` (+ CSV/KML in Drive) |
| D5b | `D5_label_app_v2` | All labellers | `labels_train_<site>_<name>_<start>_<end>` |
| D5c | `D5c_calibration_check` | Abiodun | prints agreement |
| D5d | `D5d_label_check` | Abiodun | prints coverage, conflicts and every loss label to double-check |
| D4/D6/D7 | `D6_change_model` | Member 2 / Abiodun | `loss_<site>`, `classes_<site>` |
| P1 | `P1_validation_sample` | Abiodun | `valpts_<site>` (250 blind validation points), `strata_<site>.csv` |
| P2 | `P2_accuracy` | Abiodun | accuracy (OA, user's, producer's, F1) and error-adjusted areas with 95% CI; `accuracy_<site>.csv` |
| P3 | `P3_baseline_compare` | Abiodun | accuracy and loss area under 4 forest baselines (Hansen, GFC2020, natural forest, TMF) on the P2 sample; `baseline_compare_<site>.csv` |
| X1 | `X1_export_change_map` | Abiodun | `detected_loss_<site>.geojson` (ForestSight-detected loss patches, for the app) |
| R1 | `R1_risk_inputs` | Abiodun | `risk_train_<site>`, `risk_feat_<site>_2024` |
| R2 | `R2_risk_model` (STEP 1, 2, 3) | Abiodun | `risk_score_<site>_2024`, `risk_<site>_2024` (+ GeoTIFF in Drive) |
| R3 | `R3_export_all` | Abiodun | all risk exports for every reserve (skips existing assets) |
| B1 | `B1_export_boundaries` | Abiodun | `boundary_<site>.geojson` in Drive, for the app |
| P5 | `P5_replay_monthly` | Abiodun | `replay_monthly_<site>.csv`, `alerts_month_<site>.tif` (month-by-month replay) |
| P6 | `P6_radar` | Abiodun | own Sentinel-1 detection: `radar_month_<site>.tif`, `radar_check_<site>.csv`, `radar_hotspots_<site>.geojson` |
| P4 | `P4_alerts` | Abiodun | `alerts_check_<site>.csv` (replay vs GFW alerts, lead time), `hotspots_<site>.geojson` (recent clearings, drivers, urgency) |

Run each script for `SITE = 'omo'` first, then `'gambari'`. Start the export tasks
from the Tasks tab.

## Shared modules (`lib/`)

- `config`: all settings (dates, thresholds, buffer, asset folder). Change settings here only.
- `sites`: WDPA search, boundary and area-of-interest helpers.
- `composites`: Sentinel-2 (Cloud Score+ masked) and Sentinel-1 composites.

## Working with Git

- Pull before you start: `git pull origin master` (Earth Engine) and `git pull github main` (GitHub).
- One person edits a script at a time; owners are listed above.
- Never commit keys, tokens or `.gitcookies`.
