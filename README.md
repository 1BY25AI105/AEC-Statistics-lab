# AEC Statistics Lab - Statistical Data Analysis and Visualization

Lab programs, interactive web apps and case studies for the AEC Statistics (SDAV) Lab, Sem 3, undergraduate AIML.

**Name:** _add your name here_  
**Roll number:** 1BY25AI105  
**Guide:** Sanjay M

## Contents

| File | Contents |
|------|----------|
| [`AEC Statistics 1st Class .ipynb`](AEC%20Statistics%201st%20Class%20.ipynb) | Python basics, coin and dice simulation, conditional probability |
| [`AEC Statistics 4th Class .ipynb`](AEC%20Statistics%204th%20Class%20.ipynb) | Program 1: probability and Bayes' theorem, with exercises |
| [`AEC Statistics 5th Class .ipynb`](AEC%20Statistics%205th%20Class%20.ipynb) | Program 2: Binomial, Poisson and Geometric distributions |
| [`AEC Statistics 5th Class(Case Study 1).ipynb`](AEC%20Statistics%205th%20Class%28Case%20Study%201%29.ipynb) | Program 2 case study: manufacturing quality control |
| [`ui for Different Distributions.html`](ui%20for%20Different%20Distributions.html) | Web app for the discrete distributions |
| [`AEC Statistics 6th Class.ipynb`](AEC%20Statistics%206th%20Class.ipynb) | Program 3: Normal, Exponential, Central Limit Theorem and moments |
| [`normal distribution class 7 (2).html`](normal%20distribution%20class%207%20%282%29.html) | Web app for the continuous distributions |
| [`AEC_Class_8.ipynb`](AEC_Class_8.ipynb) | Program 3: shorter version with a CLT simulation |
| [`AEC Statistics Class 9.ipynb`](AEC%20Statistics%20Class%209.ipynb) | Program 4: curve fitting by least squares |
| [`AEC Statistics Class 10.ipynb`](AEC%20Statistics%20Class%2010.ipynb) | Program 5: correlation and regression |
| [`Aec_Statistics_Class_11.ipynb`](Aec_Statistics_Class_11.ipynb) | Program 6: sampling distributions, confidence intervals and Z-tests |
| [`AEC STATISTICS CLASS 12.ipynb`](AEC%20STATISTICS%20CLASS%2012.ipynb) | Program 7: t-tests and Chi-square tests |
| [`aec statistics class 12.ipynb`](aec%20statistics%20class%2012.ipynb) | Program 8: time series analysis and ARIMA forecasting |
| [`Spam Detection Case study.ipynb`](Spam%20Detection%20Case%20study.ipynb) | Case study OE1: spam detection with Naive Bayes |
| [`Student Performance Analysis Case Study.ipynb`](Student%20Performance%20Analysis%20Case%20Study.ipynb) | Case study OE4: student performance |
| [`Stock Market Case Study.ipynb`](Stock%20Market%20Case%20Study.ipynb) | Case study OE5: stock market forecasting |

## How to run

**Notebooks:** open them in Google Colab or Jupyter and run the cells from top to bottom. To install the libraries locally:

```bash
pip install notebook numpy pandas matplotlib seaborn scipy statsmodels scikit-learn wordcloud yfinance certifi
```

**Web apps:** download the `.html` file and open it in any modern browser. They are plain HTML, CSS and JavaScript, with nothing to install.

---

## Class 1 - Python Basics and Simulation

File: `AEC Statistics 1st Class .ipynb` (uses NumPy, Pandas and Matplotlib)

- **Student marks:** builds a DataFrame of 5 students, finds the mean mark (74.2) and plots a bar chart.
- **Coin toss:** simulates 10 and then 1000 tosses. The saved run gave 497 heads in 1000 tosses, so P(Head) = 0.497.
- **Dice roll:** simulates 1, 10 and 100 rolls and counts how often each face appears.
- **Conditional probability:** out of 100 students, 60 play cricket, 40 play football and 25 play both.
  - P(Football | Cricket) = 25/60 ≈ 41.67%
  - P(Cricket | Football) = 25/40 = 62.5%

