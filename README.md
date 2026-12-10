# UCI-Combined-Cycle-Power-Plant-Dataset-analized-in-R
The dataset I used has almost 10,000 individual recorded data including duplicates here

# APM1205 Summative Assessment 2: Predicting Net Hourly Electrical Energy Output in a Combined Cycle Power Plant

**Course:** APM1205 – Linear Models  
**Author:** [Gavin Dallo]  
**Programming Language:** R (R Markdown to PDF)

---

## 1. Research Problem and Context
Combined Cycle Power Plants (CCPPs) generate electricity by coupling gas turbines and steam turbines in a single thermodynamic cycle. Even at full base load, net hourly electrical energy output (`PE`) fluctuates substantially due to ambient weather conditions and steam turbine exhaust pressure. This project develops, diagnoses, validates, and refines linear and polynomial regression models to predict net hourly electrical power output from ambient sensor measurements.

---

## 2. Dataset Information
* **Source:** UCI Machine Learning Repository – *Combined Cycle Power Plant Data Set* ([UCI Repository Link](https://uci.edu))
* **Citation:** Tüfekci, P. (2014). *Prediction of full load electrical power output of a base load operated combined cycle power plant using machine learning methods*. International Journal of Electrical Power & Energy Systems, 60, 126–140.
* **Sample Size:** $N = 9,568$ raw hourly observations (Sheet 1), cleaned to **$N = 9,527$ unique observations** after removing 41 exact duplicate rows.
* **Variables:**
  * `PE` *(Response)*: Net hourly electrical energy output ($\text{MW}$)
  * `AT`: Ambient temperature ($^\circ\text{C}$)
  * `V`: Exhaust vacuum ($\text{cm Hg}$)
  * `AP`: Ambient pressure ($\text{mbar}$)
  * `RH`: Relative humidity ($\%$)

---

## 3. Repository Contents
* `SA 2 Linear Modes_Dallo.Rmd`: Complete, executable R Markdown source code covering Parts I–IX.
* `SA-2-Linear-Modes_Dallo.pdf`: Final knitted PDF analytical report containing methodology, diagnostic plots, tables, and interpretations.
* `data/Folds5x2_pp.xlsx`: Raw UCI CCPP dataset workbook (`Sheet1` used for analysis).
* `README.md`: Project overview, repository structure, and instructions for reproducing the analysis.

---

## 4. Analytical Workflow (Parts I–IX)
1. **Part I – Research Problem, Exploration & Preparation:** Data ingestion, duplicate removal, summary statistics, and exploratory distributions/bivariate plots.
2. **Part II – Initial OLS Model:** Baseline multiple linear regression estimation, equation specification, slope interpretations, and global $F$-test.
3. **Part III – Diagnostics I (Unusual & Influential Observations):** Studentized residuals, hat-values, Cook's distance, DFFITS, DFBETAS, and sensitivity refitting.
4. **Part IV – Diagnostics II (Assumptions & Remedies):** Q-Q plots, Residuals vs. Fitted, Scale-Location, Component-Plus-Residual plots, Breusch–Pagan/NCV tests, Ramsey RESET, Box–Cox check, HC3 robust standard errors, and WLS comparison.
5. **Part V – Diagnostics III (Collinearity):** Pearson correlation matrix, Variance Inflation Factors (VIF), tolerance, and centered/scaled condition indices.
6. **Part VI – Model Selection:** Exhaustive all-subsets evaluation across all $2^4 = 16$ candidate models using Adjusted $R^2$, Mallows' $C_p$, AIC, AICc, BIC, LOOCV ($\text{PRESS}/n$), GCV, and 10-Fold CV.
7. **Part VII – Model Averaging:** Bayesian Model Averaging (BMA) with BIC posterior weights, symmetric Occam's Window ($\Delta\text{BIC} \le 6$), Posterior Inclusion Probabilities (PIP), and prediction comparison.
8. **Part VIII – Model Validation:** Reproducible 50/50 train/validation split (`set.seed(1205)`), locking the training model, out-of-sample RMSE/MAE/MAPE/$R^2$/95% PI coverage, and confirmatory validation refitting.
9. **Part IX – Polynomial Regression & Interactions:** Mean-centered hierarchical models respecting marginality (linear, quadratic, full second-order response surface, and cubic terms), nested $F$-tests, and conditional effect displays.

---

## 5. Instructions to Reproduce
1. Clone or download this repository to your local machine.
2. Open `SA 2 Linear Modes_Dallo.Rmd` in **RStudio** (ensure the working directory is set to the repository root so `data/Folds5x2_pp.xlsx` resolves cleanly).
3. Install required R packages if not already installed:
   ```r
   install.packages(c("tidyverse", "readxl", "knitr", "car", "lmtest", "sandwich", "MASS", "leaps", "BMA", "effects"))
   ```
4. Click **Knit** (to PDF) in RStudio—or run `rmarkdown::render("SA 2 Linear Modes_Dallo.Rmd")` in the R console—to regenerate `SA-2-Linear-Modes_Dallo.pdf`.
