<a id="top"></a>

<div align="center">

# House Price Prediction

**Estimating house prices (in ₹ lakh) with linear regression**

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?logo=scikitlearn&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?logo=jupyter&logoColor=white)

[View notebook](model/house_price_model.ipynb) · [View dataset](dataset/house_data.csv) · [Report a bug](https://github.com/abhiblock-96/house-price-model/issues)

</div>

## Overview

A beginner-friendly regression project covering data exploration, model training, evaluation and residual analysis.

## Dataset

200 rows with no missing values or duplicates.

| Column | Description | Correlation with price |
|---|---|---|
| `area_sqft` | Area in square feet | 0.96 |
| `bedrooms` | Number of bedrooms | 0.89 |
| `bathrooms` | Number of bathrooms | 0.86 |
| `house_age_years` | Age of the house | -0.15 |
| `distance_from_city_km` | Distance from the city | -0.18 |
| `price_lakh` | Price in ₹ lakh (target) | |

## Results

Linear regression with an 80/20 train-test split (`random_state=41`):

| Metric | Value |
|---|---|
| R² | 0.952 |
| MAE | ₹6.38 lakh |
| RMSE | ₹8.61 lakh |

### Coefficients

Each value is the estimated price change for a one-unit increase, holding the other features fixed.

| Feature | Effect (₹ lakh) |
|---|---|
| Area, per sq ft | +0.046 |
| Extra bedroom | +3.27 |
| Extra bathroom | +3.10 |
| Each year of age | -0.64 |
| Each km from the city | -1.14 |

## Getting Started

```bash
git clone https://github.com/abhiblock-96/house-price-model.git
cd house-price-model
python -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
cd model
jupyter notebook house_price_model.ipynb
```

## Project Structure

```text
house-price-model/
├── dataset/house_data.csv
├── model/
│   ├── house_price_model.ipynb
│   └── report.html          # data profiling report
└── requirements.txt
```

## Limitations

- The dataset is small, and results come from a single split.
- Area, bedrooms and bathrooms are likely correlated with each other, so read individual coefficients with caution.
- The model should not be used for real property valuation.

## Roadmap

- [ ] Cross-validation
- [ ] Comparison with Ridge and Random Forest
- [ ] Location features
- [ ] A simple prediction app

## Author

Abhishek Maurya ([@abhiblock-96](https://github.com/abhiblock-96))
