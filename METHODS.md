# ForestSight - methods record

Every parameter and choice, with its reason. Kept up to date as the work changes; this is the
source for the technical slide and the report. Scripts are in this repository; run order is in
`README.md`.

## 1. Study areas

| Reserve | Source | Area | Role |
| --- | --- | --- | --- |
| Omo Forest Reserve (Ogun) | WDPA | 132,475 ha | Pilot: detection, risk, validation |
| Gambari Forest Reserve (Oyo) | WDPA | 17,248 ha | Risk model (own model); GFW alert check |
| Oba Hills National Park (Osun) | WDPA site 36808 | 4,953 ha | Risk model (own model); drier forest, almost no GFW alert coverage |

- Area of interest = reserve boundary + **5 km buffer**, because encroachment starts at the edges.
- Projection for areas and sampling: **UTM 31N (EPSG:32631)**.

## 2. Forest definition

- **Canopy cover of 15% or more, minimum patch 0.5 ha**, plantations included. This follows the forest definition in Nigeria's national Forest Reference Emission Level (FREL). The submitted application used 30%; the analysis uses the national definition.
- Forest at a given date = Hansen Global Forest Change v1.13 tree cover 2000 at or above 15%, minus Hansen loss up to that date. Regrowth is not added back.
- Script: `D1_forest_baseline`.

## 3. Detection: change model (Omo)

**Images** (`D2_D3_composites`, `lib/composites`)
- Sentinel-2 surface reflectance (harmonized), clouds masked with **Cloud Score+** (`cs_cdf` of 0.6 or more), median composite. Bands B2, B3, B4, B8, B11, B12 and indices NDVI, NBR, NDMI.
- Sentinel-1 GRD: VV, VH and VH-VV (dB), median.
- **Baseline: dry season Nov 2024 - Mar 2025. Recent: dry season Nov 2025 - Mar 2026.** Same season in both years, so seasonal greening and browning do not look like change.

**Features** (`D6_change_model`): the AFTER bands plus the change (AFTER - BEFORE) of every band, 24 in total, smoothed with a 3 x 3 pixel (30 m) mean to match the labelling box.

**Training labels** (`D5_label_app_v2`, `D5c`, `D5d`)
- 750 candidate points, stratified (250 per stratum) so that loss is well represented.
- Three classes: stable forest, forest loss, non-forest. Judged on the 30 m box around each point, with Sentinel-2 before/after and high-resolution imagery.
- Rules: Q1 "mostly forest BEFORE?" (no = non-forest); Q2 "still mostly forest AFTER?" (yes = stable forest, no = loss). Tricky cases agreed with a senior GIS expert after two calibration rounds (round 1 pairwise agreement 60-67%, round 2 55-62%).
- Final: 749 points labelled (357 forest, 205 loss, 187 non-forest); one labeller per point; 22 low-confidence labels left out of training.

**Model**: Random Forest, 200 trees, seed 42. Compared with a simple threshold (ΔNBR below -0.10 in forest).

| Held-out 30% of labels | Random Forest | ΔNBR threshold |
| --- | --- | --- |
| Overall accuracy | 81% | 72% |
| Loss recall | 83% | 69% |
| Loss precision | 82% | 87% |
| Loss F1 | 0.78 | 0.77 |

**Cleaning**: loss kept only inside the forest mask, in patches of **0.5 ha or more** (national minimum patch size).

**Area**: the raw mapped loss (3,706 ha inside Omo; 3,481 ha in the validation strata) is not an estimate; the error-adjusted estimate is 5,830 ± 1,846 ha (section 5).

## 3b. Detection: monthly radar (all reserves)

Script: `P6_radar`. Purpose: detect clearing every month, in all weather, from January 2025 to now (optical images and GFW alerts leave gaps).

