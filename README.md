[README.md](https://github.com/user-attachments/files/35698194/README.md)
# Market Pipe Thickness Loss Analysis

Exploratory data analysis and regression modelling to find out whether pipe properties and operating conditions can predict **pipe wall thickness loss (mm)**.

The project's key result is a **data leakage finding**. An early model scored R² = 0.85, but that score came entirely from a column derived from the target. Once that column was removed, none of the remaining features could predict thickness loss better than simply guessing the average.

---

## Dataset

- **Rows:** 1,000 pipes
- **Columns:** 11
- **Missing values:** none
- **Source:** https://www.kaggle.com/datasets/sajidbinsalim/market-pipe-thickness-loss-dataset

| Column | Description |
|---|---|
| `Pipe_Size_mm` | Nominal pipe diameter (mm) |
| `Thickness_mm` | Original wall thickness (mm) |
| `Material` | Carbon Steel, Stainless Steel, PVC, HDPE, Fiberglass |
| `Grade` | API 5L X42 / X52 / X65, ASTM A106 Grade B, ASTM A333 Grade 6 |
| `Max_Pressure_psi` | Maximum operating pressure (psi) |
| `Temperature_C` | Operating temperature (°C) |
| `Corrosion_Impact_Percent` | Corrosion impact (%) |
| `Time_Years` | Years in service |
| `Thickness_Loss_mm` | **Target:** wall thickness lost (mm) |
| `Material_Loss_Percent` | Thickness loss as a % of original thickness |
| `Condition` | Normal / Moderate / Critical |

---

## Project Workflow

1. **Data inspection:** shape, data types, missing values, summary statistics
2. **Exploratory data analysis:** distributions, category counts, correlation heatmap, and thickness loss by material, grade, pipe size and time in service
3. **Leakage check:** testing whether any feature is derived from the target
4. **Preprocessing:** label encoding of `Material` and `Grade`, 80/20 train-test split, standard scaling
5. **Modelling:** Linear Regression, Polynomial Regression, Random Forest and SVR, with hyperparameters tuned by `GridSearchCV`
6. **Evaluation:** R², MAE, RMSE, residual plots, coefficients and feature importance

---

## Key Findings

### 1. `Condition` leaks the target

`Condition` turned out to be thickness loss split into bands, with no overlap:

| Condition | Thickness loss range (mm) |
|---|---|
| Normal | 0.01 – 1.99 |
| Moderate | 2.04 – 5.00 |
| Critical | 5.01 – 9.99 |

With `Condition` as a feature, Linear Regression reached **R² = 0.85**, but only because the model was reading the answer back. `Condition` was removed. `Material_Loss_Percent` was also excluded, because it's calculated from thickness loss.

### 2. Without leakage, the features have no predictive power

| Model | R² | MAE (mm) | RMSE (mm) |
|---|---|---|---|
| Linear Regression | -0.034 | 2.62 | 3.03 |
| SVR (linear kernel) | -0.059 | 2.66 | 3.07 |
| Polynomial Regression (degree 2) | -0.098 | 2.67 | 3.13 |
| Random Forest | -0.145 | 2.76 | 3.19 |

A negative R² means each model performs **worse than predicting the mean** for every pipe. The rest of the analysis supports this:

- Every feature's correlation with `Thickness_Loss_mm` is below 0.07.
- The model's predictions cluster around 4.4–5.9 mm, while actual values span 0–10 mm.
- The residuals are spread evenly instead of being bell-shaped.
- Thickness loss does not increase with `Time_Years`, which is physically unrealistic for real pipes.

### 3. The dataset appears to be synthetic

Thickness loss looks randomly generated and independent of the other columns, so the coefficient and feature-importance charts reflect noise rather than real drivers.

---

## Conclusion

The headline R² of 0.85 came entirely from data leakage. After removing the leaky column, **no feature in this dataset meaningfully predicts pipe thickness loss**. The main lessons:

- Check whether any feature is derived from the target before trusting a high score.
- Compare models against a simple baseline (predicting the mean).
- Use residual plots to check whether a model has actually learned anything.

Predicting thickness loss in practice would need real inspection data, where corrosion rate, environment and time in service drive the loss.

---

## Repository Structure

```
├── data/
│   └── market_pipe_thickness_loss_dataset.csv
├── Market_Pipe_Thickness_Loss_Analysis.ipynb
├── requirements.txt
└── README.md
```

---

## How to Run

```bash
git clone https://github.com/<your-username>/<repo-name>.git
cd <repo-name>
pip install -r requirements.txt
jupyter notebook Market_Pipe_Thickness_Loss_Analysis.ipynb
```

**requirements.txt**
```
pandas
numpy
matplotlib
seaborn
scikit-learn
jupyter
```

---

## Tools

Python · pandas · NumPy · Matplotlib · Seaborn · scikit-learn · Jupyter Notebook