---

## Lab Program 1 - Probability and Bayes' Theorem

File: `AEC Statistics 4th Class .ipynb` (uses NumPy, Matplotlib and itertools)

| Topic | Result |
|-------|--------|
| P(2 heads in 2 tosses) | 0.25 |
| Addition rule on a die, A = even, B = greater than 3 | P(A∪B) = 0.6667 |
| Bayes' theorem: 1% prevalence, 99% sensitivity, 5% false positives | P(Disease \| Positive) = 16.67% |

**Law of Large Numbers** (saved run, seed 42)

| Tosses | P(H) |
|--------|------|
| 10 | 0.6000 |
| 100 | 0.4500 |
| 1000 | 0.5050 |
| 10000 | 0.4940 |

The running probability is plotted on a log scale and settles near the true value of 0.5.

### Exercises

| Exercise | Result |
|----------|--------|
| 1. Three coin tosses | Exactly 3 heads = 0.125, exactly 2 heads = 0.375, at least 1 head = 0.875 |
| 2. Single die | Even = 0.5, odd = 0.5, greater than 4 = 0.3333, at most 3 = 0.5 |
| 3. Two dice | Sum is 7 = 0.1667, sum above 8 = 0.2778, same number = 0.1667, at least one 6 = 0.3056 |
| 5. Law of Large Numbers | Plot of cumulative P(H) over 10,000 tosses |
| 6. Conditional probability, P(even \| greater than 3) | 0.6667 |
| 7. Medical test: 2% prevalence, 95% sensitivity, 4% false positives | P(Disease \| Positive) = 32.65% |
| 8. Email classification: P(Spam \| "offer") | 66.67% |

**Inference:** even an accurate medical test gives a low P(Disease | Positive) when the disease is rare, because most positives come from the much larger healthy group.

---

## Lab Program 2 - Discrete Probability Distributions

File: `AEC Statistics 5th Class .ipynb` (uses NumPy, SciPy and Matplotlib)

**Binomial, n = 20, p = 0.35:** mean = np = 7. The PMF is plotted as a bar chart with a dashed line at the mean.

**Poisson:** theoretical mean against the mean of 5000 simulated values

| λ | Theoretical mean | Simulated mean |
|---|------------------|----------------|
| 1 | 1.0 | 0.976 |
| 3 | 3.0 | 2.998 |
| 5 | 5.0 | 5.008 |
| 10 | 10.0 | 9.987 |

As λ increases, the PMF shifts right, gets wider and flatter, and looks more symmetric.

**Geometric, p = 0.3:** mean = 1/p = 3.3333, P(X=1) = 0.3000, P(X>5) = 0.1681

### Case Study 1 - Manufacturing Quality Control

File: `AEC Statistics 5th Class(Case Study 1).ipynb`

| Question | Model | Result |
|----------|-------|--------|
| 1-4 | Binomial, n = 20, p = 0.05 | Mean = 1 defect per batch |
| 5 | Binomial, n = 20, p = 0.10 | Mean = 2 defects per batch, the graph shifts right |
| 6 | Poisson λ = 5 against Binomial n = 100, p = 0.05 | Nearly the same values (table below) |
| 7 | Geometric, p = 0.05 | Mean = 20 inspections, P(X=1) = 0.05, P(X>5) = 0.7738 |

Part of the Question 6 comparison:

| x | Poisson | Binomial |
|---|---------|----------|
| 0 | 0.00674 | 0.00592 |
| 3 | 0.14037 | 0.13958 |
| 5 | 0.17547 | 0.18002 |
| 8 | 0.06528 | 0.06487 |
| 10 | 0.01813 | 0.01672 |

**Inference:** doubling the defect rate doubles the expected number of defects per batch. When n is large and p is small, the Poisson distribution is a good approximation to the Binomial.

### Discrete distributions web app

File: `ui for Different Distributions.html`

Navigation: **Home**, **Binomial**, **Poisson** and **Geometric**. You enter the values and each module gives:

