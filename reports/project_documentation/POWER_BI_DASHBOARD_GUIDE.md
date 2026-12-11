# Power BI Dashboard Guide

Active project: `powerbi/PredMaint_Fixed_Project_New/`  
Entry file: `Usyad Power Bi report.pbip`  
Saved measures: **52** in `_Measures.tmdl`  
Pages: **7** (from `Report/definition/pages/pages.json`)

This guide describes the **saved** report definition. Unsaved Desktop edits are not visible here.

---

## Power BI building blocks (short)

| Concept | Meaning in this project |
|---|---|
| PBIX | Single binary report file (not the primary deliverable here) |
| PBIP | Folder-based project with separate Report + SemanticModel |
| Report | Pages and visuals (`Usyad Power Bi report.Report`) |
| Semantic Model | Tables, relationships, measures (TMDL) |
| TMDL | Text definition of the model |
| DAX | Measure/calculated-column formulas |
| Power Query | M queries that import SQL/CSV |
| Import mode | Mart tables cached in the model on refresh |
| Tabular Editor 2 | Used with `.csx` scripts under `reports/powerbi_dax/` to create measures |

Historical folder `PredMaint_Fixed_Project_old` uses CSV sources and an empty `_Measures` table. Its `Usyad Power Bi report(1).pbip` matches the old entry file and is not the active project.

---

## Semantic model inventory

### Tables
7 dimensions, 6 facts, plus `GA_Convergence`, `RuleCatalog`, `_Measures`.

### Relationships
22 total: 20 active, 2 inactive (`DimTechnician→DimPlant`, `FactEngineHealth.plant_key→DimPlant`).

### Calculated columns
- `FactEngineHealth[Health Index Bin]`, `[Health Index Bin Sort]`
- `FactSchedule[Schedule Date]`

### Measure count
**52** named measures on `_Measures`.

---

## All measures (summary)

| Measure | Purpose | Primary sources | Unit/format | Typical page |
|---|---|---|---|---|
| Total Engines | Distinct engines in health fact | FactEngineHealth | whole number | Executive, Fleet, Model |
| Critical Engines | Engines with risk Critical | FactEngineHealth | whole number | Executive, Fleet |
| At-Risk % | Critical+Warning / Total | FactEngineHealth | % | Executive |
| Total Alerts | Alert row count | FactAlert | whole number | Executive, Alerts |
| Engines With Alert | Distinct engines with alerts | FactAlert | whole number | Alerts |
| Avg Health Index | Mean health | FactEngineHealth | number | Fleet |
| Min Predicted RUL | Minimum predicted RUL | FactRULPrediction | cycles | Executive, Watchlist |
| Total Maintenance Cost | Sum cost | FactMaintenance | currency | Maintenance |
| Estimated Cost Avoided | Intentional blank | — | blank | Executive |
| Labor Cost Saving % | (Greedy−GA labor)/Greedy | FactModelMetric via DimModel | format `0` | Executive, Scheduling |
| GA Labor Cost / Greedy Labor Cost | Metric labor_cost | FactModelMetric | number | helpers |
| Headline Executive | Text summary of critical engines | measures | text | Executive |
| Lowest RUL Rank | Dense rank by Min Predicted RUL | DimEngine + measure | rank | Executive |
| Avg Cycles Run | Mean cycles_run | FactEngineHealth | cycles | Fleet |
| Avg Days Since Maintenance | Avg days from last_maintenance to snapshot date | FactEngineHealth, DimDate | days | Fleet |
| Engines Never Maintained | Engines with blank last_maintenance | FactEngineHealth | count | Fleet |
| Avg Predicted RUL | Avg RUL for selected ML (default XGB) | FactRULPrediction, DimModel | cycles | defined; unused on page |
| Avg Failure Prob 30d | Avg failure probability for selected ML | FactRULPrediction | % | Watchlist |
| Engines RUL under 30 | Count engines with predicted_rul < 30 | FactRULPrediction | count | Watchlist |
| Engines Prob over 70% | Count engines with failure_prob_30 > 0.7 | FactRULPrediction | count | Watchlist |
| Expected Failures 30d | Sum of failure_prob_30 | FactRULPrediction | number | Watchlist |
| Critical Alerts | Alerts with severity Critical | FactAlert | count | Alerts |
| Alert Coverage % | Engines With Alert / Total Engines | FactAlert, FactEngineHealth | % | Alerts |
| Rule Hits | Alerts containing selected RuleCatalog id | FactAlert, RuleCatalog | count | Alerts |
| Work Orders | Distinct work_order_id | FactMaintenance | count | Maintenance |
| Total Maintenance Hours | Sum duration_hours | FactMaintenance | hours | Maintenance |
| Avg Cost per Work Order | Cost / work orders | FactMaintenance | currency | Maintenance |
| Corrective Cost % | Repair+Replacement share of cost | FactMaintenance | % | Maintenance |
| GA/Greedy Travel km | travel_km metrics | FactModelMetric | km | helpers |
| Travel km Saved | Greedy − GA travel | measures | km | Scheduling |
| GA/Greedy Fitness | fitness metrics | FactModelMetric | score | helpers |
| Fitness Improvement % | (Greedy−GA)/Greedy fitness | measures | % | Scheduling |
| Scheduled Hours | Sum slot_hours | FactSchedule | hours | Scheduling |
| Scheduled Jobs | Sum assignment_count | FactSchedule | count | Scheduling |
| Technician Utilization % | GA hours / capacity | FactSchedule, DimTechnician | % | Scheduling |
| XGB RMSE / LR RMSE | test_rmse_true | FactModelMetric | RMSE | Model |
| Model RMSE / NASA / Precision / Recall / F1 | selected ML metrics | FactModelMetric | mixed | Model |
| NASA Improvement % | (LR NASA − XGB NASA)/LR NASA | measures | % | Model |
| TP/FP/FN/TN | Confusion counts | FactModelMetric | count | defined; unused visually |
| Engines by Health Bin | Distinct engines (for bin charts) | FactEngineHealth | count | unused; charts use Total Engines |
| Scheduling Labor Cost | Sum FactSchedule[est_cost] | FactSchedule | currency | Scheduling |

