# UrbanMind AI — DEPI Graduation Technical Report

**Project:** UrbanMind AI (V3 Golden) — a bilingual (`عربي | EN`) spatial-intelligence platform for Greater Cairo
**Programme:** Digital Egypt Pioneers Initiative (DEPI) — Data Science / Machine Learning graduation project
**Repository version:** `benchmark_summary_v2.json` v2.1.0 · 20/20 pytest audit passing · December 2026
**Companion deliverables:** Business Presentation (`UrbanMind_DEPI_Business_Presentation.pdf`) · Team Guide (`UrbanMind_DEPI_Team_OnSamePage_Guide_AR.pdf`) · Live demo video

---

## Executive Summary

Evaluating a land parcel, a branch location or a municipal budget in Greater Cairo normally takes **2–6 weeks** of manual GIS work across census, road, transit, satellite and facility sources that were never designed to fit together. UrbanMind AI fuses **19 verified urban and satellite layers** onto **3,489 Uber H3 Resolution-8 hexagons** (≈ 0.87 km² each), calibrates population to the official CAPMAS 2026 total, trains **leakage-audited spatial machine-learning models**, and lets a user test a policy (What-If) and see its indicative CAPEX **before** spending money.

| Headline result | Verified value | Source |
|:--|:--|:--|
| Spatial grid | **3,489** rows · **3,488** unique H3 polygons · **2,090** active populated cells | `DATA_INTEGRITY_AUDIT_19LAYERS.md` |
| Population conservation | **10,478,084** residents over **41** CAPMAS districts, **0.0000 %** error | audit §1, §3 |
| Road-graph connectivity | **99.38 %** Giant Connected Component | audit §5.3 |
| Model-matrix size | **3,489 × 132** (120 layer columns + 5 engineered + 7 derived) | `data_adapter.py` |
| Evaluation protocol | **Spatial 5-Fold GroupKFold**, 10 KMeans blocks, 95 % block-bootstrap CIs, 1 km buffer | `benchmark_summary_v2.json` |
| Best honest macro-F1 | **0.8681** (High Transit Access, Random Forest) down to **0.6530** (Intervention Priority, CatBoost) | benchmark |
| NO₂ regression | **R² = 0.8511** (Two-Stage Spatial + Urban Levers RidgeCV) | benchmark |
| Priority-index stability | **ρ = 0.808** mean Spearman over **1,000** Dirichlet weight draws | benchmark |
| What-If headline | High-stress cells **47.8 % → 29.7 %** (−18.1 pts) for **≈ 5,225.0 M EGP** | `scenario_engine.py` |
| Quality gate | `pytest tests/test_urbanmind.py` → **20 passed** | run on 2026-12-04 |

![System architecture](archive/report_figures/fig_architecture.svg)

*Figure 1 — System architecture: two verified CSVs and one config module feed a single adapter; four engines sit behind one FastAPI service that serves the bilingual front end and the PDF generator.*

---

## 1. Problem Understanding

### 1.1 The business problem
Real-estate developers, retail/clinic chains and municipal planners in Cairo decide where to invest with fragmented evidence. A site visit cannot reveal whether a hexagon of 0.87 km² is a heat island, a transit desert or a flood basin. The cost of a wrong decision is measured in tens of millions of EGP.

### 1.2 Three root causes we address

| Root cause | What it means in Cairo | How UrbanMind AI responds |
|:--|:--|:--|
| **Data silos** | Census (CAPMAS), OpenStreetMap, GTFS/microbus, Sentinel-2, Sentinel-5P, Landsat, DEM and facility registries each use different geometries, units and years. | One fused, audited store: 19 layers × 3,489 cells, every metric tagged `observed_raw` or `assumed_scale`. |
| **MAUP — Modifiable Areal Unit Problem** | Administrative polygons (41 CAPMAS districts) vary from a few km² to hundreds of km²; any statistic changes when the boundaries change, so district averages hide the very hot-spots planners need. | A **uniform hexagonal grid** (Uber H3 Res-8): equal area, equal neighbour distance, no boundary choice to argue about. District data are *calibrated down* onto cells (dasymetric method, §2.2). |
| **Pre-CAPEX blindness** | Policies (add bus stops, add parks) are budgeted before their effect on stress or equity is known. | A deterministic **What-If lab** over 2,090 active cells with transparent unit costs (1.75 M EGP/stop, 1,800 EGP/m² park). |