- **Probability calculator** and statistics cards (mean, variance, standard deviation, E[X²], skewness)
- **PMF calculator** for `P(X = k)`
- **CDF calculator** for `P(X ≤ k)` and `P(X > k)`
- **PMF bar chart** with a dashed line at the mean and a hover tooltip

Results for the default inputs:

| Module | Default inputs | PMF | CDF |
|--------|----------------|-----|-----|
| Binomial | n = 20, p = 0.35, k = 7 | P(X=7) = 0.184401 | P(X≤7) = 0.601027 |
| Poisson | λ = 4, k = 3 | P(X=3) = 0.195367 | P(X≤3) = 0.433470 |
| Geometric | p = 0.30, k = 3 | P(X=3) = 0.147000 | P(X≤3) = 0.657000 |

### Formulas used

| Distribution | PMF | Mean | Variance | Skewness |
|--------------|-----|------|----------|----------|
| Binomial | `C(n,k) p^k (1-p)^(n-k)` | `np` | `np(1-p)` | `(1-2p) / sqrt(np(1-p))` |
| Poisson | `e^(-λ) λ^k / k!` | `λ` | `λ` | `1 / sqrt(λ)` |
| Geometric | `(1-p)^(k-1) p` | `1/p` | `(1-p) / p²` | `(2-p) / sqrt(1-p)` |

For all three, `E[X²] = Variance + Mean²`.

---

## Lab Program 3 - Continuous Distributions and Central Limit Theorem

Files: `AEC Statistics 6th Class.ipynb` (full program) and `AEC_Class_8.ipynb` (shorter version)

**Normal distribution and the 68-95-99.7 rule** (Z ~ N(0, 1))
- P(-1 < Z < 1) ≈ 0.6827
- P(-2 < Z < 2) ≈ 0.9545
- P(-3 < Z < 3) ≈ 0.9973

**Z-score standardization** (exam scores, μ = 70, σ = 10, `Z = (X - μ) / σ`)

| Score | Z | Percentile |
|-------|---|------------|
| 60 | -1.00 | 15.9% |
| 70 | 0.00 | 50.0% |
| 80 | 1.00 | 84.1% |
| 90 | 2.00 | 97.7% |

**Machine learning link:** Xavier weight initialization for a Dense(784→128) layer gives σ = 0.046829.

**Exponential distribution**

| λ | Mean (1/λ) | Variance (1/λ²) |
|---|------------|-----------------|
| 0.5 | 2.0000 | 4.0000 |
| 1.0 | 1.0000 | 1.0000 |
| 2.0 | 0.5000 | 0.2500 |
| 3.0 | 0.3333 | 0.1111 |

Memoryless property for λ = 1: P(X > 3 | X > 1) = P(X > 2) = 0.135335

**Central Limit Theorem** (2000 sample means for each n)

| Population | Std at n = 1 | n = 5 | n = 30 | n = 100 |
|------------|--------------|-------|--------|---------|
| Uniform(0, 1) | 0.2893 | 0.1284 | 0.0519 | 0.0292 |
| Exponential(1) | 1.0251 | 0.4614 | 0.1762 | 0.1007 |
| Binomial(10, 0.3) | 1.4870 | 0.6739 | 0.2635 | 0.1485 |

`AEC_Class_8.ipynb` repeats this for Exp(1) with 3000 samples of size 5, 30, 100 and 500.

**Inference:** whatever the population looks like, the sample means become more bell-shaped as n grows, and their spread falls roughly as 1/√n.

**Moments:** the raw moments of N(0, 1) are 0, 1, 0 and 3. Central moments are also estimated from 1000 values of N(5, 2²).

**House size example:** 9 house sizes with mean 2000 and standard deviation 694.62 sq ft are converted to Z-scores and plotted before and after.

### Continuous distributions web app

File: `normal distribution class 7 (2).html`

**Module 1: Normal, shaft diameters in manufacturing.** Enter μ, σ, the specification limits and a diameter x. For the defaults (μ = 10 mm, σ = 0.05 mm, limits 9.90 to 10.10 mm), 95.45% of shafts are within specification and 4.55% are defective. The curve is shaded by quality region.