- Sentinel-1 GRD, IW mode, VH backscatter (dB), all passes; monthly median, 30 m mean to reduce speckle.
- Change = month minus the same month a year earlier, minus that month's median change over stable forest (removes seasons and reserve-wide wetness).
- Flag when the change is below **-2.0 dB** (checked against -1.5, -2.5 and -3.0 dB in `radar_check_<site>.csv`); **confirmed** when flagged two months running (detection month = the first); a flag in the newest month alone is **provisional**.
- Only forest at the end of 2024; patches of 0.5 ha or more (20 m grid).
- **Burn filter**: where fire was seen that month or the month before (NASA FIRMS active fire or MODIS MCD64A1 burned area), the drop must last three months running to count; burn scars in grass and woodland recover with the rains, cleared forest stays low.
- Checks: agreement with Hansen 2025 loss (both directions, 60 m tolerance) and with GFW alerts (share found; days radar came before or after the first alert).
- Recent clearings (last 3 months) get the same driver and urgency rules as the GFW-based clearings.
- Results before the burn filter, Omo at -2.0 dB: 3,086 ha flagged in 2025, 1,664 ha of it on Hansen 2025 loss; 48% of Hansen's 3,705 ha found; radar first in 61% of areas shared with GFW alerts. Oba Hills: about 1,000 ha flagged against 47 ha of Hansen loss, which led to the burn filter.
- A simple threshold detector; radar responds to moisture and terrain, which the normalisation reduces but does not remove.

## 4. Risk model ("where is clearing likely next")

Scripts: `R1_risk_inputs`, `R2_risk_model`, `R3_export_all`.

- **Question**: will this forest pixel be cleared in the next 2 years?
- **No look-ahead**: inputs are measured at the end of year T; the answer is Hansen loss in T+1 and T+2. T = 2017-2022, so the answers cover 2018-2024. 2025-2026 are kept for testing.
- **Inputs (30 m)**: distance to loss in the previous 5 years (capped 5 km); share of loss within 500 m; distance to forest edge (capped 3 km); share of forest within 500 m; distance to roads (GRIP4, capped 10 km); distance to built-up land (GHSL 2020, over 5% built, capped 10 km); elevation and slope (SRTM); inside reserve; distance to the boundary. Distances to roads and settlements are computed on a 50 m grid (Earth Engine search-window limit).
- **Samples**: per year T, 300 pixels lost next and 900 that stayed forest (7,200 in total).
- **Model**: Random Forest, 150 trees, minimum leaf 5, seed 42, probability output. Trained on a 1:3 balanced sample, so the score ranks risk; it is not a probability. Maps show the top 10% and top 20% of forest.
- **One model per reserve.** The Omo model did not transfer to Gambari (AUC 0.59, no better than the simple rule), so each reserve is trained on its own history. No hand labels are needed, so any reserve can be run.
- **Simple rule for comparison**: "the forest closest to recent loss".
- **Names in the app and pitch**: *red zone* = the riskiest 10% of forest (top 10%); *amber zone* = the next 10%; together they are the top 20%. *Patrol areas* = the ~1 km cells.

**Tests** (AUC: 0.5 = coin flip, 1 = perfect ranking)

| | Omo | Gambari | Oba Hills |
| --- | --- | --- | --- |
| Own model, unseen 2 km blocks (spatial cross-validation, 5 folds) | 0.76 | 0.65 | 0.75 |
| Simple rule | 0.68 | 0.61 | 0.69 |
| Own model, unseen years (train 2017-2020, test 2021-2022) | 0.71 | - | - |
| Own model, changing inputs only | 0.72 | - | - |

Spatial blocks are used because nearby pixels are alike; a random split would overstate accuracy.

**Replay on 2025** (inputs at the end of 2024 only; truth = Hansen 2025 loss)

| Share of 2025 loss inside... | Omo | Gambari | Oba Hills |
| --- | --- | --- | --- |
| Model top 10% (rule top 10%) | 31% (27%) | 17% (15%) | 35% (40%) |
| Model top 20% (rule top 20%) | 50% (43%) | 31% (30%) | 55% (50%) |
| 2025 loss (ha) | 3,705 | 1,966 | 47 |