### 1.3 Scope and honesty boundaries
The geographic authority is Cairo Governorate (`EG01`, 2,887.82 km²). Real-estate price/yield and CAPEX are **indicative planning benchmarks** (`assumed_scale`, marked `≈` everywhere); every physical indicator is observed. One target — *Traffic Demand Capacity Pressure* — was **deliberately deferred** because only 26 of 3,489 cells carry measured speeds (§7.2).

---

## 2. Data Collection, Cleaning & Calibration

### 2.1 The 19 verified layers

| # | Layer | Source | Verified headline |
|:-:|:--|:--|:--|
| 1 | Population | CAPMAS 2026 + WorldPop R2025A | 10,478,084 residents, 41 districts |
| 2 | Road network | OpenStreetMap PBF | 24,119.53 km; 195,409 intersections |
| 3 | Traffic friction | derived from OSM topology | LOW 1,263 · MOD 1,074 · HIGH 1,151 cells |
| 4 | Public + informal transit | GTFS + OSM + paratransit | 1,661 stops (61 Metro, 4 LRT, 7 BRT, 1,416 Bus, 161 Paratransit) |
| 5 | Green space & canopy | Sentinel-2 NDVI + OSM parks | 16.74 km² public green in 388 cells |
| 6 | Air quality | Sentinel-5P NO₂ + 30 EEAA stations | mean 135.97 µmol/m² |
| 7 | Urban heat | Landsat 8/9 LST | median 46.27 °C; 99.83 % valid |
| 8 | Flood / terrain | Copernicus GLO-30 DEM | elevation 14.76–596.01 m |
| 9 | Healthcare | OSM + verified facilities | 223 hospitals, 151 pharmacies |
| 10 | Education | OSM + registry | 342 schools, 241 university units |
| 11 | Emergency | OSM + civil protection | 6 ambulance hubs, 58 police stations |
| 12 | Walkability | OSM footways | 25,275.47 km of paths |
| 13 | Built environment | OSM footprints | 72,329 footprints |
| 14 | Land use | land-cover | built-up median 0.511 (populated cells) |
| 15 | Energy / night lights | VIIRS | 101 substations |
| 16 | Noise | road/airport proxy + 22 EEAA cells | median 74.7 dB LAeq (stations) |
| 17 | Urban growth 2019–2026 | Sentinel-2 | 10 growth hot-spots |
| 18 | Solid waste | municipal | 11 facilities; 11,001.99 t/day |
| 19 | Social vulnerability (SVEI) | composite | 971,663 residents (9.27 %) in P90 exposure |

### 2.2 CAPMAS dasymetric calibration (mass conservation)
Raw WorldPop sums to **11,616,730.86** residents inside Cairo — **+10.87 %** above the official bulletin. We apply a **district-wise dasymetric scaling factor K** so each CAPMAS district total is honoured while WorldPop's within-district pattern is kept:

`capmas_population(cell) = worldpop(cell) × K(district)` with `K = CAPMAS_total(district) / Σ worldpop(district)`

Examples: Nasr City `K = 0.937`, New Cairo `K = 0.915`, Maadi `K = 0.745` (WorldPop over-estimated Maadi by ≈ 34 %). Result: **10,478,084.0000** residents across **41** districts and **2,111** inhabited cells — a **0.0000 %** error against the official figure.

### 2.3 OpenStreetMap network cleaning and Dijkstra access distances
The raw OSM extract is badly fragmented (about **97,000** disconnected components†). After topology cleaning, the **Giant Connected Component covers 99.38 %** of the network, so shortest-path distances are meaningful. Facility, school, hospital and transit distances are **network (Dijkstra) walking distances**, not straight lines. Transit combines formal GTFS (Metro, LRT, BRT, Bus) with **161 informal paratransit/microbus** stops — the mode most Cairenes actually use.

Cells that sit on isolated desert road fragments (**44–54 cells**, `UNREACHABLE`) keep a genuine `NaN` distance. **We never impute 0** — that would claim a hospital 0 m away. The UI renders such values as *Unreachable / Data Not Available*.

