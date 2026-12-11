# Viva Preparation — PredMaintDW

At least 40 project-specific questions with clear answers based on the actual implementation.

---

### 1. What is a data warehouse?
A data warehouse is a central analytical database that integrates data from multiple sources, stores history, and supports reporting. In our project, SQL Server database `PredMaintDW` integrates NASA sensor files and synthetic operational data for BI and ML.

### 2. Why did we use Medallion Architecture?
Medallion Architecture organizes data into progressive quality layers: Bronze (raw), Silver (cleaned), Gold (business/ML outputs). It makes ETL easier to audit and debug. We also have Staging before Bronze and Mart after Gold for reporting.

### 3. Why is staging separate from Bronze?
Staging is a temporary landing zone that can be truncated and reloaded. Bronze is append-only history with lineage columns (`batch_id`, `load_ts`, `source_file`) so we can prove which batch and file produced each raw row.

### 4. What transformations happen in Silver?
In `silver.usp_load_silver` we trim/normalize text, convert types with `TRY_CONVERT`, deduplicate work orders with `ROW_NUMBER`, impute missing durations with `PERCENTILE_CONT` median, drop constant sensors, compute rolling averages, and calculate RUL / `rul_capped`.

### 5. What does Gold contain?
Gold stores analytical outputs: engine health, ML predictions, model metrics, risk thresholds, rule catalog, alerts, work-order schedules, and run control. It is populated mainly by `ml/run_gold.py`.

### 6. What is a star schema?
A star schema has fact tables (measurable events) surrounded by dimension tables (descriptive context). Our mart facts connect to dimensions like Date, Engine, Plant, Technician, Model, Method, and Run.

### 7. Why are fact and dimension tables used?
Facts store numeric/business events at a clear grain. Dimensions store labels and attributes used for slicing. This design makes Power BI relationships and DAX simpler and faster than reporting directly from normalized Silver tables.

### 8. What is the grain of FactEngineHealth?
One row per test engine per Gold run (100 engines in the recorded mart snapshot).

### 9. What is RUL?
Remaining Useful Life — how many operating cycles remain before failure (or before the NASA truth horizon for test engines).

### 10. Why use XGBoost?
XGBoost is a gradient-boosted tree model that captures non-linear sensor relationships better than plain linear regression on this degradation data. Our recorded test RMSE and NASA Score are better for XGBoost than Linear Regression.

### 11. Why compare XGBoost with Linear Regression?
Linear Regression is a strong, interpretable baseline. Comparing both shows whether the extra complexity of XGBoost is justified. In our run, XGBoost wins on RMSE and NASA Score.

### 12. What is GroupKFold?
Cross-validation that keeps all rows of the same engine in one fold. We group by `engine_uid` so no engine leaks into both training and validation folds.

### 13. Why use NASA Score?
NASA Score heavily penalizes late predictions (predicting failure too late). That matches maintenance risk: being late is more dangerous than being a bit early.

### 14. Why is recall important?
For failure classification, recall measures how many true near-failure engines we catch. Missing a failing engine (false negative) is costly, so recall matters for safety-oriented monitoring.

### 15. What does the GA fitness function minimize?
`score()` in `ml/scheduler.py`:  
`10*risk + 0.08*travel + labor + 10000*overlap + 1000*overload`. Lower total is better.

### 16. Why is the GA fitness graph decreasing?
The Genetic Algorithm keeps elite solutions and searches for lower-cost feasible schedules. Plotting best fitness per generation therefore trends downward as better chromosomes are found.

### 17. What is technician utilization?
In Power BI, `Technician Utilization %` estimates GA scheduled hours divided by total technician weekly capacity across the schedule week span.

### 18. What is DAX?
Data Analysis Expressions — the formula language used for Power BI measures and calculated columns.

### 19. What is a semantic model?
The analytical model behind the report: tables, relationships, measures, and hierarchies that visuals query. In PBIP it lives under `Usyad Power Bi report.SemanticModel`.

### 20. Why did we use PBIP instead of PBIX?
PBIP stores report and model as text folders (including TMDL), which is easier to version in GitHub and inspect in Cursor than a single binary PBIX file.

### 21. What is TMDL?
Tabular Model Definition Language — text files that define tables, columns, measures, and relationships in the Power BI semantic model.

### 22. How does Power BI connect to SQL Server?
In the active New project, mart tables use Import mode via Power Query `Sql.Database("USAYD-PC\SQLEXPRESS", "PredMaintDW")`. Refresh loads data into the model.

### 23. How do slicers filter visuals?
Slicers apply filters through model relationships. For example, selecting a plant filters engines via `DimEngine` → facts. Disconnected tables like RuleCatalog are used through measures, not relationships.

### 24. Why can some measures return blank?
Examples: `Estimated Cost Avoided` is hard-coded `BLANK()`. Watchlist/model measures return blank if no valid ML model remains in context. Some calculations blank out when required dates are missing.

