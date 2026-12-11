# PredMaintDW — Project Architecture

This document describes the architecture of the PredMaintDW project based on the actual repository files. Paths are relative to the repository root unless noted.

---

## 1. Overall system architecture

```mermaid
flowchart TB
    subgraph Sources
        NASA["NASA C-MAPSS FD001<br/>train/test/RUL txt"]
        SYN["Synthetic CSVs<br/>plants, techs, engines, maintenance"]
    end

    subgraph SQLServer["SQL Server PredMaintDW"]
        STG["stg schema"]
        BR["bronze schema"]
        SI["silver schema"]
        GO["gold schema"]
        MA["mart schema"]
        OPS["ops schema<br/>etl_log, bronze_batch"]
    end

    subgraph Python
        LS["etl/load_staging.py"]
        GS["etl/generate_synthetic.py"]
        ML["ml/run_gold.py<br/>models.py + scheduler.py"]
    end

    subgraph BI
        PBI["Power BI PBIP<br/>PredMaint_Fixed_Project_New"]
    end

    GS --> SYN
    NASA --> LS
    SYN --> LS
    LS --> STG
    STG --> BR
    BR --> SI
    SI --> ML
    ML --> GO
    GO --> MA
    SI --> MA
    MA --> PBI
    BR --> OPS
    SI --> OPS
    ML --> OPS
```

### Component roles

| Layer / Component | Role | Primary files |
|---|---|---|
| Source data | NASA sensors + synthetic ops context | `data/raw/`, `data/synthetic/` |
| Staging | Temporary raw load landing zone | `sql/01_*.sql`, `etl/load_staging.py` |
| Bronze | Append-only raw history with lineage | `sql/02–04_*.sql` |
| Silver | Cleaned, typed, feature-enriched snapshot | `sql/05–07_*.sql` |
| Gold | ML, health, alerts, schedules | `sql/08–09_*.sql`, `ml/run_gold.py` |
| Mart | Star schema for reporting | `sql/10–15_*.sql` |
| Ops | ETL logging and bronze batch registry | created in `sql/01_*.sql` |
| Power BI | Seven-page dashboard + semantic model | `powerbi/PredMaint_Fixed_Project_New/` |

---

## 2. Medallion data pipeline

```mermaid
flowchart LR
    A["Files"] --> B["stg.*"]
    B --> C["bronze.usp_load_bronze"]
    C --> D["bronze.* + batch_id/load_ts/source_file"]
    D --> E["silver.usp_load_silver"]
    E --> F["silver.* cleaned + RUL + rolling means"]
    F --> G["ml/run_gold.py"]
    G --> H["gold.* predictions/health/alerts/schedule"]
    H --> I["mart dims + facts"]
```

### Actual order (important)

The illustrative order “ML then Gold” matches this project because **Gold is populated by Python**, not by a SQL health procedure. Silver must exist before `ml/run_gold.py`. Mart loads after Gold.

Staging differs from Bronze:

- **Staging** is a reloadable landing area that can be truncated and refilled.
- **Bronze** keeps historical batches and lineage columns so the warehouse can prove which file and batch produced each raw row.

---

## 3. Machine learning workflow

```mermaid
flowchart TB
    S["silver.engine_cycles<br/>FEATURES = 14 s*_sm + settings + cycle"] --> T["Train engines split=train"]
    S --> X["Test engines last cycle only"]
    T --> CV["GroupKFold n=5 by engine_uid"]
    T --> FIT["Fit regressor + classifier pairs"]
    FIT --> REG["LinearRegression / XGBoost RUL"]
    FIT --> CLS["LogisticRegression / XGBoost failure@30"]
    X --> PRED["predicted_rul + failure_prob_30"]
    PRED --> HEALTH["IsolationForest health_index<br/>KMeans degradation_stage"]
    PRED --> RISK["Risk from gold.risk_thresholds"]
    HEALTH --> ALERT["Expert rules R1-R6"]
    RISK --> ALERT
    PRED --> GOLD["gold.ml_predictions<br/>gold.engine_health<br/>gold.model_metrics<br/>gold.alerts"]
```