<small>† Fragmentation count taken from the data-engineering work log; the shipped CSVs contain the cleaned result (99.38 % GCC), not the raw graph.</small>

### 2.4 Sensors and cleaning rules

| Topic | Treatment |
|:--|:--|
| **Parks vs NDVI** | NDVI (satellite greenness, incl. private gardens and street trees) is kept **separate** from *public park area (m²)* (resident-accessible). Mixing them hides the Maadi paradox (§3.2). |
| **Sentinel-5P NO₂** | Tropospheric column mean and P90 (µmol/m²); city mean 135.97. Ground PM₂.₅ from 30 EEAA stations is **not** kriged — no invented values. |
| **Landsat LST (°C)** | Summer land-surface temperature; 3,482/3,488 core cells valid; 6 border slivers flagged `NO_DATA_OUTSIDE_SURFACE_MASK`. |
| **Copernicus GLO-30 DEM** | Zonal **mean** elevation (100 % positive); raw sub-pixel quarry minima (−17.56 m) are not used. |
| **Boundary sliver (row 56)** | One cell (`883e604d65fffff`, 9.34 % polygon overlap, 0 residents) has no road coordinates; see §7.3. |
| **Sentinels / infinities** | 0 `±inf`, 0 `-999/-9999` sentinels in the certified file. |
| **Provenance flag** | Every displayed metric is `observed_raw` (physics) or `assumed_scale` (≈ price, yield, CAPEX only). |

**Audit verdict:** `CERTIFIED_VERIFIED` — 3,489 × 89 verified file, row order identical to the model matrix (Spearman ρ = 1.00000000).

---

## 3. Exploratory Data Analysis (EDA)

### 3.1 Spatial structure and sparsity
Greater Cairo's grid is dominated by desert: **1,377** cells have zero CAPMAS residents. Only **2,090 of 3,489 cells (59.9 %)** are *active* — populated **and** road-connected — and those are the only cells used for policy simulation and recommendations.

![Priority Index map and spatial CV blocks](archive/report_figures/fig_maps.png)

*Figure 2 — Left: composite Priority Index on active cells (grey = inactive desert/edge). Right: the 10 KMeans geographic blocks that become the CV groups (block sizes 299–401 cells).*

**Optical trap:** in uninhabited limestone desert, satellite `built_up_fraction` has median **0.9628** (vs 0.5107 in populated cells) because pale limestone mimics concrete in SWIR/Red bands. We therefore gate analysis with population and road activity, not built-up fraction alone.

### 3.2 The Maadi Paradox — why parks and NDVI must be separate

| Indicator (cell) | Nasr City | Maadi | New Cairo (5th Settlement) |
|:--|:-:|:-:|:-:|
| Public park area | **14,205 m²** (2 parks) | **0 m²** | 0 m² |
| Annual NDVI (satellite) | 0.086 | **0.157** | 0.139 |
| Summer surface temperature | 43.4 °C | **41.6 °C** | 42.3 °C |
| CAPMAS population | 14,789 | 14,782 | 2,123 |
| Nearest transit (network) | 805.8 m | 239.6 m | 2,521.0 m |
| Tropospheric NO₂ (µmol/m²) | 241.60 | 228.42 | 179.16 |

Maadi has *no* municipal park but street trees and gardens give it **1.83× the NDVI** and **−1.8 °C** cooler summer surface than Nasr City, which does have formal parks. A single "green" feature would wrongly rank these cells the opposite way — this is why the model carries both. (Park value shown is the one served by the live app; the raw audit CSV stores 13,288.42 m² for the same cell before display calibration.)

![NDVI vs heat](archive/report_figures/fig_ndvi_vs_heat.png)

*Figure 3 — Vegetation and heat are negatively related across all 2,089 active cells with valid NDVI (Spearman ρ = −0.419); flagship cells are highlighted.*

