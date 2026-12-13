# Assignment 5: Probability Density Function (PDF) and Cumulative Distribution Function (CDF)

## Introduction

In probability and statistics, PDF and CDF are two important functions used to understand the distribution of a continuous random variable. Both describe probability, but they explain it in different ways.

- **Probability Density Function (PDF)** describes how probability is distributed over different values of a continuous random variable. It helps us understand where the values are more concentrated.
- **Cumulative Distribution Function (CDF)** represents the total probability accumulated up to a particular value. It tells us the probability that a random variable is less than or equal to that value.

## 1. Probability Density Function (PDF)

A **Probability Density Function (PDF)** is a function that describes the distribution of probability for a continuous random variable. It helps us understand which range of values is more likely to occur.

In simple words, PDF shows the density of probability, and the probability of a value falling within a particular interval is calculated by finding the area under the curve.

### Formula

```math
P(a \leq X \leq b)=\int_a^b f(x)\,dx
```

Where:

| Symbol | Meaning |
|---|---|
| $f(x)$ | Probability density function |
| $X$ | Continuous random variable |
| $a$ | Lower limit of the interval |
| $b$ | Upper limit of the interval |
| $dx$ | Small change in the variable |

### Properties of PDF

1. A PDF is always non-negative, which means $f(x) \geq 0$.
2. The total area under the PDF curve is always equal to 1.
3. The probability of a continuous random variable taking one exact value is zero, i.e., $P(X=a)=0$.
4. Probability is calculated by finding the area under the curve between two values.
5. The density value can be greater than 1, but the total area under the curve must always be 1.

### Graph

![Probability Density Function Graph](images/pdf_graph.svg)

*The shaded area between a and b represents the probability that the random variable X lies within that interval.*

## 2. Cumulative Distribution Function (CDF)

A **Cumulative Distribution Function (CDF)** gives the total probability that a random variable takes a value less than or equal to a particular value.

In simple words, it keeps adding the probability from the beginning of the distribution up to the selected value. Unlike PDF, which shows probability density, CDF shows the accumulated probability.

### Formula

```math
F(x)=P(X\leq x)
```

For a continuous random variable:

```math
F(x)=\int_{-\infty}^{x} f(t)\,dt
```

Where:

| Symbol | Meaning |
|---|---|
| $F(x)$ | Cumulative distribution function |
| $X$ | Random variable |
| $x$ | Particular value up to which probability is calculated |
| $f(t)$ | Probability density function |
| $t$ | Integration variable |

### Properties of CDF

1. The value of CDF always lies between 0 and 1.
2. It is a non-decreasing function, meaning its value never decreases as x increases.
3. As $x$ approaches negative infinity, the CDF approaches 0.
4. As $x$ approaches positive infinity, the CDF approaches 1.
5. It gives the total accumulated probability up to a particular value.
6. For a continuous random variable, the derivative of CDF gives the PDF.

### Graph

![Cumulative Distribution Function Graph](images/cdf_graph.svg)

*The CDF curve starts from 0, increases as the value of X increases, and eventually approaches 1. It never decreases.*

## Comparison Between PDF and CDF

| S.N. | Basis | Probability Density Function (PDF) | Cumulative Distribution Function (CDF) |
|---|---|---|---|
| 1. | Meaning | Shows how probability density is distributed over different values. | Shows the total accumulated probability up to a given value. |
| 2. | Formula | $f(x)$ | $F(x)=P(X\leq x)$ |
| 3. | Range | Always non-negative and can be greater than 1. | Always lies between 0 and 1. |
| 4. | Shape | Usually represented by a probability density curve. | Represented by a non-decreasing curve. |
| 5. | Probability | Probability is calculated using the area under the curve. | Probability up to a given value can be read directly from the curve. |
| 6. | Nature | Shows the density of probability at different points. | Shows how probability accumulates as the value increases. |
| 7. | Relationship | The PDF is obtained by differentiating the CDF (where the derivative exists). | The CDF is obtained by integrating the PDF. |

## Conclusion

From this study, I understood that PDF and CDF are closely related and are both used to understand the probability distribution of continuous random variables.

PDF helps us understand how probability is distributed over a range of values, whereas CDF tells us how much probability has accumulated up to a particular value.

For example, if we want to find the probability of a student's height falling between 150 cm and 170 cm, we use PDF to calculate the area between these two values. If we want to find the probability that a student's height is less than or equal to 170 cm, we use CDF.

Therefore, **PDF represents the density of probability, whereas CDF represents the cumulative probability.** The CDF can be obtained by integrating the PDF, making them two closely connected concepts in probability and statistics.

---

<div align="center">

**Submitted by: Purnima Bhattrai**

Roll No. 231329 | BE Computer Engineering | Data Science and Analytics

</div>
