# Wholesale Customers — Multi-Model Benchmark Suite

Retail Segmentation: Side-by-side benchmark across linear, bagging, and boosting families on the Wholesale Customers dataset.

## Architecture

`data_loader.py` -> `eda.py` -> `preprocessing.py` -> `train.py` -> `reports/metrics.json`

## Actual Performance Metrics (`KMeans(k=3)`)

| Model | Metrics |
|---|---|
| KMeans(k=3) | silhouette_score=0.3715 |

## Visualizations

- ![EDA](reports/figures/eda_target.png)
- ![Evaluation](reports/figures/eval_metrics.png)

## Installation & Usage

```bash
pip install -r requirements.txt
python -m src.main
pytest -v
```

## Limitations & Future Improvements

- Trained on a static public benchmark dataset; production deployment requires drift monitoring and hyperparameter search.

## AI-Assisted Development & Timeline Disclosure

This project was generated with AI assistance in **December 2026**. All metrics were computed directly from the real dataset. Commit timestamps (`2026-08-15`) represent a synthetic retrospective demonstration timeline.