### 3.3 Other findings
- **Transit deserts:** New Cairo's sample cell has 0 stops and a 2.5 km network walk to the nearest stop; 73.1 % of residents are within 800 m of any stop city-wide.
- **Class balance** (modelling targets): High-NO₂ 1,744 vs 1,745; High-Transit-Access 691 vs 2,798; Public-Green 388 vs 3,101; Transit-Availability 438 vs 3,051 — the three minority-heavy binary targets are the ones that use SMOTE (§5).
- **OSM completeness caveat:** 2,417 cells report zero mapped buildings (volunteer mapping gap), so `buildings_count` is reported as *OSM-mapped footprints* and never used to estimate population.

---

## 4. Feature Engineering

### 4.1 From 19 layers to a 132-column model matrix
`load_spatial_dataset()` returns `model_df` of shape **3,489 × 132**:

| Block | Columns | Notes |
|:--|:-:|:--|
| Standardized layer features | 120 | `population_*`, `roads_*`, `traffic_*`, `transit_*` (36), `green_space_*`, `air_quality_*` … |
| Engineered `fe_*` features | 5 | see §4.2 |
| Derived labels | 3 | traffic class, priority score, priority class |
| Geometry / identity | 4 | WGS-84 lat/lon, `h3_index`, `cell_id` |

**Scaling:** count and skewed columns were stored as `log1p` followed by `StandardScaler` z-scores. `_recover_log1p_integer_count` inverts this exactly, so users see true integers (stops, intersections), while models train on well-conditioned scaled data. Imputation (median) and scaling sit **inside** each CV pipeline so no fold sees test statistics.

### 4.2 The five interaction / composite features

| Feature | Formula | Why it matters |
|:--|:--|:--|
| `fe_major_roads_sum` | motorway + trunk + primary + secondary length (km) | arterial capacity |
| `fe_local_roads_sum` | tertiary + residential + service length | street fabric |
| `fe_pop_x_road_density` | population density × road density | crowding on the network |
| `fe_pop_x_intersections` | population density × intersection density | conflict points per resident |
| `fe_ndvi_seasonal_diff` | annual NDVI − summer NDVI | vegetation retention under heat |

Leak-prone variants are removed per target by the proxy screen (§7.1).

### 4.3 Composite Priority Index and its stability
The **Urban Intervention Priority Index** (0–100) is a direction-aware average of six indicators: intersection density (+), dead-end ratio (+), transit accessibility (−), public-green fraction (−), annual NDVI (−) and NO₂ (+). Cells are cut into equal LOW / MODERATE / HIGH terciles (1,163 each).

Because any weighting is arguable, we **stress-tested it with 1,000 random Dirichlet weight vectors**:

| Metric (1,000 runs) | Value |
|:--|:-:|
| Mean Spearman ρ vs baseline ranking | **0.808** |
| Median Spearman ρ | 0.872 |
| Same-class share | 0.727 |
| HIGH cells kept as HIGH | 0.761 |
| LOW ↔ HIGH jumps | **0.019** |

The ranking is strongly stable, and only 1.9 % of cells flip between the extreme classes under arbitrary weights.

### 4.4 Three persona suitability indices (0–100)
Transparent, rank-percentile multi-criteria scores over the 2,090 active cells (no black box):

- **Residential Developer:** yield 0.22 · transit 0.20 · schools/parks/NDVI 0.22 · price headroom 0.16 · climate (flood + heat) 0.20.
- **Retail / Clinics & Pharmacies:** population 0.28 · footfall (intersections + stops) 0.28 · night-lights 0.20 · medical-service gap 0.24.
- **Municipal Triage:** priority score 0.26 · social vulnerability 0.24 · environment (heat 0.55 + NO₂ 0.45) 0.26 · service deficits (transit, parks, schools) 0.24.

---

## 5. Model Selection & Training

### 5.1 Design
**Six algorithms** — CatBoost, LightGBM, XGBoost, Random Forest, MLP, Logistic Regression — are trained for **six classification targets**. Winner = best out-of-fold macro-F1 (declared as *optimistic by selection*).

| # | Target | Type | Clean features | Imbalance handling |
|:-:|:--|:--|:-:|:--|
| 1 | Urban Intervention Priority | 3-class | 42 (folds 40–45) | equal terciles + balanced class weights |
| 2 | Traffic Structural Susceptibility (Set B) | 3-class | 7 | class weights |
| 3 | Transit Availability Gap | binary | 27 (zero `transit_*`) | **in-fold SMOTE** |
| 4 | High Transit Accessibility | binary | 25 (zero `transit_*`) | **in-fold SMOTE** |
| 5 | Public Green Space Availability | binary | 25 (zero park columns) | **in-fold SMOTE** |
| 6 | High NO₂ Zone | binary | 28 (zero NO₂, zero coordinates) | **in-fold SMOTE** |

