# Five-Minute Project Presentation Script

**PredMaintDW — Predictive Maintenance Data Warehouse and Business Intelligence**  
Speak naturally. Aim for about five minutes.

---

## Opening (about 40 seconds)

Good morning. Our project is **PredMaintDW**, a predictive maintenance data warehouse and Power BI solution built for our Data Warehousing and Business Intelligence course.

The business problem is simple: if we wait for an engine to fail before we repair it, downtime is expensive and dangerous. Traditional reactive maintenance fixes problems after they happen. We built a system that estimates how much life an engine has left, raises alerts early, and helps schedule technicians efficiently.

We used the **NASA C-MAPSS FD001** turbofan sensor dataset for real degradation signals, and we added **synthetic** plants, technicians, and maintenance records so we could demonstrate a full warehouse and dashboard.

---

## End-to-end system (about 90 seconds)

The pipeline follows a **medallion architecture**:

1. **Staging** — raw NASA sensor files and synthetic CSVs are loaded into SQL Server tables under the `stg` schema using `etl/load_staging.py`.
2. **Bronze** — `bronze.usp_load_bronze` copies staging into append-only bronze tables and stamps every row with `batch_id`, `load_ts`, and `source_file`.
3. **Silver** — `silver.usp_load_silver` cleans the data: deduplication, type conversion, median imputation for missing maintenance durations, rolling sensor averages, and Remaining Useful Life (RUL) calculation.
4. **Gold** — Python in `ml/run_gold.py` trains machine learning models, builds engine health scores, fires expert rules R1–R6, and runs scheduling optimization. Results land in the `gold` schema.
5. **Mart** — star-schema fact and dimension tables are loaded for Power BI.
6. **Power BI** — a seven-page dashboard reads mainly from the `mart` schema.

So the story for one engine is: sensors over many cycles → cleaned features → predicted RUL and failure risk → alert if rules fire → schedule a technician → show it on the dashboard.

---

## Machine learning (about 60 seconds)

We predict two things:

- **Remaining Useful Life (RUL)** with Linear Regression and XGBoost Regressor.
- **Failure within 30 cycles** with Logistic Regression and XGBoost Classifier.

Features are fourteen smoothed sensors plus three operating settings and the cycle number. We use **GroupKFold** so the same engine never appears in both training and validation folds. That reduces data leakage.

On the held-out NASA test engines, recorded results in `docs/gold_results/model_metrics.csv` show:

- XGBoost test RMSE about **19.46**, NASA Score about **729**
- Linear Regression test RMSE about **22.67**, NASA Score about **1328**

So XGBoost is the stronger RUL model on this run. We also use Isolation Forest for a health index and KMeans for degradation stages.

---

## Scheduling (about 40 seconds)

After we identify Critical and Warning engines, we schedule up to **30** inspection jobs across technicians using:

- a **Greedy** baseline, and
- a **Genetic Algorithm** with population 100 and 200 generations.

Lower fitness is better. Recorded comparison:

- Greedy fitness ≈ **3829.8**
- GA fitness ≈ **2877.2**

GA reduced labor cost and travel distance in this demo. The fitness weights are explicit demonstration weights, not real fitted business costs.

---

## Power BI dashboard (about 50 seconds)

The active report is in `powerbi/PredMaint_Fixed_Project_New/`. It has **seven pages**:

1. Executive Summary  
2. Fleet Health and Risk  
3. Engine Watchlist  
4. Alerts and Expert Rules  
5. Maintenance and Cost  
6. Smart Scheduling  
7. Model Performance  

The saved semantic model contains **52 DAX measures**. From the live validation notes, the test fleet snapshot has **100** engines in health facts, about **20** critical, **43** alerts, and **835** cleaned maintenance work orders.

---

## Closing (about 20 seconds)

In short, we built a complete DW and BI pipeline: NASA sensors plus operational context, medallion ETL, predictive models, rule-based alerts, schedule optimization, and a Power BI dashboard for decision support. The main limitation is that plants, technicians, costs, and schedules are synthetic, so financial and utilization numbers should be interpreted as a demonstration, not production operations.

Thank you. We are ready for questions.