**Module 2: Exponential, time between cloud requests.** Enter the arrival rate and time thresholds. For the defaults (λ = 12 requests per minute, t = 5 s):
- mean gap = 5 seconds
- P(T ≤ 5) = 63.21% and P(T > 5) = 36.79%
- memoryless check: P(T > 8 | T > 3) = P(T > 5) = 36.79%

**Module 3: Central Limit Theorem, warehouse processing time.** The problem statement is written, but the inputs, calculation and chart are still placeholders.

---

## Lab Program 4 - Curve Fitting by Method of Least Squares

File: `AEC Statistics Class 9.ipynb` (uses NumPy and Matplotlib)

Four types of curve are fitted to generated noisy data (seed 42) and compared using R².

| Fit | Method | Fitted equation | R² |
|-----|--------|-----------------|----|
| Linear | Normal equations | `y = 2.1847x + 3.2771` | 0.9667 |
| Quadratic | `np.polyfit` with degree 2 | `y = 1.5108x² - 2.0773x + 2.7127` | 0.9765 |
| Exponential | Linearized as `ln y = ln a + bx` | `y = 1.8999·e^(0.8231x)` | 0.9943 |
| Power | Linearized as `ln y = ln a + b ln x` | `y = 2.0010·x^2.0478` | 0.9831 |

All four fits are plotted in a 2×2 grid.

**Inference:** all four models fit well. The power fit still differs from the curve that generated the data (`1.5·x^2.3`), because taking logs gives the noise in small y values more weight.

---

## Lab Program 5 - Correlation Analysis and Lines of Regression

File: `AEC Statistics Class 10.ipynb` (uses NumPy, SciPy, Matplotlib and statsmodels)

**Study hours vs exam marks** (10 observations)

| Task | Result |
|------|--------|
| Pearson r (manual and SciPy) | 0.998829 |
| Y on X | `y = 4.6703x + 36.4066` |
| X on Y | `x = 0.2136y - 7.7600` |
| `r² = byx × bxy` | 0.9977 |
| Predicted marks for 7.5 hours | 71.43 |

**Spearman rank correlation** (ranks given by two judges): ρ = 0.842424, the same manually and with SciPy.

Plots: both regression lines, residual plot and rank plot.

**Inference:** marks rise almost perfectly linearly with study hours in this data, and the two judges agree strongly.

---

## Lab Program 6 - Sampling Distributions, Confidence Intervals and Z-Tests

File: `Aec_Statistics_Class_11.ipynb` (uses NumPy, SciPy and Matplotlib)

The population is 100,000 values from N(50, 10²).

**Standard error** (`SE = σ / √n`, 3000 samples for each n)

| n | Theoretical SE | Simulated SE |
|---|----------------|--------------|
| 5 | 4.4721 | 4.4094 |
| 10 | 3.1623 | 3.1898 |
| 30 | 1.8257 | 1.8487 |
| 50 | 1.4142 | 1.4160 |
| 100 | 1.0000 | 1.0141 |

**Confidence intervals** (n = 100, sample mean = 49.3693)

| Confidence | Interval | Width |
|------------|----------|-------|
| 90% | (47.7243, 51.0143) | 3.2900 |
| 95% | (47.4093, 51.3293) | 3.9200 |
| 99% | (46.7933, 51.9453) | 5.1520 |

**Z-tests** (α = 0.05)

| Test | Z | p-value | Decision |
|------|---|---------|----------|
| One-sample mean (μ₀ = 50, n = 50) | 0.4579 | 0.6470 | Fail to reject H0 |
| Proportion (90 out of 200, p₀ = 0.40) | 1.4434 | 0.1489 | Fail to reject H0 |

Plots: sampling distributions, Z-test rejection region, and standard error against sample size.

**Inference:** larger samples give a smaller standard error, and higher confidence needs a wider interval. The sample for the first test was drawn from a population with mean 52, so failing to reject μ₀ = 50 is a Type II error: the test missed a real difference.

---

## Lab Program 7 - Student's t-Test and Chi-Square Test