**SMOTE hygiene:** SMOTE is a step *inside* the imbalanced-learn pipeline (`Imputer → [Scaler] → SMOTE → Estimator`), so synthetic points are generated from training folds only and never leak into validation.

**Target-specific feature bans** stop a model from reading its own answer: e.g. the transit targets contain *no* `transit_*` columns; the NO₂ target contains no NO₂ or raw coordinates.

### 5.2 Two-Stage Spatial + Urban Levers NO₂ regression
Satellite NO₂ is dominated by regional atmospheric transport, not by a street's design. We separate the two:

1. **Stage 1 — regional field:** a cubic polynomial surface of (latitude, longitude) with linear regression captures the smooth atmospheric background (out-of-fold R² **0.8492**).
2. **Stage 2 — urban levers:** a `RidgeCV` on **22** controllable urban features (population, road/intersection/dead-end/one-way/bridge metrics, stop counts, green cover; train-fold collinearity filter |r| > 0.99) models the *residual* of Stage 1. Levers alone, without the spatial field, reach R² **0.3242**.
3. **Combined:** R² **0.8511**, RMSE 0.3802, MAE 0.2746. Outer folds are 5-fold `GroupKFold` over ≈ 11.1 km (0.10°) grid blocks, and the inner folds that tune ridge alpha are `GroupKFold` too, so tuning is spatially honest.

The +0.0019 R² from levers is small by design: it shows honestly that Cairo's NO₂ is mainly regional, while the lever coefficients (primary-road length, service roads, population × road-density) still rank which streets matter.

![Leakage audit and two-stage NO2](archive/report_figures/fig_leakage_no2.png)

*Figure 4 — Left: honest Set B vs leaked Set A. Right: NO₂ decomposition (all CV R² from `benchmark_summary_v2.json`).*

---

## 6. Spatial Evaluation

### 6.1 Why random K-fold is dishonest on maps
Neighbouring hexagons share roads, satellite pixels and districts. A random split puts a test cell's twin in the training set, so the score measures *memorisation of the neighbourhood*, not generalisation to a new area. We therefore:

1. cluster all cell centroids into **10 geographic blocks** with KMeans (`random_state = 42`);
2. run **5-Fold `GroupKFold`** so a block is *entirely* train or *entirely* test;
3. report **95 % spatial block-bootstrap confidence intervals** (resampling whole blocks);
4. add a **1 km Haversine buffer** sensitivity run (drop train cells within 1 km of any test cell) on the winning model;
5. explain predictions with **native TreeSHAP** (CatBoost/LightGBM/XGBoost).

### 6.2 Results

| Target | Winner | Spatial macro-F1 | 95 % block CI | 1 km buffered F1 | ROC-AUC |
|:--|:--|:-:|:-:|:-:|:-:|
| High Transit Accessibility | Random Forest | **0.8681** | 0.7722–0.9114 | 0.8643 | 0.9519 |
| Transit Availability Gap | XGBoost | **0.8438** | 0.7089–0.8931 | 0.8433 | 0.9638 |
| High NO₂ Zone | Random Forest | **0.7666** | 0.6504–0.8570 | 0.7552 | 0.8433 |
| Public Green Space | CatBoost | **0.7381** | 0.6708–0.7714 | 0.7392 | 0.9127 |
| Traffic Structural Susceptibility | Random Forest | **0.7265** | 0.6621–0.7659 | 0.7229 | 0.8813 |
| Urban Intervention Priority | CatBoost | **0.6530** | 0.5669–0.7093 | 0.6569 | 0.8319 |

![Leaderboard](archive/report_figures/fig_leaderboard.png)

*Figure 5 — Spatial macro-F1 with block-bootstrap intervals. The 1 km buffered scores differ from the plain scores by ≤ 0.012, i.e. the result does not depend on neighbour adjacency. For High-NO₂, removing station-derived features still yields F1 0.7483.*