### Measures that ignore normal slicer expectations / use fixed filters
- Estimated Cost Avoided always blank.
- Many Watchlist/Model measures force ML set {XGBoost, LinearRegression} and default to XGBoost.
- Executive Top-5 table visual hard-filters `model_name = XGBoost`.
- Model combo/table visuals filter to LinearRegression + XGBoost only.
- Scheduling labor/travel/fitness helpers filter DimModel to GA/GREEDY names.

### Blank / risky measures
| Measure | Issue |
|---|---|
| Estimated Cost Avoided | `BLANK()` by design |
| Labor Cost Saving % | Correct ratio, wrong formatString (`0`) |
| GA/Greedy Labor via DimModel | Works with polluted DimModel; DimMethod + FactSchedule is the cleaner design (`proposed_measure_corrections.csx`) |
| Avg Predicted RUL, TP/FP/FN/TN | Exist but not bound to a card/visual in the saved report |

Expected baselines from `reports/powerbi_dax/validation_checklist.md` (verified SQL notes 2026-11-14): Total Engines 100; Critical 20; At-Risk 35%; Alerts 43; Work Orders 835; Labor saving ≈ 32.52%.

---

## Page 1 — Executive Summary

**Page id:** `85cd6ad74cbe4d618e83`  
**Question answered:** What is the fleet’s overall risk and alert posture right now?

### Visuals

