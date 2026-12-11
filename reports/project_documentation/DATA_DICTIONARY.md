# Data Dictionary — PredMaintDW

This dictionary covers important tables across staging, bronze, silver, gold, mart, and key Power BI objects. Types come from SQL DDL. Example values are from repository source files or labeled as illustrative when not verified from a live query.

---

## Key business terms

| Term | Meaning | Where it appears |
|---|---|---|
| **Operating cycle** | One recorded operating unit for an engine in C-MAPSS (not necessarily a calendar day). Cycle 1 is the first observation for that engine. | `cycle` in sensors / `silver.engine_cycles` |
| **RUL (Remaining Useful Life)** | Cycles remaining until failure (or until the NASA truth horizon for test engines). | `rul`, `true_rul`, `predicted_rul` |
| **RUL capped** | RUL clipped at 125 for training stability (`RUL_CAP` in `etl/config.py`). | `rul_capped` |
| **Health index** | 0–100 score derived from IsolationForest anomaly distance in `ml/models.py`. Higher is healthier. | `gold.engine_health.health_index` |
| **Failure probability** | Model probability that RUL ≤ 30 cycles (`failure_prob_30`). Not a calibrated calendar-day probability. | `gold.ml_predictions` |
| **Risk level** | Critical / Warning / Healthy from thresholds in `gold.risk_thresholds` (30/0.70 and 60/0.40). | `risk_level` |
| **Degradation stage** | KMeans cluster label: Critical, Degrading, or Healthy. | `degradation_stage` |
| **Maintenance duration / cost** | Synthetic work-order hours and cost after Silver typing/imputation. | `silver.maintenance`, `FactMaintenance` |
| **Fitness score** | GA/Greedy objective; **lower is better**. | `gold.model_metrics`, GA_Convergence |
| **Travel distance** | Haversine km between engine plant and technician home plant. | scheduler `travel_km` |
| **Technician utilization** | DAX: GA scheduled hours ÷ (sum of technician weekly max hours × week span). | measure `Technician Utilization %` |

---

## Staging (`stg`)

Created in `sql/01_create_database_and_staging.sql`. Loaded by `etl/load_staging.py`.

| Schema | Table | Column | SQL Data Type | Meaning | Unit | Example Value | Origin/Transformation |
|---|---|---|---|---|---|---|---|
| stg | sensors | split | VARCHAR(5) | train or test partition | — | train | Loader adds from file choice |
| stg | sensors | engine_id | INT | NASA engine id within split | — | 1 | `train_FD001.txt` / `test_FD001.txt` |
| stg | sensors | cycle | INT | Operating cycle number | cycles | 1 | NASA |
| stg | sensors | setting_1..3 | FLOAT | Operational settings | NASA units | -0.0007 | NASA |
| stg | sensors | sensor_1..21 | FLOAT | Raw sensor channels | NASA units | 518.67 | NASA |
| stg | rul_truth | engine_id | INT | Test engine id 1–100 | — | 1 | Line order in `RUL_FD001.txt` |
| stg | rul_truth | true_rul | INT | Remaining cycles at end of test trajectory | cycles | 112 | NASA RUL file |
| stg | plants | plant_id | INT | Plant key | — | 1 | `plants.csv` synthetic |
| stg | plants | plant_name | VARCHAR(100) | Plant name | — | Karachi Hub | synthetic |
| stg | plants | city/province/country | VARCHAR(60) | Location text | — | Karachi / Sindh / Pakistan | synthetic |
| stg | plants | latitude/longitude | FLOAT | Coordinates | degrees | 24.8607, 67.0011 | synthetic |
| stg | technicians | technician_id | INT | Technician key | — | 1 | synthetic |
| stg | technicians | name | VARCHAR(100) | Person name | — | (see CSV) | synthetic |
| stg | technicians | plant_id | INT | Home plant | — | 1 | synthetic |
| stg | technicians | skill_level | VARCHAR(20) | Skill label | — | Senior | synthetic |
| stg | technicians | hourly_rate | FLOAT | Labor rate | currency/hour | (see CSV) | synthetic |
| stg | technicians | max_hours_per_week | INT | Capacity | hours/week | (see CSV) | synthetic |
| stg | engine_master | engine_uid | INT | Global engine key | — | 1 or 1001 | train=id; test=1000+id |
| stg | engine_master | engine_id | INT | NASA id within split | — | 1 | synthetic mapping |
| stg | engine_master | split | VARCHAR(5) | train/test | — | train | synthetic |
| stg | engine_master | plant_id | INT | Assigned plant | — | 5 | synthetic |
| stg | engine_master | commission_date | DATE | Start date for cycle calendar | date | 2023-06-09 | synthetic |
| stg | maintenance | work_order_id | INT | Work order id (may duplicate in raw) | — | (CSV) | synthetic dirty data |
| stg | maintenance | engine_uid | INT | Engine serviced | — | (CSV) | synthetic |
| stg | maintenance | work_date | VARCHAR(20) | Date as text before Silver | — | (CSV) | synthetic |
| stg | maintenance | type | VARCHAR(30) | Inspection/Repair/Replacement variants | — | (CSV) | synthetic |
| stg | maintenance | technician_id | INT | Who performed work | — | (CSV) | synthetic |
| stg | maintenance | duration_hours | VARCHAR(20) | Hours as text; may be null | hours | NULL possible | synthetic |
| stg | maintenance | cost | VARCHAR(20) | Cost as text | currency | (CSV) | synthetic |

