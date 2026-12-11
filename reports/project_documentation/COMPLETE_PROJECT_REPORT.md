# COMPLETE PROJECT REPORT — PredMaintDW

**Predictive Maintenance Data Warehouse and Business Intelligence**  
FAST-NUCES Karachi — Data Warehousing & Business Intelligence  
Team (from root README): Bazyl Sheikh (24K-2532), Umer Hafeez (24K-2519), Usayd Arsalan (24K-2553)

This report is based on inspection of the actual repository. Claims cite file paths. Items that could not be verified from files are marked clearly.

Companion documents in this folder:
- `POWER_BI_DASHBOARD_GUIDE.md`
- `DATA_DICTIONARY.md`
- `PROJECT_EXECUTION_GUIDE.md`
- `VIVA_PREPARATION.md`
- `PROJECT_ARCHITECTURE.md`
- `PROJECT_SUMMARY_5_MINUTES.md`
- `EVIDENCE_AND_GAPS.md`

---

# Chapter 1: Project Overview

## 1.1 What predictive maintenance means

Predictive maintenance estimates the future condition of equipment and schedules service **before** failure. Instead of waiting for a breakdown, the organization uses sensor history and models to answer: “How much life remains?” and “Which assets need attention first?”

## 1.2 Problem this project solves

Industrial engines generate continuous sensor streams. Without a warehouse and analytics layer, that data stays fragmented: CSV files, ad-hoc notebooks, and gut-feel maintenance planning. PredMaintDW builds one end-to-end path from NASA turbofan sensor data to cleaned warehouse tables, ML risk scores, technician schedules, and a Power BI decision dashboard.

## 1.3 Why reactive maintenance is inefficient

Reactive maintenance repairs assets only after failure. That causes unplanned downtime, emergency labor, secondary damage, and poor spare-parts planning. Even fixed-interval preventive maintenance can over-service healthy engines or under-service degrading ones. Predictive maintenance aims to intervene when risk is high.

## 1.4 Why a data warehouse helps

A warehouse:
- integrates NASA sensors with operational context (plants, technicians, maintenance);
- stores lineage and history (Bronze batches);
- standardizes cleaning (Silver);
- publishes analytics-ready outputs (Gold/Mart);
- feeds Power BI through a stable star schema.

## 1.5 Role of machine learning

ML estimates:
- **Remaining Useful Life (RUL)** — cycles left;
- **failure probability within 30 cycles**;
- **health index / degradation stage** (IsolationForest + KMeans).

These scores turn raw sensors into actionable risk labels.

## 1.6 Why scheduling optimization is needed

Knowing an engine is risky is not enough. Technicians have limited hours, skills, and home plants. Travel and conflicts matter. After risk identification, Greedy and Genetic Algorithm schedulers assign inspection jobs.

## 1.7 What Power BI contributes

Power BI turns mart tables into seven interactive pages for executives, reliability engineers, and planners: fleet risk, watchlists, alerts, costs, schedules, and model quality.

## 1.8 End-to-end example

1. Engine 1001 (test engine 1) produces many cycle rows of settings and sensors.  
2. Data lands in `stg.sensors`, then Bronze with `batch_id` / `source_file`.  
3. Silver builds smoothed sensors and RUL.  
4. Gold ML predicts RUL and failure probability; health and risk are assigned.  
5. If rules R1–R6 fire, an alert is stored.  
6. If risk is Critical/Warning, the engine may enter the top-30 schedule set.  
7. Power BI shows the engine on Executive / Watchlist / Alerts / Scheduling pages.

## 1.9 Real vs synthetic data

| Data | Source |
|---|---|
| Sensor trajectories + RUL truth | **Real NASA C-MAPSS FD001** (`data/raw/`) |
| Plants, technicians, engine-plant mapping, maintenance log | **Synthetic** (`etl/generate_synthetic.py`, seed 42) |
| Schedule costs / fitness weights | **Synthetic demonstration** (`ml/scheduler.py`) |

## 1.10 Objectives, features, users, outcomes