| Visual | Visual Type | Source Table | Field/Measure | Interpretation |
|---|---|---|---|---|
| KPI Total Engines | card | FactEngineHealth | Total Engines | Size of monitored test fleet snapshot (100) |
| KPI Critical Engines | card | FactEngineHealth | Critical Engines | Engines in Critical risk |
| KPI At-Risk % | card | FactEngineHealth | At-Risk % | Share Critical+Warning |
| KPI Estimated Cost Avoided | card | — | Estimated Cost Avoided | Always blank |
| KPI Labor Cost Saving % | card | FactModelMetric | Labor Cost Saving % | GA vs Greedy labor improvement |
| Headline | textbox | measures | Headline Executive | “N of M engines are currently critical…” |
| Risk mix | donut | FactEngineHealth | Total Engines × risk_level | Fleet risk distribution |
| Critical by plant | clustered bar | DimPlant, FactEngineHealth | Critical Engines × plant_name | Where critical engines sit |
| Alerts by severity | clustered column | FactAlert | Total Alerts × severity | Alert pressure by severity |
| Top 5 lowest RUL | table | DimEngine, FactRULPrediction | engine_id, plant_id, risk_level, Min Predicted RUL, Lowest RUL Rank | Urgent engines (XGBoost filter, TopN 5) |
| Page navigator | navigator | — | — | Jump across pages |

**Slicers:** none on this page.  
**Business decisions:** escalate critical plants; prioritize lowest-RUL engines; communicate at-risk percentage to leadership.

### How to Present This Page During the Viva
“This is our management overview. We show how many engines are critical, what share is at risk, alert volume, and the five worst RUL engines under XGBoost. The cost-avoided card is blank on purpose because we did not invent an ROI model.”

---

## Page 2 — Fleet Health & Risk

**Page id:** `c6df6d1b5e3641cba18e`  
**Question answered:** How healthy is the fleet geographically and by degradation pattern?

### Visuals

| Visual | Visual Type | Source | Field/Measure | Interpretation |
|---|---|---|---|---|
| Avg Health Index | card | FactEngineHealth | Avg Health Index | Average IsolationForest-based health |
| Avg Cycles Run | card | FactEngineHealth | Avg Cycles Run | Average operating age in cycles |
| Avg Days Since Maintenance | card | FactEngineHealth, DimDate | Avg Days Since Maintenance | Maintenance recency |
| Engines Never Maintained | card | FactEngineHealth | Engines Never Maintained | Expected 0 in recorded checklist |
| Plant risk map | map | DimPlant | city/lat/long + Critical Engines | Geographic critical concentration |
| Risk by plant | 100% stacked bar | DimPlant, FactEngineHealth | Total Engines × plant × risk_level | Risk mix per plant |
| Health bins | clustered column | FactEngineHealth | Total Engines × Health Index Bin × risk_level | Distribution of health scores |
| Cycles vs health | scatter | FactEngineHealth | cycles_run × health_index by risk | Whether high-cycle engines look weaker |

**Slicers:** risk_level, plant_name, degradation_stage.  
**Filter path:** plant slicer flows DimPlant → DimEngine → FactEngineHealth.

### How to Present This Page During the Viva
“This page explains fleet condition. Health index, cycles, and days since maintenance summarize reliability. The map and plant bars show where risk concentrates, and the scatter checks the relationship between age and health.”

---

## Page 3 — Engine Watchlist

**Page id:** `ffee9877cdff4979a56a`  
**Question answered:** Which engines need immediate watch under the selected ML model?

### Visuals

| Visual | Visual Type | Source | Field/Measure | Interpretation |
|---|---|---|---|---|
| Engines RUL under 30 | card | FactRULPrediction | Engines RUL under 30 | Count of low-RUL engines |
| Engines Prob over 70% | card | FactRULPrediction | Engines Prob over 70% | High failure-probability engines |
| Expected Failures 30d | card (appears twice) | FactRULPrediction | Expected Failures 30d | Sum of probabilities (expected count) |
| Watchlist table | table | Engine/Plant/Health/RUL | engine_id, plant_name, health_index, Min Predicted RUL, failure_prob_30 | Operator worklist |
| RUL vs probability | scatter | FactRULPrediction | predicted_rul × failure_prob_30 | Risk trade-off cloud |
| Lowest RUL engines | clustered bar | FactRULPrediction | Top 10 Min Predicted RUL by engine_uid | Worst RUL ranking |
| Avg failure prob by plant | clustered bar | FactRULPrediction, DimPlant | Avg Failure Prob 30d × plant | Plant-level failure pressure |

