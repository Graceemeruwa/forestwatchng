# ForestSight - forest baseline options (December 2026)

## The question
Our forest mask is Hansen tree cover in 2000 (15% canopy, 0.5 ha; Nigeria FREL definition) minus Hansen loss. The validation showed 17 mapped-loss points that the team labelled non-forest. Several were farms or tree crops (point 91: oil palm). The 2000 baseline is old and counts tree crops as forest. Which baseline should the change map use?

## Options compared

| Option | Year, resolution | Definition | Known accuracy | Fit for Omo, Gambari, Oba Hills |
|---|---|---|---|---|
| A. Hansen 2000 minus loss (current) | 2000, 30 m | Tree cover, includes tree crops and plantations | - | Matches the national FREL; out of date; counts cocoa and oil palm as forest |
| B. JRC GFC2020 V4 minus Hansen loss 2021-2024 | 2020, 10 m | FAO/EUDR land use; tree crops excluded | 91% overall; forest commission 18% globally, 24.6% in Africa (highest of any continent); overestimates forest in cocoa and coffee agroforestry | Best-documented, EU-recognised option; still likely to call some shaded cocoa forest |
| C. Natural Forests of the World 2020 (threshold 0.52) | 2020, 10 m | Natural forest only; excludes planted forest and tree crops | About 92% overall; no regional figure | Also excludes teak and gmelina plantations inside the reserves, so it answers a different question; same weakness with shaded tree crops and smallholder mosaics |
| D. JRC TMF (undisturbed + degraded, end 2024) | Annual to 2025, 30 m | Closed humid forest only | Peer-reviewed; adds West African plantations | Updated every year and tracks degradation; may miss drier forest at Gambari and Oba Hills |
| Add-on: Global Oil Palm v1.2 | 2016-2021, 10 m | Oil palm | Smallholder accuracy about 72% | Weak in Nigeria: 0.38 Mha mapped vs 4.86 Mha (FAO), because semi-wild palm groves are missed |
| Add-on: Forest Data Partnership cocoa/palm 2026a | 10 m probabilities | Commodity presence | Not peer-reviewed | Sensitivity test only |
| Later: our own forest / non-forest model (AlphaEarth embeddings + our labels) | Any year | Our own rule | Would be measured on our points | Best local fit, but needs time and labels |

## Recommendation
Let our own 250 validation points decide rather than reputation. In P2, score four map versions on the same points with the Stehman (2014) estimators: A (current), B (GFC2020), B and C together (natural forest only), and D (TMF). Fix the choice rule before looking: highest loss F1 with the smallest area bias, among versions that follow the FAO definition. Report every version in the paper. Keep A as a sensitivity result so the numbers stay comparable with Nigeria's FREL. Do not use the oil palm map as a mask in Nigeria: it misses most of the palm here.

Leaning: B is the likely primary baseline (FAO definition, peer-reviewed, 10 m, recognised by EUDR users), with D as a cross-check for Omo.

## Caveats
- Choosing a map with the same points used to report its accuracy is slightly optimistic. Setting the rule in advance and reporting all versions limits this.
- No global map reliably separates shaded cocoa from forest. A forest that is thinned into cocoa may be missed under any baseline. This is a stated limitation, and a reason for field checks.
- Decision for the team: does "forest" in a reserve include gazetted timber plantations? FAO and our FREL say yes. Natural Forests says no.

## Sources
- Bourgoin et al. 2026, ESSD 18:1331, https://doi.org/10.5194/essd-18-1331-2026
- Neumann et al. 2025, Scientific Data 12:1715, https://doi.org/10.1038/s41597-025-06097-z (not read in full)
- Vancutsem et al. 2021, Science Advances 7:eabe1603, https://doi.org/10.1126/sciadv.abe1603 (not read in full)
- Descals et al. 2024, ESSD 16:5111, https://doi.org/10.5194/essd-16-5111-2024
- Freitas Beyer et al. 2025, Remote Sensing 17:3012, https://doi.org/10.3390/rs17173012