Random patrols would catch about 10% and 20%. Oba Hills lost too little forest in 2025 to separate model and rule.

## 5. Independent checks

**GFW integrated deforestation alerts** (GLAD-L + GLAD-S2 + RADD, 10 m; Earth Engine asset `projects/forma-250/assets/gfw_integrated_alerts/default_latest`). The risk model never saw them. Script: `P4_alerts`.

| Omo: share of alert area inside... | Model top 10% (rule) | Model top 20% (rule) |
| --- | --- | --- |
| 2025, all alerts (1,204 ha) | 25% (24%) | 51% (42%) |
| 2025, high confidence (1,045 ha) | 25% (25%) | 52% (44%) |
| 2026 to date, all alerts (592 ha) | 25% (24%) | 50% (43%) |

- Time from flagging to clearing (Omo, alerts inside the top 10%): median about 10 months after the map date (1 Jan 2025); 25% within 22 days, 75% within 394 days.
- **Coverage limits found**: in Earth Engine the alerts end in **March 2026** (Omo: 18 Mar, Gambari: 28 Feb), and Oba Hills has almost none. Alerts cluster in the dry season.
- Statistics are computed at the native 10 m; coarser scales average the date codes and give wrong dates.

**Validation of the change map** (`P1_validation_sample`, `P2_accuracy`; Omo)
- Stratified random sample, labelled blind (the labelling app hides the map and Hansen in validate mode), following **Olofsson et al. (2014)**: 75 mapped loss, 50 buffer (mapped forest within 30 m of mapped loss, where missed loss hides), 75 stable forest, 50 non-forest.
- Stratum areas (ha): mapped loss 3,481; buffer 3,528; stable forest 98,402; non-forest 26,496 (total 131,908).
- Estimators: stratified estimators for strata that differ from map classes (Stehman 2014), since the buffer stratum splits the mapped forest class; areas and 95% confidence intervals follow Olofsson et al. (2014).
- Labelling: 250 points, labelled without the map, split across three labellers (abiodun 0-83, aishat 84-166, Olamilekan 167-249), one label per point. Team rule: oil palm and cocoa farms are non-forest (FAO/EUDR).
- **Adjudication**: points where the map and the first label disagreed (stable forest labelled loss; mapped loss labelled non-forest) were reviewed by a second team member, whose label is used; 28 points were reviewed and 24 labels updated.

| Omo, 250 points | User's accuracy (right when mapped) | Producer's accuracy (found by the map) | Estimated area (ha) | Mapped area (ha) |
| --- | --- | --- | --- | --- |
| Forest | 85.1% ± 7.5 | 99.0% ± 1.2 | 87,665 ± 7,711 | 101,930 |
| Loss | 85.3% ± 8.1 | 50.9% ± 16.1 | 5,830 ± 1,846 | 3,481 |
| Non-forest | 92.0% ± 7.6 | 63.5% ± 12.8 | 38,412 ± 7,895 | 26,496 |

- Overall accuracy **86.5% ± 6.0**; loss F1 0.64. ± = 95% confidence interval.
- Sample counts (rows = map forest, loss, non-forest; columns = reference): [86, 18, 21], [8, 64, 3], [1, 3, 46]. By stratum: mapped loss 8 / 64 / 3 (forest / loss / non-forest); buffer 21 / 18 / 11; stable forest 65 / 0 / 10; non-forest 1 / 3 / 46.
- Reading: a mapped clearing is usually real, but the map misses about half of all loss, mostly next to existing clearings (18 of the 50 buffer points were labelled loss). Error-adjusted loss is about 1.7 times the mapped loss.
- First-pass labels, before adjudication: overall 78.1% ± 7.4, loss user's 68% ± 10.6, producer's 12.9% ± 5.8, loss area 18,347 ± 7,846 ha (driven by 10 stable-forest points labelled loss in a stratum of 98,402 ha).
- Gambari and Oba Hills: no validation sample; the same model is applied without a measured accuracy.

