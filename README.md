# Paid media reporting with Airflow and Streamlit

I built a daily pipeline for six paid media exports and a Streamlit app for checking the results. The pipeline runs as a Python script or as an Airflow DAG. Both use the same [validation rules](marketing_data_ops/validation.py) and [transformations](marketing_data_ops/transform.py).

**To see the pipeline output in the dashboard, select “Portfolio multi-platform sample” in the sidebar.** The app opens on a separate public dataset so you can explore it before running a job.

## Run it locally

Use Python 3.11 from the repository root. The local script runs without an Airflow scheduler.

```sh
python3.11 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python scripts/run_pipeline.py
streamlit run dashboard/app.py
```

| Dashboard selection | Data behind it |
| --- | --- |
| Kaggle global ads performance | [Global Ads Performance](data/public/global_ads_performance_daily.csv) for Google Ads, Meta and TikTok. I use this dataset in my [React dashboard](https://github.com/yyzquwu/marketing-analytics-dashboard) too. |
| Portfolio multi-platform sample | `output/unified_campaign_daily.csv`, built from the [sample extracts](data/raw/) for Google Ads, Meta, TikTok, YouTube, Microsoft Ads and Other. |

Try narrowing the date range and choosing one platform to compare spend, conversions and cost per acquisition. The public data includes revenue for calculating return on ad spend. The pipeline sample has delivery and conversion metrics only. You can upload a CSV in the unified format or download the filtered rows.

## What happens during a run

1. **Read and validate.** Each source must have rows, the required columns and valid dates. The job checks designated metrics for negative values and the latest date in each file for freshness.
2. **Normalize.** I convert Google Ads and YouTube spend from micros and map fields like Meta's `actions_purchase` and TikTok's `conversion` to `conversions`. For example, `2741784906` micros in the [Google sample](data/raw/google_ads/campaign_daily.csv) becomes $2,741.78.
3. **Aggregate and write.** The job sums impressions, clicks, spend and conversions by date, source, account, campaign ID and campaign name. It computes CTR, CPC and CPA from those totals and writes the CSV. A zero denominator produces zero in this sample.

The [configuration](config/pipeline.yml) allows a two-day lag relative to **May 18, 2025**. I fixed the reference date so the historical sample stays reproducible. Update it when testing newer extracts. On a failed run, look in `output/incidents/` for the task and error details.

## Run the DAG

```sh
docker compose up
```

Open [local Airflow](http://localhost:8080), sign in using the standalone credentials from the logs, and trigger [`marketing_campaign_daily`](dags/marketing_campaign_daily.py). It runs daily with catchup disabled. The DAG passes the sample records between tasks as JSON. For larger exports, I’d pass paths to staged files instead.

Run `python -m pytest` from the repository root to check the pipeline and dashboard data loading.
