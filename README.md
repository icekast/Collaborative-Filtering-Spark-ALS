# Collaborative Filtering with Spark ALS

A movie recommendation project that uses the alternating least squares algorithm in Apache Spark. It builds personalized recommendations from MovieLens ratings. The repository includes PySpark notebooks, scripts for loading data into HDFS, a FastAPI service, and a web interface.

## Run locally

1. Start the Docker services with `docker compose up -d`.
2. Download MovieLens with `python3 scripts/download_movielens.py --variant 32m`.
3. Load the data into HDFS with `bash scripts/load_to_hdfs.sh`.
4. Open Jupyter at <http://localhost:8888> and run `notebooks/Recommender.ipynb`.

## Reported results

The project previously reported an RMSE of 0.787 on 31,725,920 ratings from 200,948 users across 23,350 movies. These figures are from the existing project notes.

## Rights

See [COPYRIGHT.md](COPYRIGHT.md). MovieLens data is subject to its own terms.