File: `AEC STATISTICS CLASS 12.ipynb` (uses NumPy, SciPy, Pandas and Matplotlib)

All tests use α = 0.05.

| Test | Statistic | p-value | Decision |
|------|-----------|---------|----------|
| One-sample t-test (μ₀ = 70) | t = 2.1009 | 0.0595 | Fail to reject H0 |
| Two-sample t-test | t = 2.8649 | 0.0103 | Reject H0 |
| Paired t-test, one-tailed (mean difference -7.1) | t = -22.5780 | < 0.0001 | Reject H0 |
| Chi-square goodness of fit (dice fairness) | χ² = 5.1600 | 0.3967 | Fail to reject H0 |
| Chi-square test of independence (Cramer's V = 0.2252) | χ² = 20.2800 | < 0.0001 | Reject H0 |

Plots: t against Normal distribution, before and after blood pressure, and observed against expected dice counts.

**Inference:** blood pressure dropped by 7.1 on average, which is very unlikely to be chance. The dice counts are consistent with a fair die, since 5.16 is below the critical value of 11.0705.

---

## Lab Program 8 - Time Series Analysis and Forecasting

File: `aec statistics class 12.ipynb` (uses NumPy, Pandas, Matplotlib and statsmodels)

Uses 72 months of generated data (from January 2018) with an upward trend, a 12-month seasonal pattern and random noise.

| Step | Result |
|------|--------|
| Additive decomposition | Trend from 106.23 to 152.61, residual std = 3.7521 |
| Moving average RMSE | 7.8077 (3 months), 14.5240 (6 months), 14.5975 (12 months) |
| Holt-Winters additive | RMSE = 4.0972 |
| ADF test, original series | p = 0.9976, not stationary |
| ADF test, first difference | p < 0.0001, stationary |
| ARIMA(1,1,1)(1,1,1,12) | AIC = 307.3881, BIC = 316.6389 |
| 12-month forecast on held-out data | RMSE = 4.4580, MAPE = 2.48% |

Plots: decomposition, ACF and PACF, and forecast against actual values.

**Inference:** the seasonal ARIMA model forecasts the last 12 months with an average error of about 2.5%. The moving average and Holt-Winters values measure fit on the full series, so they should not be compared directly with the forecast RMSE.

---

## Case Studies

The OE1 and OE5 notebooks are based on instructor notebooks.

### OE1 - Spam Detection using Naive Bayes

File: `Spam Detection Case study.ipynb`

Classifies 5,574 SMS messages (86.6% ham, 13.4% spam) from the UCI SMS Spam Collection using Bag of Words and Multinomial Naive Bayes with Laplace smoothing. The split is 4,459 training and 1,115 testing messages, with a vocabulary of 7,716 words.

| Accuracy | Spam precision | Spam recall | Spam F1 |
|----------|----------------|-------------|---------|
| 98.48% | 97.83% | 90.60% | 94.08% |

**Effect of the decision threshold**

| Threshold | False positives | False negatives |
|-----------|-----------------|-----------------|
| 0.30 | 5 | 13 |
| 0.50 | 3 | 14 |
| 0.70 | 2 | 15 |
| 0.80 | 2 | 18 |
| 0.90 | 1 | 18 |

**Inference:**
- Always predicting ham would already give 86.60% accuracy, so precision and recall matter more than accuracy here.
- "free" is about 10 times more likely in spam (0.008461) than in ham (0.000850).
- A higher threshold blocks fewer real messages but lets more spam through.

### OE4 - Student Performance Analysis

File: `Student Performance Analysis Case Study.ipynb`

Uses the UCI Student Performance mathematics data (395 students, 33 variables, no missing values). The final grade G3 is out of 20, with mean 10.42 and median 11.

| Question | Test | Result | Decision |
|----------|------|--------|----------|
| Do final grades differ by gender? | Welch's t-test | t = -2.0651, p = 0.0396 | Reject H0, small effect (Cohen's d ≈ -0.21) |
| Do grades change from G1 to G3? | Paired t-test | t = -3.5517, p = 0.0004 | Reject H0, about 0.49 marks lower |
| Is the average different from 12? | One-sample t-test | t = -6.8750, p < 0.0001 | Reject H0 |
| Is mother's education linked to pass/fail? | Chi-square | χ² = 6.2847, p = 0.0986 | Fail to reject H0 |
| Are absences linked to G3? | Pearson | r = 0.0342, p = 0.4973 | Fail to reject H0 |
| Is study time linked to G3? | Spearman | ρ = 0.1052, p = 0.0367 | Reject H0, very weak |