**Slicers:** DimModel[model_name] (Model), FactEngineHealth[risk_level] (label typo “Rsik Level” in report), DimPlant[plant_name].  
**Note:** Avg Predicted RUL measure exists but is not used as a card in the saved visuals.

### How to Present This Page During the Viva
“Watchlist is for planners. I can switch between XGBoost and Linear Regression, filter by plant or risk, and immediately see low-RUL and high-probability engines. Expected Failures is the sum of probabilities, not a hard count of failed engines.”

---

## Page 4 — Alerts & Expert Rules

**Page id:** `26002cb9fba64157bae6`  
**Question answered:** What alerts fired, how severe are they, and which expert rules caused them?

### Expert rules (from `sql/08_create_gold.sql` / `ml/run_gold.py`)

| Rule | Meaning | Severity | Action |
|---|---|---|---|
| R1 | RUL < 30 and health < 30 | Critical | Immediate inspection |
| R2 | failure_prob_30 > 0.70 | Critical | Ground engine and plan replacement |
| R3 | predicted RUL 30–60 | High | Inspect within seven days |
| R4 | Degrading and >90 days since maintenance | Medium | Plan maintenance |
| R5 | s4_sm or s11_sm > healthy mean + 2σ | Medium | Check temperature and pressure |
| R6 | R3 and R5 both fired | High | Priority inspection |

### Visuals

| Visual | Visual Type | Source | Field/Measure | Interpretation |
|---|---|---|---|---|
| Total Alerts | card | FactAlert | Total Alerts | Alert volume (43 in checklist) |
| Critical Alerts | card | FactAlert | Critical Alerts | Critical subset |
| Engines With Alert | card | FactAlert | Engines With Alert | Coverage count |
| Alert Coverage % | card | FactAlert/Health | Alert Coverage % | Share of fleet with ≥1 alert |
| Alerts by severity | clustered column | FactAlert | Total Alerts × severity | Severity mix |
| Rule Hits | clustered bar | RuleCatalog, FactAlert | Rule Hits × rule_id | How often each rule fires |
| Alerts by plant | clustered bar | DimPlant, FactAlert | Total Alerts × plant_name | Geographic alert load |
| Actions | treemap | FactAlert | Total Alerts × recommended_action | Action mix |
| Alert details | table | FactAlert | engine_key, severity, rules_fired, recommended_action | Drill to engines |

**Slicers:** none. Rule Hits uses disconnected RuleCatalog through the measure.

### How to Present This Page During the Viva
“Alerts combine ML outputs with expert rules. One engine can fire multiple rules, stored in `rules_fired`, while the alert severity/action come from the highest-priority rule. Rule Hits shows frequency for R1 through R6.”

---

## Page 5 — Maintenance & Cost

**Page id:** `fa987b739f9f4f0788c4`  
**Question answered:** What did historical (synthetic) maintenance cost and effort look like?

### Visuals

| Visual | Visual Type | Source | Field/Measure | Interpretation |
|---|---|---|---|---|
| Total Maintenance Cost | card | FactMaintenance | Total Maintenance Cost | Fleet work-order spend |
| Work Orders | card | FactMaintenance | Work Orders | 835 cleaned orders |
| Corrective Cost % | card | FactMaintenance | Corrective Cost % | Repair+Replacement share |
| Avg Cost per Work Order | card | FactMaintenance | Avg Cost per Work Order | Unit cost |
| Total Maintenance Hours | card | FactMaintenance | Total Maintenance Hours | Labor hours |
| Cost trend | column | DimDate, FactMaintenance | Total Maintenance Cost × year_month | Time trend (type not stacked in saved visual) |
| Cost by type | clustered column | FactMaintenance | Avg Cost per Work Order × maintenance_type | Type comparison |
| Cost by technician | clustered bar | DimTechnician, FactMaintenance | Total Maintenance Cost × technician_name | Who spent most |
| Plant × type | matrix | DimPlant, FactMaintenance | Total Maintenance Cost | Cross tab of location and category |

**Important:** costs are synthetic demonstration values.

