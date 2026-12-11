# Project Execution Guide

Documentation only. This guide describes how to run PredMaintDW based on repository scripts. It does **not** execute the pipeline.

If README and TASKS disagree with numbered SQL files, prefer the numbered scripts under `sql/` and the Python entry points below.

---

## 1. Required software and dependencies

| Software | Purpose |
|---|---|
| SQL Server Express or Developer | Host database `PredMaintDW` |
| SSMS | Run T-SQL scripts |
| ODBC Driver 17 or 18 for SQL Server | Python connectivity |
| Python 3.x (project venv uses 3.12) | ETL, ML, scheduling |
| Power BI Desktop | Open PBIP report |
| Tabular Editor 2 (optional) | Bulk DAX from `.csx` scripts |

### Python packages (`requirements.txt`)

```
pandas
numpy
sqlalchemy
pyodbc
scikit-learn
xgboost
shap
matplotlib
seaborn
jupyter
python-dotenv
```

### Environment setup

```powershell
cd <repo-root>
python -m venv .venv
.\.venv\Scripts\activate
pip install -r requirements.txt
copy .env.example .env
```

Edit `.env`:

```
DB_SERVER=localhost
DB_NAME=PredMaintDW
DB_DRIVER=ODBC Driver 18 for SQL Server
```

**Connection inconsistency warning:**  
`etl/load_staging.py` hardcodes `SERVER = .\SQLEXPRESS`.  
`ml/config.py` uses `localhost\SQLEXPRESS` (verify in that file before running).  
Power BI Import source in the saved model uses `USAYD-PC\SQLEXPRESS`.  
Align these to your machine before a full refresh.

---

## 2. Source data prerequisites

### NASA C-MAPSS FD001 (`data/raw/`)

| File | Expected |
|---|---|
| `train_FD001.txt` | 20,631 rows (verified in repo) |
| `test_FD001.txt` | 13,096 rows |
| `RUL_FD001.txt` | 100 rows |
| `readme.txt` | NASA scenario notes |

### Synthetic data

```powershell
python etl/generate_synthetic.py
```

Writes (seed 42):

| File | Rows (approx.) |
|---|---:|
| `data/synthetic/plants.csv` | 5 |
| `data/synthetic/technicians.csv` | 20 |
| `data/synthetic/engine_master.csv` | 200 |
| `data/synthetic/maintenance_log.csv` | 838 data rows (+ header) |

---

## 3. Recommended execution sequence

### Step 1 — Create database and staging

**Script:** `sql/01_create_database_and_staging.sql`  
**Action:** Run in SSMS against your SQL Server instance.  
**Creates:** database `PredMaintDW`; schemas `stg`, `bronze`, `silver`, `gold`, `mart`, `ops`; staging tables; `ops.etl_log`; `ops.bronze_batch`.  
**Verify:**

```sql
SELECT name FROM sys.databases WHERE name = 'PredMaintDW';
SELECT TABLE_SCHEMA, TABLE_NAME
FROM PredMaintDW.INFORMATION_SCHEMA.TABLES
ORDER BY 1, 2;
```

**Common errors:** insufficient permissions; wrong instance name.

---

### Step 2 — Generate synthetic CSVs (if missing)

**Command:** `python etl/generate_synthetic.py`  
**Prerequisite:** empty or overwriteable `data/synthetic/`.  
**Expected:** four CSV files with seed 42.  
**Verify:** `python tests/verify_synthetic.py` (prints PASS/FAIL; no committed log in repo).

---

### Step 3 — Load staging

**Command (dry run first):**

```powershell
python etl/load_staging.py
python etl/load_staging.py --apply
```

**Prerequisite:** Step 1 complete; source files present; staging tables empty (loader refuses non-empty staging).  
**Expected:** `stg.sensors` ≈ 33,727 rows; `stg.rul_truth` 100; plants 5; technicians 20; engine_master 200; maintenance ≈ 838.  
**Verify:** row counts and `split` values `train`/`test` in `stg.sensors`.  
**Common errors:** ODBC driver missing; staging already populated; wrong `.\SQLEXPRESS` instance.

---

### Step 4 — Bronze DDL

**Script:** `sql/02_create_bronze.sql`  
**Expected:** bronze tables cloned from staging shape plus later audit columns.  
**Verify:** `SELECT TOP 0 * FROM bronze.sensors;`

---

### Step 5 — Load Bronze

**Script:** `sql/03_load_bronze.sql`  
**Creates/runs:** `bronze.usp_load_bronze @SourceVersion`.  
**Typical call:** `@SourceVersion = 'FD001_Synthetic_V1'`  
**Expected:** one `ops.bronze_batch` row; bronze tables filled with `batch_id`, `load_ts`, `source_file`.  
**Verify:**

```sql
SELECT * FROM ops.bronze_batch;
SELECT source_file, COUNT(*) FROM bronze.sensors GROUP BY source_file;
```

**Common errors:**  
- Re-running the same `@SourceVersion` fails (unique source version).  
- File `03` historically EXEC’s the same version twice at the bottom; the second EXEC should fail.  
- Empty staging tables cause the proc to throw.

---

### Step 6 — Bronze audits

**Script:** `sql/04_bronze_audit_constraints.sql`  
**Expected:** count comparisons; then audit columns set NOT NULL.  
**Verify:** no NULL `batch_id`/`load_ts`/`source_file`.

---

### Step 7 — Silver DDL

