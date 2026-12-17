
# Point Biserial Correlation (r_pb)

## 1. Definition

Point Biserial Correlation is a statistical method used to measure the relationship between one **continuous variable** and one **dichotomous (binary) variable**.

It determines the strength and direction of the relationship between two variables.

**Example:**
- Variable 1: Gender (Male = 0, Female = 1).
- Variable 2: Exam scores (continuous numerical values).

It helps determine whether the two groups have different average exam scores.

## 2. Objectives

- Measure the relationship between binary and continuous variables.
- Identify positive or negative associations.
- Analyze differences between two groups.
- Support statistical analysis in data science.

## 3. Formula

The Point Biserial Correlation coefficient is calculated as:

r_pb = (M₁ - M₀) / S_y × √(pq)

Where:

- M₁ = Mean of the continuous variable for group 1.
- M₀ = Mean of the continuous variable for group 0.
- S_y = Standard deviation of the continuous variable.
- p = Proportion of observations in group 1.
- q = Proportion of observations in group 0 (q = 1 - p).

## 4. Range and Interpretation

The correlation coefficient ranges from -1 to +1.

| Value | Interpretation |
|---|---|
| +1 | Perfect positive correlation |
| 0 | No linear correlation |
| -1 | Perfect negative correlation |

- **Positive correlation:** Group 1 tends to have higher values than group 0.
- **Negative correlation:** Group 1 tends to have lower values than group 0.
- **Zero correlation:** No linear association between the variables.

## 5. Example

Suppose a researcher wants to examine whether attending a training program is related to employee performance.

- Training: Attended (1) or Not Attended (0).
- Performance: Employee performance score (continuous).

Point Biserial Correlation can measure the strength and direction of the relationship between training attendance and performance scores.

## 6. Applications in Data Science

- Educational research (pass/fail vs. exam scores).
- Medical research (disease presence vs. blood pressure).
- Machine learning feature analysis.
- Customer behavior analysis (purchased/not purchased vs. spending).
- Employee performance analysis.

## 7. Advantages

- Simple to calculate and interpret.
- Measures relationships between binary and continuous variables.
- Useful for feature selection and statistical analysis.
- Provides both direction and strength of association.

## 8. Limitations

- Only suitable for one binary and one continuous variable.
- Does not establish causation.
- Sensitive to outliers and distribution characteristics.
- Results may be affected by unequal group sizes.

## 9. Difference Between Pearson and Point Biserial Correlation

| Pearson Correlation | Point Biserial Correlation |
|---|---|
| Measures the relationship between two continuous variables. | Measures the relationship between one continuous and one binary variable. |
| Uses Pearson's correlation coefficient (r). | Uses Point Biserial coefficient (r_pb). |
| Example: Height vs. Weight. | Example: Pass/Fail vs. Exam Scores. |

## 10. Important Exam Points

- **Symbol:** r_pb
- **Purpose:** Measures the relationship between one binary and one continuous variable.
- **Range:** -1 to +1.
- **Positive value:** Positive association.
- **Negative value:** Negative association.
- **Zero value:** No linear association.
- **Example:** Pass/Fail status and examination marks.

**Remember:** Point Biserial Correlation is a special case of Pearson Correlation where one variable is naturally dichotomous (has exactly two categories).
