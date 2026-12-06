
# Probability Distribution Function (Short Notes)

## 1. Introduction

A **Probability Distribution** describes how probabilities are assigned to the possible values of a random variable.

A random variable is a variable whose value depends on the outcome of a random experiment.

### Types of Probability Distribution

1. Discrete Probability Distribution
2. Continuous Probability Distribution

---

## 2. Discrete Probability Distribution

A discrete probability distribution describes a random variable that takes countable values.

It is represented by the **Probability Mass Function (PMF)**.

### Formula

$$
P(X=x)=p(x)
$$

### Properties

1. Non-negative probability:

$$
P(X=x)\geq0
$$

2. Sum of all probabilities equals 1:

$$
\sum_xP(X=x)=1
$$

3. Probability lies between 0 and 1:

$$
0\leq P(X=x)\leq1
$$

### Example: Rolling a Dice

| Outcome ($X$) | Probability |
|:---:|:---:|
| 1 | $1/6$ |
| 2 | $1/6$ |
| 3 | $1/6$ |
| 4 | $1/6$ |
| 5 | $1/6$ |
| 6 | $1/6$ |

Total probability:

$$
\sum P(X=x)=6\times\frac{1}{6}=1
$$

---

## 3. Continuous Probability Distribution

A continuous probability distribution describes a random variable that can take any value within a given range.

It is represented by the **Probability Density Function (PDF)**.

### Formula

$$
f(x)
$$

Probability over an interval:

$$
P(a\leq X\leq b)=\int_a^b f(x)\,dx
$$

### Properties

1. Non-negative density:

$$
f(x)\geq0
$$

2. Total area under the curve equals 1:

$$
\int_{-\infty}^{\infty}f(x)\,dx=1
$$

3. Probability of an exact value is zero:

$$
P(X=a)=0
$$

### Examples

- Height of a person.
- Weight of a student.
- Temperature.
- Time taken to complete a task.

---

## 4. Cumulative Distribution Function (CDF)

The **Cumulative Distribution Function (CDF)** gives the probability that a random variable is less than or equal to a particular value.

### Formula

$$
F(x)=P(X\leq x)
$$

For a discrete random variable:

$$
F(x)=\sum_{t\leq x}P(X=t)
$$

For a continuous random variable:

$$
F(x)=\int_{-\infty}^{x}f(t)\,dt
$$

---

## 5. Difference Between PMF, PDF and CDF

| Function | Full Form | Purpose |
|---|---|---|
| PMF | Probability Mass Function | Probability of an individual discrete value |
| PDF | Probability Density Function | Density of a continuous random variable |
| CDF | Cumulative Distribution Function | Cumulative probability up to a value |

---

## 6. Applications

1. Machine Learning and Artificial Intelligence.
2. Statistical analysis and Data Science.
3. Weather forecasting.
4. Risk assessment.
5. Financial analysis.
6. Scientific research.

---

## 7. Conclusion

Probability distribution is an important concept in statistics that explains how probabilities are distributed among the possible values of a random variable.

Discrete distributions use PMF, continuous distributions use PDF, and CDF represents cumulative probability.
  