### Models implemented in `ml/models.py`

| Task | Algorithms | Target |
|---|---|---|
| RUL regression | LinearRegression, XGBRegressor | `rul_capped` (train); evaluate on uncapped test `rul` |
| Failure classification | LogisticRegression, XGBClassifier | `(rul <= 30)` |
| Health index | IsolationForest | anomaly → scaled 0–100 |
| Degradation stage | KMeans k=3 | Critical / Degrading / Healthy labels |

---

## 4. Scheduling workflow

```mermaid
flowchart TB
    H["gold.engine_health + predictions"] --> SEL["Select Critical/Warning<br/>sort by RUL then failure prob<br/>take top 30"]
    SEL --> G["Greedy scheduler"]
    SEL --> GA["Genetic Algorithm<br/>pop=100, gens=200"]
    G --> SCORE["score(): lower is better"]
    GA --> SCORE
    SCORE --> OUT["gold.work_order_schedule<br/>method GA or GREEDY"]
    SCORE --> MET["gold.model_metrics<br/>fitness components"]
    OUT --> MART["mart.FactSchedule"]
    MET --> MM["mart.FactModelMetric"]
    CONV["docs/gold_results/ga_convergence.csv"] --> PBI["GA_Convergence table in Power BI"]
```

### Fitness formula (`ml/scheduler.py` → `score`)

```
total = 10*risk + 0.08*travel + labor + 10000*overlap + 1000*overload
```

| Term | Meaning | Unit before weight |
|---|---|---|
| risk | Σ failure_prob_30 × slot_index | probability × slot |
| travel | Σ Haversine plant distances | km |
| labor | Σ hourly_rate × 4 hours | currency units |
| overlap | duplicate (technician, slot) count | count |
| overload | hours above weekly max | hours |

Comment in code: these are **explicit demo weights**, not fitted real-world costs.

---

## 5. Data mart star schema

```mermaid
erDiagram
    DimRun ||--o{ FactEngineHealth : run_key
    DimEngine ||--o{ FactEngineHealth : engine_key
    DimPlant ||--o{ FactEngineHealth : plant_key
    DimDate ||--o{ FactEngineHealth : date_key

    DimRun ||--o{ FactRULPrediction : run_key
    DimEngine ||--o{ FactRULPrediction : engine_key
    DimModel ||--o{ FactRULPrediction : model_key
    DimDate ||--o{ FactRULPrediction : date_key

    DimRun ||--o{ FactAlert : run_key
    DimEngine ||--o{ FactAlert : engine_key
    DimDate ||--o{ FactAlert : date_key

    DimEngine ||--o{ FactMaintenance : engine_key
    DimTechnician ||--o{ FactMaintenance : technician_key
    DimDate ||--o{ FactMaintenance : date_key

    DimRun ||--o{ FactSchedule : run_key
    DimEngine ||--o{ FactSchedule : engine_key
    DimTechnician ||--o{ FactSchedule : technician_key
    DimMethod ||--o{ FactSchedule : method_key
    DimDate ||--o{ FactSchedule : date_key

    DimRun ||--o{ FactModelMetric : run_key
    DimModel ||--o{ FactModelMetric : model_key

    DimPlant ||--o{ DimEngine : plant_id
```

### Fact grains (from `sql/12_create_mart_facts.sql` and load scripts)

| Fact | Grain |
|---|---|
| FactEngineHealth | one row per test engine per run |
| FactRULPrediction | one row per engine × ML model × run |
| FactAlert | one alert row per engine that fired rules |
| FactMaintenance | one cleaned work order |
| FactSchedule | one scheduled assignment × method × run |
| FactModelMetric | one metric name × model/method × run |

### Approximate live row counts

From `reports/powerbi_live_data_comparison.md` (SQL Server `PredMaintDW`):

