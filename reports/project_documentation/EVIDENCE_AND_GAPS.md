# Evidence and Gaps

This file records what was inspected for the documentation pack, what is verified, what is uncertain, and what should be fixed before final submission.

Documentation generation date context: November 2026. Analysis was **read-only** (no ETL/ML/Power BI execution).

---

## 1. Files and areas inspected

### Repository roots
- `README.md`, `requirements.txt`, `.env.example`, `.gitignore`
- `docs/TASKS.md`, `docs/gold_results/*`, `docs/screenshots/`
- `data/raw/*`, `data/synthetic/*`
- `etl/*`, `ml/*`, `sql/*`, `tests/*`, `notebooks/README.md`
- `reports/powerbi_dax/*`, `reports/powerbi_*.md/.csv`
- `powerbi/PredMaint_Fixed_Project_New/*` (active)
- `powerbi/PredMaint_Fixed_Project_old/*` (historical comparison)

### Especially important evidence sources
| Path | Used for |
|---|---|
| `sql/01`–`15`, `SQLQuery13.sql` | Schemas, procs, marts |
| `etl/load_staging.py`, `generate_synthetic.py`, `run_pipeline.py`, `config.py` | Staging and orchestration |
| `ml/models.py`, `scheduler.py`, `run_gold.py`, `shap_analysis.py`, `config.py` | ML + scheduling |
| `docs/gold_results/model_metrics.csv` | Recorded CV/test/GA metrics |
| `docs/gold_results/ga_vs_greedy.csv` | Schedule comparison |
| `docs/gold_results/ga_convergence.csv` | Fitness curve |
| `...SemanticModel/definition/tables/_Measures.tmdl` | 52 measures |
| `...definition/relationships.tmdl` | 22 relationships |
| `...Report/definition/pages/**/visual.json` | Page visuals |
| `reports/powerbi_live_data_comparison.md` | Live SQL vs CSV row/value audit |
| `reports/powerbi_dax/validation_checklist.md` | Expected dashboard baselines |

---

## 2. Confirmed facts (high confidence)

1. Active Power BI project is `powerbi/PredMaint_Fixed_Project_New/Usyad Power Bi report.pbip`.
2. Saved semantic model contains **52** named DAX measures.
3. Report has **seven** pages with the names listed in `pages.json`.
4. Medallion schemas exist in SQL scripts: `stg`, `bronze`, `silver`, `gold`, `mart`, `ops`.
5. Only two stored procedures are defined in SQL: `bronze.usp_load_bronze`, `silver.usp_load_silver`.
6. Gold population is Python-driven (`ml/run_gold.py`), not a SQL health proc.
7. Four supervised ML algorithms are implemented (2 regressors + 2 classifiers), plus IsolationForest and KMeans.
8. Recorded test metrics: XGB RMSE ≈ 19.46 / NASA ≈ 729; LR RMSE ≈ 22.67 / NASA ≈ 1328.
9. Recorded schedule fitness: GREEDY ≈ 3829.78; GA ≈ 2877.23.
10. NASA raw row counts in repo: train 20,631; test 13,096; RUL 100.
11. Synthetic plants = 5 Pakistani sites; technicians = 20; engines = 200.
12. Expert rules R1–R6 are seeded in `sql/08_create_gold.sql` and applied in `ml/run_gold.py`.

---

## 3. Unverified assumptions

| Item | Status |
|---|---|
| Current live SQL Server still matches the November 2026 audit exactly | Not re-queried during this documentation pass |
| Card values currently displayed in an open unsaved Power BI Desktop session | Not verified; TMDL/report JSON are the saved sources of truth |
| Exact pixel layout vs wireframe PDF | PDF not fully text-parsed; differences inferred from visuals + DAX docs |
| Whether `tests/verify_synthetic.py` currently exits 0 on this checkout | Script exists; no committed pass log |
| Whether `sql/04/07/09/14` were last run successfully on this machine | Scripts exist; no saved SSMS result sets in repo |
| Production meaning of synthetic currency figures | Demo only |

---

## 4. Missing or unavailable evidence