### 25. Which parts use synthetic data?
Plants, technicians, engine-to-plant assignments, commission dates, and maintenance work orders are synthetic (seed 42). Sensor trajectories and RUL truth are NASA C-MAPSS FD001.

### 26. What are the major limitations?
Synthetic operations/costs; demo fitness weights; single FD001 subset; one-shot Gold loader; incomplete `run_pipeline.py`; some Power BI measures/docs mismatches; GA/GREEDY stored as model names.

### 27. What does an operating cycle mean?
One recorded operating observation step for an engine in C-MAPSS. Engines have many cycles from healthy to near failure.

### 28. How is train RUL calculated?
In Silver: `max_cycle - cycle` for training engines, so RUL reaches 0 at the final failure cycle.

### 29. How is test RUL calculated?
`max_cycle - cycle + true_rul`, where `true_rul` comes from `RUL_FD001.txt` via `silver.rul_truth`.

### 30. Why cap RUL at 125?
Early-life RUL values can be very large and dominate regression training. Capping at 125 (`rul_capped` / `RUL_CAP`) stabilizes learning while test evaluation can still use uncapped RUL.

### 31. What sensors were dropped and why?
Sensors 1, 5, 6, 10, 16, 18, 19 are treated as constant/near-constant for FD001 and dropped in Silver. Fourteen informative sensors remain as `s*`.

### 32. What are `*_sm` features?
Five-cycle rolling averages of kept sensors using a SQL window: current row plus four preceding cycles. They reduce noise before ML.

### 33. What is `engine_uid`?
A global engine identifier: train engines keep NASA id 1–100; test engines use 1000 + NASA id (1001–1100).

### 34. What is Isolation Forest used for?
Unsupervised anomaly scoring of sensor patterns to produce a health index (0–100) for each engine.

### 35. What do expert rules R1–R6 do?
They encode maintenance logic on top of ML outputs (low RUL, high failure probability, degradation, sensor spikes, and combinations) and create alerts with severity and recommended actions.

### 36. Why schedule after prediction?
Prediction alone does not assign technicians. Scheduling allocates limited skilled labor across risky engines while considering travel, cost, and conflicts.

### 37. How does Greedy scheduling work?
It processes the 30 riskiest jobs in order and assigns each to the earliest feasible technician slot with capacity, preferring shorter travel when tied.

### 38. How is a GA chromosome represented?
A list of `(technician_index, slot_index)` pairs, one gene per maintenance job.

### 39. Did GA beat Greedy in our results?
Yes on overall fitness, travel km, and labor cost in `docs/gold_results/ga_vs_greedy.csv`. Greedy had a lower raw risk_penalty term because it tends to book earlier slots.

### 40. What pages are in the dashboard?
Executive Summary; Fleet Health & Risk; Engine Watchlist; Alerts & Expert Rules; Maintenance & Cost; Smart Scheduling; Model Performance.

### 41. How many DAX measures are in the saved model?
52 named measures in `_Measures.tmdl` of the New project.

### 42. Why can DimModel contain GA and GREEDY?
Because scheduling metrics were written into `gold.model_metrics` using `model_name` values `GA` and `GREEDY`, and DimModel is populated from those names. They are schedulers, not ML models.

### 43. What is Import mode vs DirectQuery?
Import copies data into the Power BI model on refresh. DirectQuery queries SQL live. Our mart tables are Import. That makes visuals fast but requires refresh after warehouse updates.

### 44. What is Tabular Editor 2 used for?
We used Tabular Editor scripts under `reports/powerbi_dax/` to create many measures in bulk against the semantic model instead of typing each measure manually in Desktop.

### 45. What business decision can page 3 support?
Which engines need urgent watch: low predicted RUL, high failure probability, and expected near-term failures under the selected ML model.

### 46. What should you say if asked about Estimated Cost Avoided?
It is intentionally blank (`BLANK()`). We did not implement a validated cost-avoidance model, so showing a number would be misleading.

### 47. How do we know Power BI CSV extracts mostly match SQL?
`reports/powerbi_live_data_comparison.md` reports 9 PASS and 4 FAIL. Failures include timestamp precision and some fact value differences; foreign keys still passed.

### 48. What is the end-to-end workflow in one sentence?
NASA + synthetic files → staging → bronze → silver → Python Gold (ML, rules, scheduling) → mart star schema → Power BI dashboard.

### 49. Who are the intended users?
Maintenance managers, reliability engineers, planners/schedulers, and executives who need fleet risk and cost visibility.

### 50. If the examiner asks “is everything production-ready?”
No. It is a complete academic end-to-end demonstration. Sensor degradation is real NASA data, but plants, costs, technicians, and schedules are synthetic, and some orchestration/docs still need cleanup.
