
# Binomial Distribution vs Normal Distribution

## 1. Binomial Distribution

A **Binomial Distribution** is a discrete probability distribution that represents the number of successes in a fixed number of independent trials, where each trial has only two possible outcomes: success or failure.

### Conditions
- Fixed number of trials ($n$).
- Two possible outcomes: success or failure.
- Independent trials.
- Constant probability of success ($p$).

### Probability Formula

$$
P(X=x)=\binom{n}{x}p^x(1-p)^{n-x}
$$

### Parameters

| Symbol | Description |
|:---:|---|
| $n$ | Total number of trials |
| $x$ | Number of successes |
| $p$ | Probability of success |
| $1-p$ | Probability of failure |

### Example: Coin Toss

A fair coin is tossed 5 times. Find the probability of getting exactly 3 heads.

Given:
- $n=5$
- $x=3$
- $p=0.5$

Solution:

$$
P(X=3)=\binom{5}{3}(0.5)^3(0.5)^2
$$

$$
=10\times0.125\times0.25
$$

$$
\boxed{P(X=3)=0.3125}
$$

**Answer: 31.25%**

---

## 2. Normal Distribution

A **Normal Distribution** is a continuous probability distribution in which data is symmetrically distributed around the mean, forming a bell-shaped curve.

### Characteristics

1. Bell-shaped and symmetric.
2. Mean = Median = Mode.
3. Total area under the curve is 1.
4. Approximately 68% of data lies within 1 standard deviation.
5. Approximately 95% lies within 2 standard deviations.
6. Approximately 99.7% lies within 3 standard deviations.

### Probability Density Function (PDF)

$$
f(x)=\frac{1}{\sigma\sqrt{2\pi}}
e^{-\frac{(x-\mu)^2}{2\sigma^2}}
$$

### Parameters

| Symbol | Description |
|:---:|---|
| $x$ | Variable value |
| $\mu$ | Mean |
| $\sigma$ | Standard deviation |
| $\pi$ | Mathematical constant |
| $e$ | Euler's number |

### Empirical Rule (68-95-99.7 Rule)

| Range | Percentage |
|---|---:|
| $\mu\pm1\sigma$ | 68% |
| $\mu\pm2\sigma$ | 95% |
| $\mu\pm3\sigma$ | 99.7% |

---

## 3. Differences Between Binomial and Normal Distribution

| Basis | Binomial | Normal |
|---|---|---|
| Type | Discrete | Continuous |
| Values | Countable | Continuous range |
| Parameters | $n,p$ | $\mu,\sigma$ |
| Shape | May be symmetric or skewed | Bell-shaped |
| Application | Number of successes | Heights, weights, marks |
| Probability | Individual outcomes | Intervals |

### Conclusion

Binomial distribution is used to calculate the number of successes in a fixed number of independent trials, whereas normal distribution is used to represent continuous data that follows a bell-shaped pattern.

A binomial distribution can be approximated by a normal distribution when the sample size is sufficiently large and both $np$ and $n(1-p)$ are sufficiently large.
  
