# UpstartInterns-Task-1: Simple Linear Regression

**Level 1 Warm-Up** — Fit a simple linear regression on real data, interpret the coefficients in plain words, and plot and discuss the residuals.

## Project Files

- [`simple_linear_regression.ipynb`](simple_linear_regression.ipynb) — Executed Jupyter notebook with exploratory analysis, OLS regression fit, plain-English coefficient interpretation, and four-panel residual diagnostics.
- [`requirements.txt`](requirements.txt) — Python dependencies needed to run the notebook.

## What Was Done

### Dataset
We used **Ernst Engel's (1857) Belgian working-class household survey** bundled in `statsmodels.datasets.engel` (`n = 235` households, 0 missing values):
- **Predictor (`income`)**: Annual household income (Belgian francs), ranging from `377.06` to `4,957.81`
- **Target (`foodexp`)**: Annual household food expenditure (Belgian francs), ranging from `242.32` to `2,032.68`

### Fitted Model & Key Results
Fitting Ordinary Least Squares (`foodexp ~ income`) with `statsmodels` (cross-checked against `scikit-learn`'s `LinearRegression`) produced:

$$\widehat{\text{foodexp}} = 147.48 + 0.4852 \times \text{income}$$

- **Slope (`0.4852`, 95% CI `[0.457, 0.513]`, $p < 0.001$):** On average across this sample, each additional **1 Belgian franc** of annual income is associated with **0.4852 Belgian francs** more annual food expenditure (about **+48.52 francs per +100 francs** of income).
- **Intercept (`147.48`, 95% CI `[116.04, 178.91]`, $p < 0.001$):** Mathematically, the predicted food expenditure when `income = 0`. Because observed incomes start at `377.06` francs, this is an out-of-sample extrapolation that anchors the linear fit rather than representing a literal zero-income household.
- **Fit metrics:** $R^2 = 0.830$, $\text{RMSE} = 113.62$ francs, $\text{MAE} = 77.35$ francs.

### Residual Diagnostics
The notebook plots **Residuals vs. Fitted Values**, a **Scale-Location plot**, a **Residual Histogram + KDE**, and a **Normal Q-Q plot**, revealing:
- **Heteroscedasticity:** Residual spread widens sharply as income and fitted spending rise (confirmed by the Breusch-Pagan test: $\text{LM} = 109.26$, $p = 1.42 \times 10^{-25}$).
- **High-income overprediction / curvature:** The highest-income household (`income = 4,957.81`, `foodexp = 1,827.20`) has a residual of `-725.70` francs, consistent with Engel's Law (food share declines at higher incomes).
- **Heavy tails:** Residuals are centered near zero and approximately normal in the middle, but deviate at both extremes (`kurtosis = 12.64`).

## Decisions Made

1. **Single-predictor OLS in raw units:** Kept the model strictly to one feature (`income`) in original Belgian franc units so the slope and intercept translate directly into real-world quantities without scaling or log-transformation ambiguity.
2. **Bundled real dataset:** Chose `statsmodels.datasets.engel` instead of an external URL CSV so the notebook runs reliably offline with zero broken links.
3. **Retained all 235 rows:** The survey contains 3 exact duplicate value pairs; all 235 observations were kept as published in the standard `statsmodels` benchmark dataset.

## How to Run

1. **Clone the repository and enter the folder:**
   ```bash
   git clone https://github.com/santosh3105/UpstartInterns-Task-1.git
   cd UpstartInterns-Task-1
   ```

2. **Create a virtual environment and install dependencies:**
   ```bash
   python -m venv .venv
   # Windows PowerShell:
   .venv\Scripts\Activate.ps1
   # macOS / Linux:
   # source .venv/bin/activate

   pip install -r requirements.txt
   ```

3. **Open and run the notebook:**
   ```bash
   jupyter notebook simple_linear_regression.ipynb
   ```
   Or execute non-interactively from the terminal:
   ```bash
   jupyter nbconvert --to notebook --execute --inplace simple_linear_regression.ipynb
   ```