**Script:** `sql/05_create_silver.sql`  
**Expected:** silver plants, technicians, engine_master, rul_truth, maintenance, engine_cycles.

---

### Step 8 — Load Silver

**Script:** `sql/06_load_silver.sql`  
**Creates/runs:** `silver.usp_load_silver @BatchId`.  
**Prerequisite:** valid bronze `batch_id` from Step 5.  
**Expected:** cleaned snapshot; 33,727 cycle rows; RUL and `*_sm` columns populated.  
**Verify:** `sql/07_verification_silver.sql`  
**Note:** `07` contains an incomplete test-engine fragment (`LastCycles` CTE without a following SELECT). Treat that fragment as unfinished.

**Common errors:** orphan plant/engine/technician references (proc throws custom errors 50012–50019); wrong batch id.

---

### Step 9 — Gold DDL

**Script:** `sql/08_create_gold.sql`  
**Expected:** gold tables + seeded `risk_thresholds` and `rule_catalog` R1–R6.  
**Verify:**

```sql
SELECT * FROM gold.rule_catalog;
SELECT * FROM gold.risk_thresholds;
```

---

### Step 10 — Run Gold ML + scheduling

**Command:**

```powershell
python ml/run_gold.py
python ml/run_gold.py --apply
```

**Prerequisite:** Silver loaded; Gold empty for this run path (loader refuses overwrite if already populated).  
**Expected:**  
- `gold.engine_health`, `ml_predictions`, `model_metrics`, `alerts`, `work_order_schedule`, `run_control`  
- CSVs under `docs/gold_results/`  
**Verify:** `sql/09_verify_gold.sql` and inspect `docs/gold_results/model_metrics.csv`.  
**Common errors:** row-count guards fail (expects 200 engines / 33727 cycles); Gold already has data; SQL connection mismatch.

Optional SHAP:

```powershell
python ml/shap_analysis.py
```

May write `docs/gold_results/shap_summary.png` (a PNG currently exists in the repo).

---

### Step 11 — Mart dimensions

**Scripts:**  
1. `sql/10_create_mart_dimensions.sql`  
2. `sql/11_load_mart_dimensions.sql`  

**Expected:** DimDate, DimEngine, DimPlant, DimTechnician, DimModel, DimMethod, DimRun populated from silver/gold.

---

### Step 12 — Mart facts

**Scripts:**  
1. `sql/12_create_mart_facts.sql`  
2. `sql/13_load_mart_facts.sql`  
3. `sql/14_validate_mart_facts.sql`  

**Expected:** six fact tables with FK integrity and count parity checks.  
**Note:** error text in script `13` may say “rerun 08_load_mart_dimensions”; the correct dimension load file is `11_load_mart_dimensions.sql`.

---

### Step 13 — Complete DimDate calendar (optional but used by dashboard)

**Script:** `sql/15_complete_dimdate_calendar.sql`  
**Expected:** dense calendar 2023-01-01 … 2026-12-31 (1461 days after load, matching live audit).  
**Caution:** `@CommitChanges` is currently set to `1` in the script (commits). Header comments mentioning dry-run default `0` are outdated.

---

### Step 14 — Power BI

1. Open `powerbi/PredMaint_Fixed_Project_New/Usyad Power Bi report.pbip`.
2. Home → Refresh.
3. Confirm SQL instance in Power Query matches your machine.
4. Confirm `GA_Convergence` CSV path is reachable (saved M query may point to `D:\PredMainBackup\...`). If refresh fails, retarget to `powerbi/PredMaint_Fixed_Project_New/Datasets/GA_Convergence.csv`.

**Do not open** `PredMaint_Fixed_Project_old` for the final demo unless comparing history. The old project has empty `_Measures` and CSV sources.

Optional DAX tooling:

- Instructions: `reports/powerbi_dax/tabular_editor_instructions.md`
- Create-only measures: `create_missing_measures.csx`
- Optional corrections: `proposed_measure_corrections.csx` (not all applied in saved TMDL)

---

## 4. What not to rely on

| Item | Issue |
|---|---|
| `python etl/run_pipeline.py` | Incomplete: wrong procedure name (`bronze.usp_load_all`), missing `load_staging.run`, TODOs for silver/gold/mart |
| Root `README.md` step “run sql/01..06 then 09 then run_pipeline” | Outdated vs scripts 01–15 and `ml/run_gold.py` |
| `docs/TASKS.md` | Older filenames (`features.py`, `ga_scheduler.py`, `usp_build_engine_health`) do not match the consolidated implementation |

---

## 5. Quick verification checklist after a full run

| Check | Expected evidence |
|---|---|
| Staging sensors | 33,727 |
| Silver cycles | 33,727 |
| Gold health | 100 test engines |
| Gold predictions | 200 rows (100 engines × 2 ML models) |
| Alerts | 43 in recorded validation notes |
| FactSchedule | 60 (30 GA + 30 GREEDY) |
| Model metrics CSV | XGB test RMSE ≈ 19.46; GA fitness ≈ 2877 |
| Power BI pages | 7 pages open without missing measure errors |

---

## 6. Uncertainty notes

- Live SQL Server contents on *this* machine were not re-queried during documentation generation. Row counts cited from committed audits/CSVs.
- Exact `ml/config.py` server string should be re-opened before running if connection fails.
- Unsaved Power BI Desktop edits are not visible in TMDL until saved.