**Objectives**
- Build a medallion SQL Server warehouse for predictive maintenance.
- Train and evaluate RUL/failure models.
- Generate expert alerts and optimized schedules.
- Deliver a seven-page Power BI dashboard.

**Main features**
- Staging → Bronze → Silver → Gold → Mart pipeline
- GroupKFold ML with Linear Regression / XGBoost (+ classifiers)
- Expert rules R1–R6
- Greedy vs GA scheduling
- Star-schema mart + PBIP dashboard with 52 DAX measures

**Users**
- Executives (fleet risk)
- Reliability / maintenance engineers (watchlist, alerts)
- Planners (scheduling, costs)
- Students / examiners reviewing DW+BI design

**Expected outcomes**
- Identifiable high-risk engines
- Comparable model metrics
- Demonstrable schedule improvement (GA vs Greedy)
- Interactive reporting from mart tables

**Technologies**
SQL Server, T-SQL, Python (pandas, scikit-learn, XGBoost), Power BI PBIP/TMDL/DAX, Tabular Editor 2 scripts

**Major limitations**
- Synthetic operations/finance
- FD001 only
- Incomplete orchestrator (`etl/run_pipeline.py`)
- Some Power BI/docs inconsistencies (see Chapter 13 and `EVIDENCE_AND_GAPS.md`)

---

# Chapter 2: Project Directory Structure

## 2.1 Repository tree (important paths; `.venv` omitted)

```
predmaint-dw/
├── README.md
├── requirements.txt
├── .env.example
├── data/
│   ├── raw/                 # NASA FD001 txt files
│   └── synthetic/           # plants, techs, engines, maintenance CSVs
├── docs/
│   ├── TASKS.md             # older task board (partly outdated)
│   ├── gold_results/        # model_metrics, ga_vs_greedy, ga_convergence, shap png
│   └── screenshots/
├── etl/                     # staging load + synthetic generator
├── ml/                      # models, scheduler, gold runner, shap
├── notebooks/               # README only (no ipynb in repo)
├── powerbi/
│   ├── PredMaint_Fixed_Project_New/   # ACTIVE PBIP
│   └── PredMaint_Fixed_Project_old/   # historical CSV project
├── reports/
│   ├── powerbi_dax/         # TE2 scripts + measure audits
│   ├── powerbi_*.md/csv     # schema/live audits
│   └── project_documentation/  # this documentation pack
├── sql/                     # 01–15 warehouse scripts
└── tests/                   # synthetic verify + Power BI compare scripts
```

## 2.2 Folder purposes

| Folder | Contains | Why it exists | Domain |
|---|---|---|---|
| `data/raw` | NASA txt | Immutable source sensors/RUL | Data |
| `data/synthetic` | Generated CSVs | Operational context for DW demo | Data |
| `etl` | Python loaders | Move files into SQL staging | ETL |
| `sql` | DDL/DML/procs | Create and transform warehouse layers | ETL/DW |
| `ml` | Python analytics | Gold ML, rules, scheduling | ML/Opt |
| `docs/gold_results` | CSV/PNG artifacts | Saved run outputs | Results |
| `powerbi/..._New` | PBIP report/model | Active dashboard | Power BI |
| `powerbi/..._old` | Older PBIP | Backup / CSV-era project | Historical |
| `reports/powerbi_dax` | `.csx` + audits | Measure engineering | Power BI |
| `tests` | Validation scripts | Quality / reconciliation | Testing |
| `notebooks` | README placeholder | Intended EDA/SHAP notebooks | Docs only |

## 2.3 Major scripts

