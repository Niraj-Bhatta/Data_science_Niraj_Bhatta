
# Hypothesis Testing: P-value, T-value, and Chi-Square (χ²) Test

## 1. Hypothesis Testing

Hypothesis Testing is a statistical method used to make decisions about a population based on sample data.

It helps determine whether an assumption or claim about a population is statistically supported by the collected data.

### Types of Hypotheses

- **Null Hypothesis (H₀):** Assumes that there is no significant difference, relationship, or effect.
- **Alternative Hypothesis (H₁):** Assumes that there is a significant difference, relationship, or effect.

**Example:**
- H₀: A new teaching method does not improve student performance.
- H₁: A new teaching method improves student performance.

## 2. P-value

The P-value is the probability of obtaining results as extreme as, or more extreme than, the observed results, assuming the null hypothesis is true.

### Interpretation

| P-value | Decision |
|---|---|
| p < 0.05 | Reject the null hypothesis. |
| p ≥ 0.05 | Fail to reject the null hypothesis. |

- A small p-value indicates strong evidence against H₀.
- A large p-value indicates insufficient evidence against H₀.

**Example:** If p = 0.02, the result is statistically significant at the 5% significance level.

## 3. T-value (T-statistic)

The T-value is a statistical measure used to determine how far a sample mean is from a hypothesized population mean in terms of standard error.

It is commonly used in a T-test to compare means.

### Formula

t = (x̄ - μ) / (s / √n)

Where:

- x̄ = Sample mean.
- μ = Hypothesized population mean.
- s = Sample standard deviation.
- n = Sample size.

### Interpretation

- A larger absolute T-value generally indicates stronger evidence against the null hypothesis.
- A T-value close to zero indicates that the sample mean is close to the hypothesized mean.
- The final decision depends on the degrees of freedom and significance level.

### Applications

- Comparing average student marks.
- Comparing employee salaries.
- Testing the effectiveness of a new treatment.
- Comparing the performance of two machine learning models.

## 4. Chi-Square (χ²) Test

The Chi-Square test is a statistical method used to determine whether there is a significant association between categorical variables or whether observed frequencies differ from expected frequencies.

It works with frequency or count data.

### Formula

χ² = Σ [(O - E)² / E]

Where:

- O = Observed frequency.
- E = Expected frequency.
- Σ = Sum of all categories.

### Types of Chi-Square Tests

1. **Chi-Square Goodness of Fit Test:** Determines whether observed data follows an expected distribution.
2. **Chi-Square Test of Independence:** Determines whether two categorical variables are associated.

### Example

A researcher wants to determine whether gender is associated with a preference for online or offline learning.

| Gender | Online | Offline |
|---|---:|---:|
| Male | 30 | 20 |
| Female | 25 | 25 |

The Chi-Square Test of Independence can determine whether learning preference is associated with gender.

### Interpretation

- Higher Chi-Square values generally indicate greater differences between observed and expected frequencies.
- A small p-value (less than 0.05) indicates a statistically significant result.
- A large p-value (0.05 or greater) indicates insufficient evidence of an association.

## 5. Difference Between P-value, T-value, and Chi-Square Test

| Parameter | P-value | T-value | Chi-Square Test |
|---|---|---|---|
| Purpose | Measures statistical evidence against H₀. | Measures standardized difference between means. | Tests differences in frequencies or associations between categorical variables. |
| Data | Depends on the statistical test. | Usually numerical data. | Categorical frequency data. |
| Result | Probability between 0 and 1. | Can be positive or negative. | Non-negative value. |
| Application | Statistical significance. | Comparing means. | Testing categorical relationships. |

## 6. Applications in Data Science

- A/B testing and experiment evaluation.
- Comparing machine learning model performance.
- Analyzing customer preferences.
- Medical and healthcare research.
- Educational performance analysis.
- Feature selection and categorical data analysis.

## 7. Important Exam Points

- **Hypothesis Testing:** Statistical method for testing assumptions using sample data.
- **H₀:** Null hypothesis.
- **H₁:** Alternative hypothesis.
- **P-value:** Measures evidence against the null hypothesis.
- **T-value:** Measures the standardized difference between a sample statistic and a hypothesized value.
- **Chi-Square Test:** Used for categorical frequency data.
- **Significance Level:** Commonly 0.05.
- **Decision:** Reject H₀ when p < 0.05.

**Remember:**
- P-value tells us whether the result is statistically significant.
- T-value is commonly used when testing means.
- Chi-Square is commonly used when testing categorical data.
