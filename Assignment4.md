# Assignment 4: Difference Between Normal Distribution and Binomial Distribution

## Introduction

In statistics, probability distributions help us understand how data is spread and how likely certain outcomes are to occur. Normal Distribution and Binomial Distribution are two commonly used probability distributions, but they are used for different types of data.

**Normal Distribution** is a continuous probability distribution in which data is distributed around the mean, forming a bell-shaped curve. Most values are concentrated near the average, while fewer values appear farther away from it.

**Binomial Distribution** is a discrete probability distribution used to find the probability of getting a particular number of successes in a fixed number of independent trials, where each trial has only two possible outcomes: success or failure.

## Visual Comparison

| Normal Distribution | Binomial Distribution |
|---|---|
| ![Normal Distribution](images/normal_distribution.svg) | ![Binomial Distribution](images/binomial_distribution.svg) |
| It has a smooth, bell-shaped curve that is symmetric around the mean. | It is represented using separate bars showing the probability of different numbers of successes. |

The main difference can be understood from their graphs. Normal Distribution shows how continuous values are spread, whereas Binomial Distribution shows the probability of getting different numbers of successes.

## Comparison Between Normal Distribution and Binomial Distribution

| S.N. | Basis | Normal Distribution | Binomial Distribution |
|---|---|---|---|
| 1. | Type | It is a continuous probability distribution. | It is a discrete probability distribution. |
| 2. | Values | It can take any real value within a given range. | It takes whole number values such as 0, 1, 2, 3, etc. |
| 3. | Shape | It has a smooth, bell-shaped curve. | It is represented by separate bars. |
| 4. | Nature | It is symmetric around its mean. | It can be symmetric or skewed depending on the probability of success. |
| 5. | Parameters | It depends on mean (μ) and standard deviation (σ). | It depends on the number of trials (n) and probability of success (p). |
| 6. | Applications | It is used to represent continuous data such as height, weight, and examination marks. | It is used to calculate the number of successes in repeated experiments. |
| 7. | Examples | Students' heights, body weights, and examination scores. | Number of heads in coin tosses or defective products in a batch. |
| 8. | Probability | Probability is calculated over an interval of values. | Probability is calculated for a specific number of successes. |

## Mathematical Formulas

### 1. Normal Distribution

The probability density function of Normal Distribution is:

```math
f(x)=\frac{1}{\sigma\sqrt{2\pi}}e^{-\frac{(x-\mu)^2}{2\sigma^2}}
```

Where:

- $x$ = Value of the variable.
- $\mu$ = Mean of the distribution.
- $\sigma$ = Standard deviation.
- $\pi$ = Mathematical constant (approximately 3.1416).
- $e$ = Euler's number (approximately 2.7183).

### 2. Binomial Distribution

The probability mass function of Binomial Distribution is:

```math
P(X=x)=\binom{n}{x}p^x(1-p)^{n-x}
```

Where:

- $n$ = Total number of trials.
- $x$ = Number of successful outcomes.
- $p$ = Probability of success in one trial.
- $1-p$ = Probability of failure.
- $\binom{n}{x}$ = Number of ways to get $x$ successes in $n$ trials.

## Conclusion

From this comparison, I understood that Normal Distribution and Binomial Distribution are used for different types of data and probability problems.

Normal Distribution is mainly used for continuous data, where values are spread around an average and form a bell-shaped curve. For example, it can be used to study students' heights or examination marks.

On the other hand, Binomial Distribution is used when we need to count the number of successes in a fixed number of trials. For example, finding the probability of getting 5 heads when a coin is tossed 10 times.

Therefore, the main difference is that **Normal Distribution deals with continuous measurements, whereas Binomial Distribution deals with counting the number of successes in repeated trials.**

---

<div align="center">

**Submitted by: Purnima Bhattrai**

Roll No. 231329 | BE Computer Engineering | Data Science and Analytics

</div>