| File | Purpose | Important Functions/Procedures | Inputs | Outputs | Execution Order |
|---|---|---|---|---|---|
| `etl/generate_synthetic.py` | Create ops CSVs | generator main | seed 42 | `data/synthetic/*.csv` | 1 |
| `sql/01_create_database_and_staging.sql` | DB + stg + ops | DDL | — | schemas/tables | 2 |
| `etl/load_staging.py` | Load files to stg | `create_database_engine`, `load_data` | raw+synthetic | `stg.*` | 3 |
| `sql/02_create_bronze.sql` | Bronze DDL | DDL | stg shape | `bronze.*` | 4 |
| `sql/03_load_bronze.sql` | Bronze load | `bronze.usp_load_bronze` | stg | bronze + batch | 5 |
| `sql/04_bronze_audit_constraints.sql` | Audits/constraints | SQL checks | bronze | NOT NULL audits | 6 |
| `sql/05_create_silver.sql` | Silver DDL | DDL | — | silver tables | 7 |
| `sql/06_load_silver.sql` | Silver transform | `silver.usp_load_silver` | bronze batch | silver snapshot | 8 |
| `sql/07_verification_silver.sql` | Verify silver | SELECTs | silver | diagnostics | 9 |
| `sql/08_create_gold.sql` | Gold DDL + seeds | DDL/INSERTs | — | gold + rules/thresholds | 10 |
| `ml/run_gold.py` | ML+alerts+schedule | `main`, train/predict, alerts, schedules | silver | gold + CSVs | 11 |
| `sql/09_verify_gold.sql` | Verify gold | SELECTs | gold | diagnostics | 12 |
| `sql/10–13_*.sql` | Mart DDL/load | batches | silver/gold | mart | 13–14 |
| `sql/14_validate_mart_facts.sql` | Mart validation | checks | mart | diagnostics | 15 |
| `sql/15_complete_dimdate_calendar.sql` | Full calendar | date generator | — | DimDate dense | 16 |
| Power BI PBIP refresh | Report | Import | mart + GA CSV | dashboard | 17 |

**Do not use as primary orchestrator:** `etl/run_pipeline.py` (broken/incomplete; see Chapter 11).

## 2.4 How a new student should navigate

1. Read root `README.md` for intent, then **this report** for accurate run order.  
2. Inspect `data/` to see real vs synthetic.  
3. Follow `sql/01`→`15` naming — ignore outdated TASKS filenames.  
4. Treat `ml/run_gold.py` as the Gold brain.  
5. Open only `powerbi/PredMaint_Fixed_Project_New` for the dashboard.  
6. Use `reports/project_documentation/` for viva prep.

---

# Chapter 3: Data Sources and Staging Layer

## 3.1 NASA C-MAPSS FD001

**Purpose:** public turbofan degradation benchmark.  
**Original source:** NASA PCoE Prognostics Data Repository (noted in README).  
**Files:** `train_FD001.txt`, `test_FD001.txt`, `RUL_FD001.txt`, `readme.txt`.  
**Format:** whitespace-separated, no header (sensors); one RUL integer per line.

**Record counts verified in repo:** train 20,631; test 13,096; RUL 100.

### Important columns

| Column | Meaning |
|---|---|
| engine_id | Engine identity within train or test split |
| cycle | Operating cycle index starting at 1 |
| setting_1..3 | Operating condition settings |
| sensor_1..21 | Sensor channels (temperature/pressure/speed-like NASA signals) |

**Operating cycle:** one recorded usage step for that engine.  
**RUL:** cycles remaining until end of useful life / failure horizon.

Example first train row begins: `1 1 -0.0007 -0.0004 100.0 518.67 641.82 ...`

## 3.2 Synthetic datasets

Generated by `etl/generate_synthetic.py` (seed 42).

| Dataset | Purpose | Rows | Key columns |
|---|---|---|---|
| plants.csv | 5 Pakistan plants | 5 | plant_id, name, geo |
| technicians.csv | Workforce | 20 | skill, rate, max hours, plant |
| engine_master.csv | Map NASA engines to plants | 200 | engine_uid, split, plant_id, commission_date |
| maintenance_log.csv | Work-order history (intentionally dirty) | 838 data rows | work_order_id, type, duration, cost |

Example plant: Karachi Hub (24.8607, 67.0011).

**Data quality problems intentionally present in maintenance:** null durations, duplicate work_order rows, string-typed dates/costs — cleaned in Silver.

## 3.3 Staging schema