## 6. Prioritisation

**Patrol cells** (`tools/build_risk_data.py`): about 1 km x 1 km cells, ranked by hectares of top-10% forest, then mean risk.

**Clearings to check** (`P4_alerts`): GFW alerts in the last 90 days up to the latest available alert, grouped into patches (alerts within 20 m join), patches of 0.1 ha or more.
- **Likely driver**, in this order: fire = a NASA FIRMS detection within 1 km, 30 days before to 15 days after; road or track = shaped like a road: compactness 4πA/P² under 0.1, mean width (2A/P) 20 m or less and length (P/2) 100 m or more; settlement expansion = within 300 m of built-up land (GHSL 2020); otherwise the dominant driver of the surrounding 1 km cell in the WRI / Google DeepMind Global Drivers of Forest Loss map (2001-2025, v1.3; 7 classes, with probability). Limits: the 1 km map gives the dominant driver of the area, not the patch, and does not separate natural forest from plantations. A trained driver classifier needs 50-100 interpreted clearings per class; planned from ranger feedback.
- **Urgency (0-100)**: risk class (top 10% = 40, top 20% = 25, else 10) + recency (up to 30) + size (up to 20, full at 5 ha) + inside the reserve (10). **To be confirmed by the team / forestry expert** (the plan's original weights also included growth, carbon, distance and confidence).

## 7. Known limits

- Hansen loss includes plantation harvest (Omo has teak and gmelina); part of the "loss" the risk model learns is planned harvesting.
- Roads (GRIP4, about 2018) miss most forest tracks; settlements are fixed at 2020.
- One labeller per training point.
- Forest mask from Hansen 2000 tree cover counts tree crops (cocoa, oil palm) as forest; a 2020 FAO-definition baseline (JRC GFC2020) is proposed for the next run (docs/forest_baseline_options.md).
- The optical change model compares two dry seasons once a year; the monthly radar detector is a simple threshold method without its own validation sample.
- GFW alerts in Earth Engine stop in March 2026 for these reserves.

## 8. Considered and not used

- **AlphaEarth satellite embeddings** (Google DeepMind; annual 64-band embeddings, `GOOGLE/SATELLITE_EMBEDDING/V1/ANNUAL`). Tested as change-model features in `D6_change_model` (FEATURES = 'embedding' or 'both': 2025 embedding and its change from 2024, on the same training labels), with the resulting map scored on the validation sample by `P3_baseline_compare` (CHANGE_MAP_SUFFIX).
- Hansen or GFW alerts as training labels: not used, to keep training independent of the data we test against.

## References

- Hansen, M.C. et al. (2013). High-resolution global maps of 21st-century forest cover change. *Science* 342, 850-853. Data: Global Forest Change v1.13.
- Olofsson, P. et al. (2014). Good practices for estimating area and assessing accuracy of land change. *Remote Sensing of Environment* 148, 42-57.
- WRI and Google DeepMind (2025). Global drivers of forest loss at 1 km resolution. *Environmental Research Letters* 20(7), 074027. doi:10.1088/1748-9326/add606. Data v1.3 (2001-2025) in Earth Engine.
- Stehman, S.V. (2014). Estimating area and map accuracy for stratified random sampling when the strata are different from the map classes. *International Journal of Remote Sensing* 35, 4923-4939.
- Roberts, D.R. et al. (2017). Cross-validation strategies for data with temporal, spatial, hierarchical, or phylogenetic structure. *Ecography* 40, 913-929.
- Meijer, J.R. et al. (2018). Global patterns of current and future road infrastructure. *Environmental Research Letters* 13, 064006 (GRIP4).
- GFW integrated deforestation alerts (GLAD-L, GLAD-S2, RADD); NASA FIRMS active fires; JRC GHSL; SRTM; Sentinel-1 and Sentinel-2 (Copernicus); Cloud Score+ (Google).