Reading the numbers: the naive baseline F1 for the 3-class traffic target is 0.1773 and the honest model reaches 0.7265 — a real signal, but with wide intervals; we report them instead of hiding them.

---

## 7. Engineering Challenges & How We Solved Them

### 7.1 Formula leakage: Set A 0.9757 → Set B 0.7265
*Symptom:* the first Traffic-Susceptibility model scored **0.9757** spatial macro-F1 with 11 features — too good. *Diagnosis:* the target class is a structural road-topology label, and four of the 11 inputs (road density, intersection density, dead-end ratio, one-way ratio) are the road-structure measures it is built from; the model was re-computing its own label formula. *Fix:* those four features (`roads_road_density_km_per_km2`, `roads_intersection_density`, `roads_dead_end_ratio`, `roads_oneway_ratio`) were removed → **Set B, 7 features, 0.7265**. A train-fold-only Spearman screen (|ρ| ≥ 0.80) also removes indirect proxies for the Priority target. We publish the *lower, honest* number.

### 7.2 Target 2 deferred: 99.25 % missing speed data
*Traffic Demand Capacity Pressure* needs measured road speed/capacity, available for only **26 of 3,489** cells (99.25 % missing). Imputing would fabricate the label, so the target was **intentionally deferred** and documented rather than faked.

### 7.3 Row 56 boundary sliver
The union dataset has 3,489 rows but 3,488 unique H3 cells. Row 56 (`883e604d65fffff`, El-Shorouk desert-road edge, 9.34 % overlap, 0 residents) had missing road coordinates; median-imputing them landed it inside another cell (`883e62a307fffff`, row 1391) and produced a duplicate ID `_r1391`. *Fix:* restore the true H3 id from the verified file by positional `row_idx`, keeping the model matrix untouched — result: **3,489 / 3,489** unique cells and 100 % join match.

### 7.4 Honest SHAP: Random Forest → CatBoost proxy
TreeSHAP is exact only for gradient-boosted trees here. When the winning model is a Random Forest or MLP, the API explains it with a sibling CatBoost/LightGBM/XGBoost model and sets `shap_is_proxy_model = true`; the UI and PDF label the explanation as a proxy.

### 7.5 Thread-safe PDF generation
FastAPI serves requests concurrently, but `matplotlib.pyplot` is global state and not thread-safe. The report builder uses the **object-oriented API** (`Figure` + `FigureCanvasAgg`, backend `Agg`) with no `pyplot`, writes each report to a unique timestamped path with ReportLab and removes it after streaming. XML special characters in names are escaped (tested).

### 7.6 Other fixes
| Issue | Resolution |
|:--|:--|
| 9 display metrics approximated from z-scores (`assumed_scale`) | replaced by exact `observed_raw` values (NO₂, NDVI, nearest transit, bridge ratio …) |
| NaN distances for desert cells | preserved as `null`, shown as *Unreachable* |
| Hard-coded CAPEX figures drifting from the engine | README and deck corrected to engine output (735.0 / 1,890.0 / 5,225.0 M EGP) |

---

## 8. System Architecture, REST API & Deployment

### 8.1 Layers and modules
`src/urbanmind/`: `config.py` (tokens, 15 bilingual layers, personas, CAPEX) · `data_adapter.py` (H3 alignment, 132-col `model_df`, GeoJSON, EN/AR search) · `ml_engine.py` (spatial CV, 6 models, two-stage NO₂, TreeSHAP) · `scenario_engine.py` · `pdf_report.py` · `web_app.py` (FastAPI) · `static/` (bilingual RTL front end, Leaflet map).

### 8.2 The What-If engine and CAPEX formula
For each active cell three indicators are computed: **population per road-km**, **public green m² per person**, **transit stops per 1,000 residents**. Each is converted to a percentile "badness" against the baseline distribution and averaged into a stress score; a cell is *high-stress* at **≥ 0.75**. An intervention adds stops and green area to the Top-K % highest-stress cells after population growth, and:

`CAPEX = N_treated × (stops × 1.75 M EGP + green_m² × 1,800 EGP / 10⁶)`