Tables: `stg.sensors`, `stg.rul_truth`, `stg.plants`, `stg.technicians`, `stg.engine_master`, `stg.maintenance`.

**Loader:** `etl/load_staging.py`  
- Builds SQLAlchemy engine with ODBC 18/17  
- Hardcoded server `.\SQLEXPRESS`, database `PredMaintDW`  
- Validates columns, optional dry-run, `--apply` inserts  
- Refuses load if staging already has data  

Sensors enter SQL as 33,727 rows (`split` + 26 NASA fields).

---

# Chapter 4: Bronze, Silver, and Gold Layers

## 4.0 Medallion idea (beginner)

Think of three quality floors:
- **Bronze:** keep raw ingredients with labels of where they came from.
- **Silver:** wash, chop, and standardize ingredients.
- **Gold:** cook finished dishes the business can eat (scores, alerts, schedules).

Staging is the delivery dock **before** Bronze.

## 4.1 Staging vs Bronze

| | Staging | Bronze |
|---|---|---|
| Lifetime | Reloadable landing | Append-only history |
| Lineage cols | No | `batch_id`, `load_ts`, `source_file` |
| Role | Easy file ingest | Auditable raw warehouse |

## 4.2 Bronze

**DDL:** `sql/02_create_bronze.sql`  
**Load:** `bronze.usp_load_bronze` in `sql/03_load_bronze.sql`  
**Audit:** `sql/04_bronze_audit_constraints.sql`

Process:
1. Require `@SourceVersion` and non-empty staging.
2. Create `ops.bronze_batch` row.
3. Insert into all six bronze tables with lineage.
4. Log to `ops.etl_log`; fail if rows_in ≠ rows_out.
5. Preserve raw values; do not clean business fields here.

`batch_id` = which load; `load_ts` = when; `source_file` = provenance (`train_FD001.txt`, etc.).

## 4.3 Silver

**Proc:** `silver.usp_load_silver` (`sql/06_load_silver.sql`) — deletes and rebuilds silver snapshot for one bronze batch.

| Problem | Technique | Result | Why it matters |
|---|---|---|---|
| Dirty strings | LTRIM/RTRIM, UPPER | Clean plants/skills | Consistent dimensions |
| Text dates/costs | TRY_CONVERT | Typed columns | Safe analytics |
| Duplicate WOs | ROW_NUMBER partition | One row per WO | Correct cost totals |
| Missing duration | PERCENTILE_CONT median by type | Imputed hours + `is_imputed` | Keep usable records |
| Constant sensors | Drop 1,5,6,10,16,18,19 | 14 sensors | Reduce noise/leakage of constants |
| Duplicate cycles | ROW_NUMBER | Unique (engine_uid, cycle) | Valid PK |
| Need dates | DATEADD from commission_date | cycle_date | Time intelligence |
| RUL labels | max-cycle formulas | rul | Supervised learning target |
| Large early RUL | Cap at 125 | rul_capped | Stable regression |
| Sensor noise | 5-cycle window AVG | *_sm | Better features |

Window functions and `PERCENTILE_CONT` are central Silver techniques.

## 4.4 Gold

**DDL/seeds:** `sql/08_create_gold.sql`  
**Population:** `ml/run_gold.py` (not a SQL health procedure)

Gold tables: `run_control`, `engine_health`, `ml_predictions`, `model_metrics`, `risk_thresholds`, `rule_catalog`, `alerts`, `work_order_schedule`.

Risk thresholds seeded: Critical RUL 30 / prob 0.70; Warning RUL 60 / prob 0.40.

Gold differs from Silver: Silver is cleaned history/features; Gold is decision outputs for one analytical run.

## 4.5 Actual pipeline order

```
Source files
 → stg (Python)
 → bronze (usp_load_bronze)
 → silver (usp_load_silver)
 → gold (Python ML + rules + scheduling)
 → mart dims/facts (SQL 10–15)
 → Power BI Import
```

Artifacts also written to `docs/gold_results/`.

---

# Chapter 5: Predictive Maintenance Machine Learning

