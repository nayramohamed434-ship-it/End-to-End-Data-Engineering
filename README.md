# E-commerce Analytics Data Pipeline

Team members: Nayra Mohamed, Malak Ahmed, Yoana Onsy, Myriam George

## Business questions
1. What is the monthly net revenue in GBP, USD and EUR?
2. Which are the top 10 products by revenue?
3. Which countries buy the most?
4. What is the cancellation rate per month?
5. Who are the top 10 customers?

## Data sources
| Source | Format | Licence |
|---|---|---|
| [UCI Online Retail II](https://archive.ics.uci.edu/dataset/502/online+retail+ii) (~1M rows, fact) | Excel in zip | CC BY 4.0 |
| [Frankfurter exchange rates](https://frankfurter.dev) (GBP to EUR/USD) | JSON API | Central-bank rates, free to use |

## Architecture
```
Excel + JSON API -> ingestion -> bronze (raw) -> silver (clean Parquet) -> quality checks -> PostgreSQL star schema -> SQL + charts (gold)
                                                                   \-> quarantine (bad rows)
```
Star schema: `fact_sales` (grain = one invoice line) with `dim_date`, `dim_product`, `dim_customer`, `dim_country`.

## Folder layout
```
config/          settings (paths, DB, URLs) + watermark.json
ingestion/       download raw data into bronze
transformations/ cleaning.py (silver) and quality_checks.py (quarantine)
warehouse/       schema.sql and load_warehouse.py
orchestration/   pipeline.py (DAG) and proof_tests.py
analytics/       analytics.sql, run_analytics.py, charts/
data/            bronze / silver / gold / quarantine
logs/            pipeline.log and row_counts.csv
report/          report outline and report.pdf
```

## How to run (Google Colab: open Run_in_Colab.ipynb and run the cells in order)

Locally:
```bash
pip install -r requirements.txt
docker compose up -d                 # PostgreSQL (or use your own, edit config/config.py)
python orchestration/pipeline.py     # full pipeline
python orchestration/proof_tests.py  # idempotency + incremental tests
```
Run the pipeline once first, then the proof tests, then run the pipeline again.

### Rebuild the report after a run
```bash
python report/build_report.py        # writes report/report.pdf
```
The report is built from the results of your own run: `data/gold/`, `data/quarantine/quality_report.csv`,
`logs/row_counts.csv` (including the row counts of the dimension tables), `logs/pipeline.log` and the charts in `analytics/charts/`.
Run the pipeline first, otherwise the report shows old numbers.

## Design notes
- Rates are loaded **incrementally** (watermark in `config/watermark.json`). Sales are a full load.
- The warehouse load is **idempotent**: truncate + reload in one transaction.
- Cleaning is pandas (ETL style); the business questions are SQL inside PostgreSQL (ELT style).
- Failing rows are never deleted: they go to `data/quarantine` and the `quarantine_sales` table.

## What is included in this submission
- `data/gold/`: results of the 5 business questions (Parquet + CSV)
- `data/quarantine/`: quality report, quarantined rows (Parquet) and a 200-row sample (CSV)
- `analytics/charts/`: the 5 charts used in the report
- `logs/`: `pipeline.log` (task status and duration) and `row_counts.csv`
- `report/report.pdf`: the final report
- `data/bronze` and `data/silver` contain small samples (1,000 rows) and the exchange-rate files. The full data (about 1M rows) is re-created by `python orchestration/pipeline.py`.
  Download links and licences are in the table above; the download script is `ingestion/ingestion.py`.