| Expected item | Reality |
|---|---|
| Separate `ml/features.py`, `train_rul.py`, `expert_system.py`, `ga_scheduler.py` | Consolidated into `models.py` / `run_gold.py` / `scheduler.py` |
| Notebooks `eda.ipynb`, `shap.ipynb` | Only `notebooks/README.md` present |
| `gold.usp_build_engine_health` | Not present |
| `bronze.usp_load_all` | Not present (but referenced by broken orchestrator) |
| `synthetic_data_readme.md` | Generator can write it; file not present now |
| Confusion-matrix visual on Model Performance page | TP/FP/FN/TN measures exist; chart not found in report visuals |
| Avg Predicted RUL card on Watchlist | Measure exists; page shows duplicate Expected Failures card instead |
| Tech × date schedule matrix | Mentioned in DAX docs; not found on Smart Scheduling page |
| Committed ETL pass/fail logs | Not present beyond gold_results CSVs and Power BI audits |

---

## 5. Discrepancies between SQL, Power BI, and docs

| Topic | Discrepancy |
|---|---|
| README vs scripts | README says run `01..06` then `09` then `run_pipeline.py`; actual path needs `07–15` and `ml/run_gold.py` |
| TASKS.md vs code | Old filenames and unchecked boxes; implementation has moved on |
| Power BI README | Still says add DAX into empty `_Measures`; New model already has 52 measures |
| `existing_measures_audit.md` | Dated snapshot of 17 measures; superseded by current TMDL |
| `blocked_measures.md` Health bins | Says columns absent; New TMDL has Health Index Bin columns |
| Live CSV vs SQL | `reports/powerbi_live_data_comparison.md`: 9 PASS, 4 FAIL (DimRun timestamp truncation; FactRULPrediction/FactAlert/FactSchedule value diffs) |
| Schema audit path naming | Audits refer to `PredMaint_Fixed_Project` without `_New` |
| DimModel pollution | GA and GREEDY stored as `model_name` in metrics → appear beside XGBoost/LinearRegression |
| Labor Cost Saving % format | Percentage logic with formatString `0` |
| Estimated Cost Avoided | Intentionally blank |
| GA_Convergence source | M query absolute backup path vs local `Datasets/GA_Convergence.csv` |
| `sql/03` double EXEC | Same source version executed twice at script end |
| `sql/07` incomplete query | `LastCycles` CTE unfinished |
| `sql/13` error text | Points to wrong script number for dimension reload |
| `sql/15` commit flag | `@CommitChanges = 1` while header mentions dry-run default 0 |
| Connection strings | `.env` / `etl.config` / `load_staging` / `ml.config` / Power BI host names differ |
| CV metric naming | `cv_recall` / `cv_f1` stored under regressor model names but come from classifiers |
| Old PBIP `(1)` file | Duplicate of old project entry; not newer than New project |

---

## 6. Issues that should be fixed before final submission

### High priority (demo / viva risk)
1. Refresh Power BI against the correct SQL instance and fix `GA_Convergence` path if refresh fails.
2. Explain or hide **Estimated Cost Avoided** blank card so examiners are not surprised.
3. Be ready to explain DimModel containing GA/GREEDY and why some scheduling measures use DimModel.
4. Fix or verbally clarify **Labor Cost Saving %** format (shows as number vs percent).
5. Update root README execution steps to match scripts 01–15 + `ml/run_gold.py`.

### Medium priority
6. Apply or discard `proposed_measure_corrections.csx` deliberately (currently not reflected for labor measures).
7. Remove duplicate Expected Failures card; add Avg Predicted RUL if wireframe requires it.
8. Add confusion-matrix visual or remove unused TP/FP/FN/TN measures from the “required” story.
9. Repair `etl/run_pipeline.py` or mark it obsolete in README.
10. Re-export Datasets CSVs after any Gold re-run so offline copies match SQL.

### Lower priority / documentation hygiene
11. Refresh `docs/TASKS.md` to match actual file names.
12. Finish or remove the incomplete fragment in `sql/07_verification_silver.sql`.
13. Remove double EXEC from `sql/03` or document that the second call is expected to fail.
14. Align connection configuration to one canonical server name.
15. Add notebooks or remove notebook claims from docs.

---

## 7. What this documentation pack does *not* claim

- It does not claim every visual currently displays perfect live numbers on every machine.
- It does not claim `run_pipeline.py` can rebuild the warehouse end-to-end.
- It does not claim synthetic costs/travel savings are real operational ROI.
- It does not invent missing evaluation metrics beyond `docs/gold_results/` and cited audits.