**Regression**

| Model | R² | RMSE |
|-------|----|------|
| Simple (study time only, all data) | 0.0096 | 4.55 |
| Multiple, training data | 0.1687 | 4.18 |
| Multiple, testing data | 0.0533 | 4.41 |

The multiple model uses study time, absences, past failures and both parents' education. Only past failures (coefficient -2.1148) and mother's education (0.6314) are significant at the 5% level.

**Inference:** several results are statistically significant but small, and these predictors explain little of the variation in final grades.

### OE5 - Stock Market Return Analysis and Forecasting

File: `Stock Market Case Study.ipynb`

Three years of daily Infosys (INFY.NS) prices from Yahoo Finance: 742 trading days from 18 December 2023 to 18 December 2026. The split is chronological, with 593 days for training and 149 for testing.

- **Returns:** mean daily log return = -0.000336, standard deviation = 0.0172, excess kurtosis = 2.57
- **Normality:** rejected by the Shapiro-Wilk and D'Agostino tests (p < 0.05), as the tails are heavier than normal
- **Stationarity:** prices are non-stationary (ADF p = 0.856) and become stationary after first differencing
- **Model choice:** ARIMA(0,1,0) has a lower AIC (5422.70) than ARIMA(1,1,1) (5426.05)
- **Residuals:** the Ljung-Box test finds no leftover autocorrelation (p = 0.343 at lag 10, 0.497 at lag 20)

| Model | MAE | RMSE | MAPE |
|-------|-----|------|------|
| ARIMA(0,1,0) | 67.65 | 79.04 | 6.03% |
| Moving average (30 days) | 88.90 | 105.87 | 8.44% |
| Holt's smoothing | 96.38 | 118.49 | 8.50% |

**30-day forecast:** flat at ₹1098.90, with a 95% interval that widens to about ₹845.62 to ₹1352.18 by day 30.

**Inference:** ARIMA(0,1,0) is a random walk, so its best forecast is simply the last known price. It had the lowest error of the three, which shows how hard daily prices are to predict. This is a lab exercise, not investment advice.

---

## Datasets

Dataset files are not included in this repository.

| Case study | Data | How to get it |
|------------|------|---------------|
| OE1 Spam Detection | [UCI SMS Spam Collection](https://archive.ics.uci.edu/dataset/228/sms+spam+collection) | Downloaded automatically by the notebook |
| OE4 Student Performance | [UCI Student Performance](https://archive.ics.uci.edu/dataset/320/student+performance) | Download it and place `student-mat.csv` in `../datasets/student-performance/` |
| OE5 Stock Market | INFY.NS daily prices | Downloaded from Yahoo Finance by the notebook. Create the folder `../datasets/raw/oe5_stock_market/` first, as the notebook saves a copy there |

The `../` paths are relative to the folder the notebook runs in, so either create those folders one level up or edit the path in the notebook.

## Notes

- **Class 12 files:** two notebooks have names that differ only in upper and lower case. Windows and macOS usually keep only one of them when the repository is cloned, so open them on GitHub or in Colab.
- **Results may change:** the OE5 notebook always downloads the latest three years, and some simulations do not use a fixed seed.
- **`AEC_Class_8.ipynb`:** the saved memoryless output (-0.814878) is wrong because of a missing bracket. The correct value is 0.135335, as shown in the 6th class notebook.
- **OE4 simple regression:** the code cell prints R² = -0.0333 because the predictions were sorted before scoring. The table above uses the correct value from the notebook's written explanation, 0.0096.