---

## Bronze (`bronze`)

Same business columns as staging, plus lineage:

| Schema | Table | Column | SQL Data Type | Meaning | Unit | Example Value | Origin/Transformation |
|---|---|---|---|---|---|---|---|
| bronze | * (all six) | batch_id | UNIQUEIDENTIFIER | Bronze load batch id | — | NEWID() | `bronze.usp_load_bronze` |
| bronze | * | load_ts | DATETIME2 | Load timestamp | — | SYSDATETIME() | procedure |
| bronze | * | source_file | VARCHAR(100) | Provenance file name | — | train_FD001.txt | mapped in procedure |

Bronze tables: `sensors`, `rul_truth`, `plants`, `technicians`, `engine_master`, `maintenance`.

---

## Silver (`silver`)

| Schema | Table | Column | SQL Data Type | Meaning | Unit | Example | Origin/Transformation |
|---|---|---|---|---|---|---|---|
| silver | plants | plant_id | INT PK | Plant | — | 1 | trimmed/cleaned from bronze |
| silver | technicians | skill_level | VARCHAR | Normalized Junior/Mid/Senior | — | Senior | CASE normalization |
| silver | engine_master | engine_uid | INT PK | Global engine id | — | 1001 | validated test = 1000+id |
| silver | rul_truth | true_rul | INT | NASA test RUL | cycles | 112 | typed |
| silver | maintenance | work_date | DATE | Work date | date | — | TRY_CONVERT |
| silver | maintenance | duration_hours | DECIMAL(8,2) | Duration | hours | — | TRY_CONVERT + median impute |
| silver | maintenance | cost | DECIMAL(12,2) | Cost | currency | — | TRY_CONVERT |
| silver | maintenance | is_imputed | BIT | 1 if duration imputed | flag | 0/1 | PERCENTILE_CONT median by type |
| silver | engine_cycles | engine_uid, cycle | INT PK | Cycle grain | — | 1,1 | join master + sensors |
| silver | engine_cycles | cycle_date | DATE | Calendar date of cycle | date | — | DATEADD(DAY, cycle-1, commission_date) |
| silver | engine_cycles | setting_1..3 | FLOAT | Settings | NASA | — | kept |
| silver | engine_cycles | s2,s3,s4,... | FLOAT | Kept sensors (14) | NASA | — | dropped constant sensors |
| silver | engine_cycles | *_sm | FLOAT | 5-cycle rolling average | NASA | — | window AVG ROWS 4 PRECEDING |
| silver | engine_cycles | rul | INT | True RUL at cycle | cycles | — | train: max-cycle; test: max-cycle+true_rul |
| silver | engine_cycles | rul_capped | INT | min(rul,125) | cycles | ≤125 | CASE |

---

## Gold (`gold`)

| Schema | Table | Column | SQL Data Type | Meaning | Unit | Example / note | Origin |
|---|---|---|---|---|---|---|---|
| gold | run_control | run_id | UNIQUEIDENTIFIER PK | Gold run id | — | — | `ml/run_gold.py` |
| gold | run_control | bronze_batch_id | UNIQUEIDENTIFIER | Source bronze batch | — | — | Python |
| gold | run_control | source_version | VARCHAR(100) | Version label | — | — | Python |
| gold | engine_health | engine_uid | INT PK | Test engine | — | 1001–1100 | Python |
| gold | engine_health | cycles_run | INT | Last observed cycle count | cycles | — | Silver last cycle |
| gold | engine_health | health_index | DECIMAL(5,2) | Health 0–100 | score | ≈30.8 avg in checklist | IsolationForest |
| gold | engine_health | degradation_stage | VARCHAR(10) | Critical/Degrading/Healthy | — | — | KMeans |
| gold | engine_health | risk_level | VARCHAR(10) | Critical/Warning/Healthy | — | Critical 20 in checklist | thresholds |
| gold | ml_predictions | model_name | VARCHAR(50) | LinearRegression or XGBoost | — | XGBoost | Python |
| gold | ml_predictions | predicted_rul | FLOAT | Predicted RUL | cycles | ≥0 | regressor |
| gold | ml_predictions | failure_prob_30 | FLOAT | P(fail within 30 cycles) | probability | 0–1 | classifier |
| gold | model_metrics | metric | VARCHAR(50) | Metric name | varies | test_rmse_true | models/scheduler |
| gold | model_metrics | value | FLOAT | Metric value | varies | 19.46 | CSV/DB |
| gold | risk_thresholds | critical_rul | FLOAT | Critical RUL cutoff | cycles | 30 | seeded SQL |
| gold | risk_thresholds | critical_probability | FLOAT | Critical prob cutoff | prob | 0.70 | seeded |
| gold | risk_thresholds | warning_rul | FLOAT | Warning RUL cutoff | cycles | 60 | seeded |
| gold | risk_thresholds | warning_probability | FLOAT | Warning prob cutoff | prob | 0.40 | seeded |
| gold | rule_catalog | rule_id | VARCHAR(5) | R1–R6 | — | R1 | seeded SQL |
| gold | alerts | severity | VARCHAR(10) | Highest fired severity | — | Critical | expert rules |
| gold | alerts | action | VARCHAR(100) | Recommended action | — | Immediate inspection | rule catalog |
| gold | alerts | rules_fired | VARCHAR(300) | Comma-separated rule ids | — | R3,R5,R6 | Python |
| gold | work_order_schedule | method | VARCHAR(10) | GA or GREEDY | — | GA | scheduler |
| gold | work_order_schedule | slot_start | DATETIME2 | Scheduled start | datetime | — | scheduler |
| gold | work_order_schedule | slot_hours | DECIMAL(5,1) | Job length | hours | 4 | SLOT_HOURS |
| gold | work_order_schedule | est_cost | DECIMAL(12,2) | Estimated labor cost | currency | — | rate × hours |