### How to Present This Page During the Viva
“This page shows maintenance workload and cost structure from our synthetic maintenance log after Silver cleaning. I would tell the examiner these currency figures support dashboard design, not real finance.”

---

## Page 6 — Smart Scheduling

**Page id:** `7178009ba18c4002be5b`  
**Question answered:** Did the Genetic Algorithm improve the maintenance schedule versus Greedy?

### Visuals

| Visual | Visual Type | Source | Field/Measure | Interpretation |
|---|---|---|---|---|
| Labor Cost Saving % | card | metrics | Labor Cost Saving % | Labor improvement GA vs Greedy |
| Travel km Saved | card | metrics | Travel km Saved | Distance reduction |
| Fitness Improvement % | card | metrics | Fitness Improvement % | Overall objective improvement |
| Technician Utilization % | card | FactSchedule, DimTechnician | Technician Utilization % | Capacity usage under GA |
| Labor by method | clustered column | FactSchedule, DimMethod | Scheduling Labor Cost × method_name | GA vs Greedy est_cost |
| GA convergence | line | GA_Convergence | generation × best_fitness | Why fitness falls over generations |
| Hours by technician/method | clustered bar | FactSchedule, DimTechnician, DimMethod | Scheduled Hours | Workload distribution |
| Jobs by plant | donut | FactSchedule, DimPlant | Scheduled Jobs × plant_name | Where jobs were assigned |

Recorded results: Greedy fitness ≈ 3829.8; GA ≈ 2877.2; both 30 jobs; overlaps 0.

**Missing vs some docs:** technician × date matrix not present in saved visuals.

### How to Present This Page During the Viva
“After identifying risky engines we schedule 30 jobs. Greedy is the baseline; GA searches for better assignments. The convergence line decreases because lower fitness is better. Labor and travel savings come from the stored comparison metrics.”

---

## Page 7 — Model Performance

**Page id:** `d872a1e6db7046959d39`  
**Question answered:** Which predictive model performed better on the held-out test engines?

### Visuals

| Visual | Visual Type | Source | Field/Measure | Interpretation |
|---|---|---|---|---|
| XGB RMSE | card | FactModelMetric | XGB RMSE | XGBoost test RMSE ≈ 19.46 |
| LR RMSE | card | FactModelMetric | LR RMSE | Linear Regression ≈ 22.67 |
| NASA Improvement % | card | measures | NASA Improvement % | Relative NASA Score gain of XGB over LR |
| Model Recall | card | FactModelMetric | Model Recall | Classification recall for selected ML |
| RMSE + NASA combo | line + column | FactModelMetric, DimModel | Model RMSE, Model NASA Score × model | Regression comparison (XGB+LR filter) |
| Precision/Recall/F1 | clustered column | FactModelMetric | Model Precision/Recall/F1 × model | Classifier quality |
| Metrics table | table | FactModelMetric, DimModel | model_name, metric_name, metric_value | Raw metric rows |
| Risk donut | donut | FactEngineHealth | Total Engines × risk_level | Likely leftover visual; not a model metric |

**Important clarifications**
- GA and GREEDY are schedulers, not ML models, even though they appear in DimModel/FactModelMetric.
- Confusion-matrix measures TP/FP/FN/TN exist but no confusion-matrix visual was found.
- SHAP image is not embedded as a report visual (PNG may exist under `docs/gold_results/`).

### How to Present This Page During the Viva
“This page compares Linear Regression and XGBoost on the NASA test engines. XGBoost has lower RMSE and a better NASA Score. Classification metrics come from the paired classifiers. If I select GA in DimModel elsewhere, that is a scheduling label, not a regression model.”

---

## Refresh and discrepancy notes

1. Mart tables: Import from SQL Server.
2. `GA_Convergence`: CSV path may need retargeting if the absolute backup path is missing.
3. README in the Power BI folder still says measures are empty — outdated.
4. Wireframe PDF may differ from finished visuals (duplicate Expected Failures card; missing confusion matrix; maintenance trend without type stack).
5. Live CSV vs SQL audit: 9 PASS / 4 FAIL (`reports/powerbi_live_data_comparison.md`).