**Code:** `ml/models.py`, orchestrated by `ml/run_gold.py`

## 5.1 What is predicted

| Task | Type | Output |
|---|---|---|
| RUL | Regression | `predicted_rul` |
| Failure within 30 cycles | Classification | `failure_prob_30` |
| Health | Unsupervised | `health_index` |
| Degradation stage | Clustering | Critical/Degrading/Healthy |

## 5.2 Algorithms present

- Linear Regression (+ StandardScaler pipeline)
- XGBoost Regressor
- Logistic Regression (balanced)
- XGBoost Classifier (`scale_pos_weight`)

## 5.3 Features and labels

**FEATURES (18):**  
`s2_sm … s21_sm` (14) + `setting_1, setting_2, setting_3, cycle`

**Targets:** `rul_capped` (fit), `(rul <= 30)` (classification).  
Test metrics use uncapped `rul` for RMSE/NASA.

## 5.4 Validation design

- Official NASA train/test split
- GroupKFold(5) on train engines
- Test predictions on each test engine’s **last cycle only**
- No engine in both CV folds
- Test truth not used as a model input feature

## 5.5 Metrics

| Metric | Meaning | Better | Script |
|---|---|---|---|
| RMSE | sqrt mean squared RUL error | lower | `models.py` |
| NASA Score | asymmetric sum of exp penalties | lower | `nasa_score()` |
| Precision | TP/(TP+FP) for fail class | higher | sklearn |
| Recall | TP/(TP+FN) | higher | sklearn |
| F1 | harmonic mean | higher | sklearn |
| Confusion | tn,fp,fn,tp | context | sklearn |

## 5.6 Recorded results (`docs/gold_results/model_metrics.csv`)

**CV (train GroupKFold means)**

| Model label | cv_rmse_capped | cv_recall* | cv_f1* |
|---|---:|---:|---:|
| LinearRegression | 19.861 | 0.945 | 0.830 |
| XGBoost | 16.570 | 0.910 | 0.836 |

\*Recall/F1 under these names come from the paired classifiers.

**Held-out test**

| Model | RMSE | NASA | Precision | Recall | F1 | TN/FP/FN/TP |
|---|---:|---:|---:|---:|---:|---|
| LinearRegression | 22.671 | 1328.47 | 0.84 | 0.84 | 0.84 | 71/4/4/21 |
| XGBoost | 19.463 | 729.11 | 0.769 | 0.80 | 0.784 | 69/6/5/20 |

Do not confuse CV metrics with test metrics. Do not treat GA/GREEDY rows in the same CSV as ML models.

---

# Chapter 6: Smart Maintenance Scheduling

**Code:** `ml/scheduler.py`

After Critical/Warning engines are identified, up to **30** jobs are scheduled over 14 days × 3 slots/day (4-hour inspections).

## 6.1 Greedy

For each task, choose earliest feasible (tech, slot) respecting weekly max hours; break ties by distance then technician index.

## 6.2 Genetic Algorithm

- Population 100; generations 200
- Chromosome: list of (tech_index, slot_index)
- Fitness: lower better (`score`)
- Selection: tournament of 3
- Elitism: keep best 2
- Crossover: two-point
- Mutation: p=0.05 then repair
- Multi-seed runs; best retained

Fitness:

`total = 10*risk + 0.08*travel + labor + 10000*overlap + 1000*overload`

## 6.3 Recorded comparison

| Method | Fitness | risk_penalty | travel_km | labor_cost | overlaps |
|---|---:|---:|---:|---:|---:|
| GREEDY | 3829.78 | 3.50 | 3801.82 | 3490.64 | 0 |
| GA | 2877.23 | 23.09 | 3637.41 | 2355.36 | 0 |

Convergence: generation 1 ≈ 3829.78 → generation 200 ≈ 2877.23.

Results flow: `gold.work_order_schedule` + metrics → mart FactSchedule/FactModelMetric → Power BI. Convergence chart uses `GA_Convergence` CSV table.

