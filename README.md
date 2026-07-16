# California Home Price Prediction

Predicts the **sale price** of single-family homes in California from about a
year of MLS sold-listing data, using gradient-boosted decision trees. The
pipeline cleans and filters ~13 months of listings, engineers domain features
(price per bedroom, lot utilization, property age, ZIP-level average price, an
amenity score, and more), and compares several regression models on a
**time-based holdout** — training on earlier months and testing on the most
recent one.

> Author: **Ethan Chuang**

---

## Results

Models were compared on a held-out test month. Gradient-boosted trees clearly
won; the best model predicts sale prices with a **median error under ~8%**.

| Model | R² | RMSE | MAPE | Median MAPE |
|---|---|---|---|---|
| **Gradient Boosting** | **0.88** | $316k | 12.2% | **7.9%** |
| Random Forest | 0.80 | $414k | 16.2% | 9.6% |
| Decision Tree | 0.65 | $544k | 26.5% | 18.0% |
| Linear Regression | 0.43 | $698k | 46.6% | 31.3% |

The final script also tunes **XGBoost, CatBoost, and LightGBM** gradient-boosting
implementations. *(Median MAPE is often the most intuitive metric here: half of
predicted prices land within that percentage of the true sale price.)*

---

## Data

- **Source:** CRMLS (California Regional Multiple Listing Service) **sold**
  listings, one CSV per month from **Sept 2024 through Sept 2025** (~13 files).
- **Target:** `ClosePrice` — the final sale price.
- **Scope:** filtered to `Residential` / `SingleFamilyResidence`.

> ⚠️ The raw MLS data is **not included** in this repo — it's proprietary,
> licensed MLS data, not public. The script expects the monthly CSVs locally
> (see [Running it](#running-it)).

---

## Method

| Stage | What happens |
|---|---|
| **Load** | Concatenate ~13 monthly CRMLS CSVs into one dataset |
| **Filter** | Keep single-family residential sales; drop dozens of agent/office/administrative columns |
| **Impute** | Fill missing values (median for continuous fields, 0 for yes/no flags, mean for lat/long) |
| **Clean outliers** | Trim `ClosePrice` to the 0.5–99.5 percentile range; sanity-bound living area, bathrooms, bedrooms, and lot size |
| **Feature engineering** | See below |
| **Split** | **Time-based**: train on earlier months, test on the most recent month (Sept 2025) |
| **Model** | Compare Linear Regression, Decision Tree, Random Forest, Gradient Boosting, XGBoost, CatBoost, LightGBM |
| **Evaluate** | R², RMSE, MAE, MAPE, median MAPE, and a predicted-vs-actual scatter plot |

### Engineered features

`bed_bath` (bedroom/bathroom ratio), `prop_age`, `lot_utilization`
(living area / lot size), `bed_sq_ft`, `bath_sq_ft`, `garage_per_bed`,
`amenity_score` (view + pool + new construction), and `postal_avg_price`
(average close price by ZIP code), plus month/year extracted from the close date.

---

## Repository structure

```
CA-house-price-prediction/
├── README.md
├── requirements.txt
├── LICENSE
└── CA_house_predictions.py   # full pipeline: load → clean → engineer → model → evaluate
```

---

## Running it

**Requirements** (Python 3.9+):

```bash
pip install numpy pandas matplotlib seaborn scikit-learn xgboost lightgbm catboost
```

**Steps:**

1. Obtain the monthly CRMLS sold-listing CSVs and place them in a local folder.
2. Update the file paths at the top of `CA_house_predictions.py` (they currently
   point at a local machine, e.g. `/Users/ethanc/CRMLSSold/...`).
3. Run it:
   ```bash
   python CA_house_predictions.py
   ```
   It prints the evaluation metrics and shows a predicted-vs-actual price plot.

To try a different model, uncomment one of the model blocks near the bottom of
the script (each is pre-configured).

---

## Limitations & next steps

- Data paths are hard-coded; a small config or CLI argument would make the
  script portable.
- The raw MLS data can't be redistributed, so results aren't reproducible
  without CRMLS access.
- **Next steps:** cross-validated hyperparameter tuning, SHAP-based feature
  explanations, and packaging the pipeline into reusable functions.

---

*Educational project. CRMLS data is proprietary and used here under the author's
own access; it is not included or redistributed.*