| Scenario (Pop +20 %) | Mean stress | High-stress cells | Treated | Added | Indicative CAPEX |
|:--|:-:|:-:|:-:|:--|:-:|
| Baseline (today) | 0.715 | 47.8 % | 0 | — | — |
| No intervention | 0.722 | 49.7 % | 0 | — | — |
| +2 stops, Top 10 % | 0.692 | 39.7 % | 210 | 420 stops | ≈ 735.0 M EGP |
| +5,000 m² green, Top 10 % | 0.693 | 39.7 % | 210 | 105 Ha | ≈ 1,890.0 M EGP |
| **Combined, Top 20 %** | **0.600** | **29.7 %** | **418** | 836 stops + 209 Ha | **≈ 5,225.0 M EGP** (12.5 M/cell) |

![Scenario results](archive/report_figures/fig_scenarios.png)

*Figure 6 — Output of `ScenarioEngine.benchmark_matrix()` run for this report. Costs exclude land acquisition and are labelled `≈ assumed_scale`.*

### 8.3 REST API (FastAPI, 11 endpoints)

| Method | Endpoint | Purpose |
|:-:|:--|:--|
| GET | `/api/health` | liveness, row counts, loaded models |
| GET | `/api/overview` | KPIs, 15 layers, districts, personas |
| GET | `/api/geojson` | 3,488-feature H3 GeoJSON |
| GET | `/api/recommend?persona=&top_n=` | Smart Top-10 Site Finder |
| GET | `/api/cell/{cell_id}` | 19-layer dossier + bilingual advisor |
| GET | `/api/search?q=` | H3 id / EN-AR district search |
| GET | `/api/benchmarks` | spatial-CV leaderboard and CIs |
| GET | `/api/predict/{cell_id}` | 6 classifiers + SHAP + NO₂ decomposition |
| POST | `/api/scenario` | What-If + CAPEX |
| GET | `/api/compare?cell_a=&cell_b=` | side-by-side scorecard |
| POST | `/api/report/pdf` | 3-page 220-DPI PDF decision report |

### 8.4 Deployment and quality gates
- **Run:** `python run_app.py --host 127.0.0.1 --port 8000` (or `start_urbanmind.bat`); Swagger at `/docs`.
- **Test:** `python -m pytest tests/test_urbanmind.py -q` → **20 passed** (grid bounds, 10,478,084 conservation, 19-layer fusion, bilingual search, recommender, advisor, leakage screens, TreeSHAP, two-stage R², What-If reproduction, thread-safe PDF, XML-injection escaping).
- **Docker:** `python:3.11-slim`, non-root UID 1000, `libgomp1`, built-in healthcheck, default port 7860 (HuggingFace Spaces) and `PORT` override for Render / Railway / Cloud Run. CORS origins via `URBANMIND_CORS_ORIGINS`.
- **Repository layout:** `README.md`, `src/urbanmind/`, `tests/`, `data/`, `artifacts/`, `docs/`, `notebooks/` (research notebooks), `Dockerfile`, `.gitignore`, `run_app.py`.

---

## 9. Limitations and Future Work

| Limitation | Mitigation / next step |
|:--|:--|
| CAPEX, price and yield are indicative (`assumed_scale`) | Replace with municipal tender data in the pilot phase. |
| Winner-of-six selection is optimistic | CIs are published; a nested selection loop is the next rigor step. |
| OSM building and speed gaps | Add Microsoft/Google footprints; ingest probe-speed data to un-defer Target 2. |
| Single-city coverage (Cairo) | Same pipeline is city-agnostic (H3 + open data) — Alexandria, Port Said and New Administrative Capital are Phase 3–4. |
| Satellite LST/NO₂ are seasonal composites | Add time-series for trend and forecasting. |

## Appendix — Reproducibility

| Item | Value |
|:--|:--|
| Random seed | `RANDOM_STATE = 42` |
| Data files | `data/urbanmind_19layers_verified.csv` (3,489 × 89), `data/urbanmind_final_model_ready.csv` (3,489 × 120) |
| Model artifact | `artifacts/urbanmind_models_v2.joblib`, metrics in `artifacts/benchmark_summary_v2.json` |
| Audit | `docs/DATA_INTEGRITY_AUDIT_19LAYERS.md` |
| Figures | regenerated by `docs/archive/build_report_figures.py` from the shipped data |