**Misleading names:** `risk_penalty` in CSV is unweighted; GA/GREEDY stored as `model_name`; “conflicts” are `overlaps`/`overload_hours`.

---

# Chapter 7: Data Marts and Dimensional Modeling

Mart scripts: `sql/10`–`15`.

## 7.1 Why separate marts?

Power BI should not query heavy Silver cycle grain (33k+ rows) for executive cards. Marts provide concise facts and friendly dimensions.

## 7.2 Dimensions and facts

Dimensions: DimDate, DimEngine, DimPlant, DimTechnician, DimModel, DimMethod, DimRun.  
Facts: FactEngineHealth, FactRULPrediction, FactAlert, FactMaintenance, FactSchedule, FactModelMetric.

See `PROJECT_ARCHITECTURE.md` for ERD/star diagram and grains.

**Surrogate keys:** identity `*_key` columns.  
**Natural keys:** e.g. `engine_uid`, `plant_id`.  
**Measures vs attributes:** numeric facts aggregated by DAX; descriptive fields on dimensions/facts used for legends/slicers.  
**Filter direction:** single-direction many→one in saved TMDL; two plant relationships inactive.

Approximate counts: see live comparison (100 health facts, 200 RUL facts, 43 alerts, 835 maintenance, 60 schedule, 38 metrics).

---

# Chapter 8: Power BI Project Architecture

See also `POWER_BI_DASHBOARD_GUIDE.md`.

Active PBIP: `powerbi/PredMaint_Fixed_Project_New/Usyad Power Bi report.pbip`.

| Artifact | Role |
|---|---|
| `.pbip` | Project entry |
| `.Report/` | Pages/visuals |
| `.SemanticModel/` | TMDL model |
| `Datasets/` | Shareable CSV copies |
| Wireframes PDF | Design reference (may differ from final) |

PBIP is useful for Git/Cursor because measures and relationships are text (TMDL). Many visuals are auto-authored by Desktop; measures were bulk-created with Tabular Editor scripts under `reports/powerbi_dax/`.

**Named measures in saved model: 52.**  
Full formula listing: `_Measures.tmdl` and the dashboard guide.

---

# Chapter 9: Power BI Dashboard — Page-by-Page Explanation

Detailed visual tables, slicers, viva scripts, and interpretation are in:

**`POWER_BI_DASHBOARD_GUIDE.md`**

Summary:

1. **Executive Summary** — fleet KPIs, risk donut, alerts, top-5 RUL  
2. **Fleet Health & Risk** — health, cycles, map, bins, scatter  
3. **Engine Watchlist** — low RUL / high prob / expected failures  
4. **Alerts & Expert Rules** — severities and R1–R6 hits  
5. **Maintenance & Cost** — synthetic WO cost/hours  
6. **Smart Scheduling** — GA vs Greedy savings + convergence  
7. **Model Performance** — RMSE, NASA, precision/recall/F1  

Known finished-report gaps vs wireframe/docs: blank cost avoided; duplicate Expected Failures card; no confusion-matrix visual; no tech×date matrix; GA/GREEDY naming caveats.

---

# Chapter 10: Data Dictionary

Full column-level dictionary: **`DATA_DICTIONARY.md`**.

Physical SQL columns ≠ Power BI calculated columns ≠ DAX measures. Example: `health_index` is a Gold/Mart column; `Avg Health Index` is a DAX measure; `Health Index Bin` is a Power BI calculated column.

---

# Chapter 11: How to Run the Entire Project

Step-by-step commands, prerequisites, verification, and common errors: **`PROJECT_EXECUTION_GUIDE.md`**.

Practical order: generate synthetic → SQL 01 → load staging → SQL 02–08 → `ml/run_gold.py --apply` → SQL 09–15 → open New PBIP → refresh.

**Uncertainty:** root README and TASKS.md are partially outdated; prefer numbered SQL + this guide.

---

# Chapter 12: Testing and Quality Assurance