---

## Mart dimensions and facts

### Dimensions

| Schema | Table | Column | Type | Meaning |
|---|---|---|---|---|
| mart | DimDate | date_key | INT PK | YYYYMMDD surrogate |
| mart | DimDate | full_date | DATE | Calendar date |
| mart | DimEngine | engine_key | INT IDENTITY PK | Surrogate engine key |
| mart | DimEngine | engine_uid | INT UNIQUE | Natural engine key |
| mart | DimPlant | plant_key | INT IDENTITY PK | Surrogate plant key |
| mart | DimTechnician | technician_key | INT IDENTITY PK | Surrogate tech key |
| mart | DimModel | model_key | INT IDENTITY PK | Includes ML names **and** GA/GREEDY |
| mart | DimMethod | method_key | INT IDENTITY PK | GA / GREEDY |
| mart | DimRun | run_key | INT IDENTITY PK | Surrogate for gold run |

### Facts (important measure columns)

| Schema | Table | Column | Meaning | Unit |
|---|---|---|---|---|
| mart | FactEngineHealth | health_index | Health score | 0–100 |
| mart | FactEngineHealth | cycles_run | Cycles completed | cycles |
| mart | FactEngineHealth | risk_level | Risk band | category |
| mart | FactRULPrediction | predicted_rul | Model RUL | cycles |
| mart | FactRULPrediction | failure_prob_30 | Failure probability | 0–1 |
| mart | FactAlert | severity / recommended_action / rules_fired | Alert payload | — |
| mart | FactMaintenance | duration_hours / maintenance_cost / maintenance_type | Work-order metrics | hours / currency |
| mart | FactSchedule | slot_hours / est_cost / assignment_count | Schedule metrics | hours / currency / count |
| mart | FactModelMetric | metric_name / metric_value | Evaluation & fitness metrics | varies |

---

## Power BI-only objects

### Calculated columns (saved semantic model)

| Table | Column | Type | Meaning |
|---|---|---|---|
| FactEngineHealth | Health Index Bin | calculated | Bins `00–19` … `80–100` |
| FactEngineHealth | Health Index Bin Sort | calculated | Sort key 1–5 |
| FactSchedule | Schedule Date | calculated | Date from `slot_start` |

### DAX measures

There are **52** named measures on `_Measures`. They are not physical SQL columns. Full formulas are in:

`powerbi/PredMaint_Fixed_Project_New/Usyad Power Bi report.SemanticModel/definition/tables/_Measures.tmdl`

Notable special cases:

| Measure | Behavior |
|---|---|
| Estimated Cost Avoided | Always `BLANK()` |
| Labor Cost Saving % | Uses GA/GREEDY via DimModel metric path; formatString currently `0` (not %) |
| Rule Hits | Parses `FactAlert[rules_fired]` against disconnected `RuleCatalog` |
| Watchlist / Model measures | Default to XGBoost when both ML models are in filter context |

### Disconnected / extra tables

| Table | Source | Role |
|---|---|---|
| RuleCatalog | Inline TMDL table | R1–R6 labels for Rule Hits chart |
| GA_Convergence | CSV via Power Query | generation vs best_fitness line chart |
| _Measures | Empty stub `#table` | Host for DAX measures |

---

## Example NASA sensor record (from `data/raw/train_FD001.txt`)

Whitespace-separated, no header. First row begins:

`1 1 -0.0007 -0.0004 100.0 518.67 641.82 ...`

Interpretation:

- engine_id = 1  
- cycle = 1  
- setting_1 = -0.0007  
- setting_2 = -0.0004  
- setting_3 = 100.0  
- sensor_1 = 518.67  
- remaining fields = sensor_2 … sensor_21  

---

## Example RUL truth

From `data/raw/RUL_FD001.txt` first lines: `112`, `98`, `69` → engines 1, 2, 3 of the test split after loader mapping.
