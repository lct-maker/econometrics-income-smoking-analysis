# Family Income and Cigarette Smoking
## An Econometric Analysis

## Project Overview

This project examines the relationship between annual
family income and cigarette smoking probability among
adults aged 30–64 in the United States.

The analysis uses nationally representative survey
data and econometric regression techniques to evaluate
the relationship between income, demographic
characteristics and smoking behavior.

## Technologies

- Stata
- IPUMS NHIS
- Statistical modeling
- Data visualization

## Dataset

- Source: National Health Interview Survey (NHIS), 2020
- Original dataset: 37,358 observations
- Cleaned dataset: 17,502 observations
- Population: U.S. adults aged 30–64
- Dependent variable: Current cigarette smoking status
- Independent variable: Annual family income

## Methodology

- Data cleaning and sample restrictions
- Missing-value treatment and variable recoding
- Logarithmic income transformation
- Weighted descriptive statistics
- Exploratory data analysis
- Weighted linear probability models
- Heteroskedasticity-robust standard errors
- Hypothesis testing and model comparison

## Exploratory Data Analysis

![Smoking Probability by Income](smoking_by_income.png)

Weighted smoking prevalence by family income:

| Annual family income | Smoking prevalence |
|---|---:|
| Below $30,000 | 29.2% |
| $30,000–$59,999 | 20.2% |
| $60,000 or more | 9.7% |
| Overall | 14.94% |

## Regression Analysis

Two weighted linear probability models were estimated.
The alternative model introduces educational attainment
to investigate potential omitted variable bias.

```stata
* Base specification
regress smoker ln_income age age_sq female ///
    [pweight=sampweight], vce(robust)

* Alternative specification
regress smoker ln_income age age_sq female i.educ6 ///
    [pweight=sampweight], vce(robust)
```

### Regression Results

| Metric | Base Model | Alternative Model |
|---|---:|---:|
| Log income coefficient | -0.093428 | -0.066815 |
| Robust standard error | 0.004397 | 0.004682 |
| Observations | 17,431 | 17,347 |
| R-squared | 0.0535 | 0.0724 |
| Education controls | No | Yes |

The income coefficient is statistically significant
at the 1% level in both models.

## Key Findings

- Higher family income is associated with lower
  cigarette smoking probability.
- A 1% increase in family income is associated with
  an approximately 0.067 percentage point decrease in
  smoking probability in the preferred model.
- Including education reduces the absolute magnitude
  of the estimated income coefficient by 28.5%.
- The estimated relationship exhibits diminishing
  marginal effects in absolute terms.

## Limitations

- Potential omitted variable bias and reverse causality
- Limitations of the linear probability model
- Family income top-coded at $250,000
- Restricted population and cross-sectional survey data

The estimated relationships should not be interpreted
as definitive causal effects.

## Academic Context

- University of Delaware
- ECON306 - Econometrics
- Fall 2026