| Test | Purpose | Source File | Expected Result | Recorded Result | Status |
|---|---|---|---|---|---|
| Synthetic schema/domain checks | Validate generated CSVs | `tests/verify_synthetic.py` | PASS prints | No committed log | Exists; run result not verified here |
| Bronze audits | Counts/lineage | `sql/04_bronze_audit_constraints.sql` | stg≈bronze; no null audits | No saved SSMS output | Script exists |
| Silver verification | Impute/uniqueness samples | `sql/07_verification_silver.sql` | diagnostic SELECTs | Incomplete LastCycles fragment | Partial |
| Gold verification | Gold contents | `sql/09_verify_gold.sql` | populated gold | No saved output | Script exists |
| Mart validation | Fact parity/FKs | `sql/14_validate_mart_facts.sql` | checks pass | No saved output | Script exists |
| SQL data quality queries | Dup/RUL/rules checks | `tests/test_data_quality.sql` | zero bad rows | No saved output | Script exists |
| Model/GA artifacts | Persist metrics | `docs/gold_results/*.csv` | metrics written | Present with values | **Recorded** |
| Power BI schema vs DDL | Column compatibility | `reports/powerbi_schema_comparison.md` | match | 11 MATCH, 2 COMPATIBLE | **Recorded** |
| Power BI CSV vs live SQL | Value reconciliation | `reports/powerbi_live_data_comparison.md` | equal values | 9 PASS, 4 FAIL | **Recorded mixed** |
| DAX validation checklist | Card baselines | `reports/powerbi_dax/validation_checklist.md` | e.g. 100 engines, 20 critical | Checklist expected values documented; pass boxes unchecked in file | Guidance only |

Do not claim ETL SQL tests passed without saved logs.

---

# Chapter 13: Results and Discussion

## 13.1 Findings from recorded artifacts / audits

- XGBoost outperforms Linear Regression on test RMSE and NASA Score.
- Classification performance is solid (F1 ≈ 0.78–0.84 on test).
- About 20 critical engines and 43 alerts in validation notes.
- GA improves fitness, labor, and travel versus Greedy on the demo instance.
- Mart row counts support a coherent dashboard grain (100 health engines, 60 schedule rows).

## 13.2 Limitations

- NASA FD001 is a simulation benchmark, not a live plant historian.
- Plants/technicians/maintenance/costs are synthetic.
- Fitness weights are demo constants.
- Financial “savings” are illustrative.
- `run_pipeline.py` incomplete.
- DimModel includes scheduler names.
- Some Power BI measures blank/unused; audits show CSV/SQL value mismatches on 4 tables.
- Docs/README/TASKS partially stale.

## 13.3 Recommendations (not existing features)

- Repair orchestration and unify connection strings.
- Separate scheduler metrics from DimModel.
- Add confusion-matrix and SHAP visuals if required by wireframe.
- Replace blank cost-avoided with a documented model or remove the card.
- Re-run full warehouse + refresh PBIP before final submission and save verification outputs.

---

# Chapter 14: Viva Questions and Answers

Forty-plus Q&A items are in **`VIVA_PREPARATION.md`**.

---

## Appendix A — Counts snapshot used in this report

| Item | Count / value | Evidence |
|---|---|---|
| SQL numbered scripts | 15 (+ SQLQuery13) | `sql/` |
| Staging/bronze business tables | 6 each | SQL DDL |
| Silver tables | 6 | SQL DDL |
| Gold tables | 8 | `sql/08` |
| Mart dims + facts | 7 + 6 | SQL 10/12 |
| ML supervised models | 4 | `models.py` |
| Expert rules | 6 | rule_catalog |
| Power BI pages | 7 | pages.json |
| DAX measures | 52 | `_Measures.tmdl` |
| Relationships | 22 | relationships.tmdl |

## Appendix B — Code references worth opening before viva

- `sql/06_load_silver.sql` — transformations  
- `ml/models.py` — features/metrics  
- `ml/scheduler.py` — fitness  
- `ml/run_gold.py` — alerts + gold write  
- `sql/08_create_gold.sql` — thresholds/rules  
- `_Measures.tmdl` — dashboard math  