| Table | Rows |
|---|---:|
| DimDate | 1461 |
| DimEngine | 200 |
| DimPlant | 5 |
| DimTechnician | 20 |
| DimModel | 4 |
| DimMethod | 2 |
| DimRun | 1 |
| FactEngineHealth | 100 |
| FactRULPrediction | 200 |
| FactAlert | 43 |
| FactMaintenance | 835 |
| FactSchedule | 60 |
| FactModelMetric | 38 |

---

## 6. Power BI semantic model architecture

```mermaid
flowchart TB
    subgraph Sources
        SQL["Sql.Database<br/>USAYD-PC\\SQLEXPRESS / PredMaintDW / mart.*"]
        CSV["GA_Convergence.csv<br/>(absolute path in M query)"]
        RC["RuleCatalog inline #table"]
        MS["_Measures empty stub table"]
    end

    subgraph Model["Semantic Model TMDL"]
        DIMS["7 Dimensions"]
        FACTS["6 Facts"]
        EXTRA["GA_Convergence + RuleCatalog + _Measures"]
        DAX["52 named DAX measures"]
        REL["22 relationships<br/>20 active / 2 inactive"]
    end

    subgraph Report["Report 7 pages"]
        P1["Executive Summary"]
        P2["Fleet Health & Risk"]
        P3["Engine Watchlist"]
        P4["Alerts & Expert Rules"]
        P5["Maintenance & Cost"]
        P6["Smart Scheduling"]
        P7["Model Performance"]
    end

    SQL --> DIMS
    SQL --> FACTS
    CSV --> EXTRA
    RC --> EXTRA
    MS --> DAX
    DIMS --> REL
    FACTS --> REL
    REL --> Report
    DAX --> Report
    EXTRA --> Report
```

### Active Power BI project

- Path: `powerbi/PredMaint_Fixed_Project_New/`
- Entry: `Usyad Power Bi report.pbip`
- Report folder: `Usyad Power Bi report.Report/`
- Semantic model: `Usyad Power Bi report.SemanticModel/`

`powerbi/PredMaint_Fixed_Project_old/` is a historical CSV-sourced backup. Its `_Measures` table is empty. The duplicate entry `Usyad Power Bi report(1).pbip` under the old folder matches the old `.pbip` and is **not** the active project.

### Relationship notes

- Default filter direction in saved TMDL: many-to-one, single direction.
- Inactive relationships:
  - `DimTechnician.plant_id` → `DimPlant.plant_id`
  - `FactEngineHealth.plant_key` → `DimPlant.plant_key`
- Active plant filtering for engines uses `DimEngine.plant_id` → `DimPlant.plant_id`.
- `RuleCatalog` and `GA_Convergence` are intentionally disconnected tables.

---

## 7. Technology stack

| Area | Technology |
|---|---|
| Database | Microsoft SQL Server (Express/Developer), SSMS |
| ETL language | T-SQL stored procedures + Python |
| Python libs | pandas, numpy, SQLAlchemy, pyodbc, scikit-learn, xgboost, shap, matplotlib, seaborn, python-dotenv |
| BI | Power BI Desktop, PBIP + TMDL, Tabular Editor 2 for bulk DAX |
| Source domain | NASA C-MAPSS FD001 + synthetic Pakistan plant network |

---

## 8. Architecture limitations (verified)

1. `etl/run_pipeline.py` is incomplete and does not correctly orchestrate the full pipeline.
2. Gold loading is effectively one-shot in `ml/run_gold.py` (refuses overwrite if Gold already has a run).
3. Connection strings differ across `etl/config.py`, `etl/load_staging.py`, `ml/config.py`, and the Power BI SQL source.
4. GA/GREEDY metrics are stored under `model_name` in `gold.model_metrics`, which also populates `DimModel`.
5. `GA_Convergence` in Power BI points at an absolute backup CSV path, not necessarily the repo `Datasets/` copy.
