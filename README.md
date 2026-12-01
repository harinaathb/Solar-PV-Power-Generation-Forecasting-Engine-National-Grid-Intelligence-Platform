# Solar PV Power Generation Forecasting Engine

**National Grid Intelligence Platform**

![R](https://img.shields.io/badge/R-Forecasting_Pipeline-276DC3?style=flat-square&logo=r&logoColor=white)
![CatBoost](https://img.shields.io/badge/CatBoost-Model-FFCC00?style=flat-square)
![LightGBM](https://img.shields.io/badge/LightGBM-Model-2E8B57?style=flat-square)
![XGBoost](https://img.shields.io/badge/XGBoost-Model-EB5B2C?style=flat-square)
![License](https://img.shields.io/badge/License-Apache_2.0-blue?style=flat-square)

An end-to-end machine learning platform that forecasts solar PV power generation across **17 installations**. It combines gradient-boosted models (CatBoost, LightGBM, XGBoost) with microclimate features and presents the results in an interactive analytics dashboard.

## Why Forecast Solar Output

Solar generation changes with cloud cover, temperature, and local conditions. Grid operators need to know in advance how much power each installation will deliver so they can balance supply and demand and keep the grid stable. This project predicts that output for each installation and makes the results easy to explore.

## Highlights

- **17 installations:** forecasts are produced across all PV sites in the dataset.
- **Three gradient-boosting models:** CatBoost, LightGBM, and XGBoost are trained and compared.
- **Microclimate features:** local weather and site conditions are used as model inputs, supported by external data sources.
- **Analytics dashboard:** an interactive frontend for exploring forecasts and installation performance.
- **Submission-ready output:** predictions are written in the format given by the test-set submission template.

## How It Works

```mermaid
flowchart LR
    A["Training data + additional data"] --> C["Data cleaning and feature engineering"]
    B["External data (microclimate)"] --> C
    C --> D["Train CatBoost, LightGBM, XGBoost"]
    D --> E["Predict on test set"]
    E --> F["Submission file in output/"]
    E --> G["Analytics dashboard"]
```

1. **Load data:** historical generation data from `TrainingData` and `TrainingData_Additional` is combined with weather inputs from `ExternalData`.
2. **Clean:** malformed CSV files are repaired with `fix_csv.R`.
3. **Engineer features:** microclimate and time-based features are built for each installation.
4. **Train models:** CatBoost, LightGBM, and XGBoost models are fitted.
5. **Predict:** forecasts are generated for the test set using the `TestSet_SubmissionTemplate` format.
6. **Explore:** results are saved to `output/` and visualized in the dashboard.

## Models

| Model | Role |
| :-- | :-- |
| **CatBoost** | Gradient boosting with strong handling of categorical features |
| **LightGBM** | Fast, memory-efficient gradient boosting |
| **XGBoost** | Regularized gradient boosting baseline |

## Repository Structure

```
.
|-- ExternalData/                  # External weather and microclimate data
|-- TrainingData/                  # Primary training data
|-- TrainingData_Additional/       # Supplementary training data
|-- TestSet_SubmissionTemplate/    # Template for the prediction output format
|-- output/                        # Generated predictions and results
|-- frontend/                      # Interactive analytics dashboard
|-- catboost_info/                 # CatBoost training logs (auto-generated)
|-- main.R                         # Main training and forecasting pipeline
|-- fix_csv.R                      # CSV repair utility
|-- catboost-R-Windows-1.2.7.tgz   # CatBoost R package (Windows build)
|-- LICENSE
+-- README.md
```

## Getting Started

### Prerequisites

- R 4.x
- The R packages used by `main.R`, including `catboost`, `lightgbm`, and `xgboost`
- Node.js (for the dashboard)

### 1. Clone the repository

```bash
git clone https://github.com/harinaathb/Solar-PV-Power-Generation-Forecasting-Engine-National-Grid-Intelligence-Platform.git
cd Solar-PV-Power-Generation-Forecasting-Engine-National-Grid-Intelligence-Platform
```

### 2. Install CatBoost for R

On Windows, install the bundled package:

```r
install.packages("catboost-R-Windows-1.2.7.tgz", repos = NULL, type = "source")
```

On other platforms, install CatBoost following the [official CatBoost R instructions](https://catboost.ai/docs/en/installation/r-installation-binary-installation).

### 3. Install the remaining R packages

```r
install.packages(c("lightgbm", "xgboost"))
```

Install any other packages that `main.R` loads at the top of the file.

### 4. Prepare the data

If a CSV file fails to load, repair it first:

```bash
Rscript fix_csv.R
```

### 5. Run the pipeline

```bash
Rscript main.R
```

Predictions and results are written to the `output/` folder.

### 6. Launch the dashboard

The dashboard lives in `frontend/`. Install its dependencies and start it following the instructions in that folder.

## Output

The pipeline writes forecasts to `output/` in the structure defined by `TestSet_SubmissionTemplate/`, so the files can be submitted or consumed by the dashboard without conversion.

## Troubleshooting

| Problem | Solution |
| :-- | :-- |
| CatBoost fails to install | Use the bundled `.tgz` on Windows, or follow the official instructions for your platform. |
| CSV loading errors | Run `fix_csv.R` to repair malformed files. |
| Missing package errors | Install the packages loaded at the top of `main.R`. |
| Pipeline runs slowly | Training three boosted models on 17 installations is compute-heavy. Use a machine with more cores. |

## License

Distributed under the [Apache License 2.0](LICENSE).
