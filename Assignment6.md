# Assignment 6: Point Biserial Correlation with a Numerical Example

| **Name** | **Roll No.** | **Program** | **Subject** |
|:---|:---|:---|:---|
| Purnima Bhattrai | 231329 | BE Computer Engineering | Data Science and Analytics |

---

## Introduction

In data analysis we often want to know whether a numeric quantity (such as marks or salary) is related to a variable that has only two categories (such as Yes/No). Pearson's correlation needs two numeric variables, so for this situation we use **Point Biserial Correlation**.

- It measures the **strength** and **direction** of the relationship between a **continuous** variable and a **dichotomous** (two-category) variable.
- It is actually Pearson's correlation in disguise: the two categories are simply coded as **1** and **0**.
- Its value always lies between **−1** and **+1**.

## 1. What is Point Biserial Correlation?

Point Biserial Correlation, written as $r_{pb}$, tells us whether the values of the continuous variable are generally **higher in one group than in the other**.

### Variables Involved

| Variable | Type | Examples |
|---|---|---|
| $X$ | Dichotomous (two categories coded 1 and 0) | Yes/No, Pass/Fail, Male/Female, Employed/Unemployed |
| $Y$ | Continuous (measured on a scale) | Test score, weight, income, sleeping hours |

### Practical Examples

1. Whether a student attended extra coaching (Yes/No) and their test score.
2. Whether a customer has a membership card (Yes/No) and the amount they spend.
3. Whether a patient takes a medicine (Yes/No) and their blood pressure.
4. Whether a phone user is a gamer (Yes/No) and their daily screen time.

> **Main idea:** If the mean of one group is far away from the mean of the other group, $r_{pb}$ is large. If the two group means are almost equal, $r_{pb}$ is close to 0.

## 2. Assumptions

1. One variable is continuous and the other is a **natural** dichotomy (it really has only two categories).
2. Within each group, the continuous variable is roughly normally distributed.
3. The variances of the two groups are approximately equal.
4. The continuous variable has no extreme outliers.
5. Each observation is independent of the others.

## 3. Formula

```math
r_{pb} = \frac{M_1 - M_0}{S_y}\sqrt{p\,q}
```

Where:

| Symbol | Meaning |
|---|---|
| $M_1$ | Mean of $Y$ for the group coded 1 |
| $M_0$ | Mean of $Y$ for the group coded 0 |
| $S_y$ | Population standard deviation of all $Y$ values |
| $p$ | Proportion of observations in group 1, $p = n_1/n$ |
| $q$ | Proportion of observations in group 0, $q = n_0/n$ |
| $n_1, n_0, n$ | Size of group 1, size of group 0, total size |

Since there are only two groups:

```math
p + q = 1
```

The standard deviation used in the formula is:

```math
S_y = \sqrt{\frac{\sum (Y - \bar{Y})^2}{n}}
```

### Alternative Form (using sample standard deviation)

If we use the sample standard deviation $s_y$ (divide by $n-1$), the formula becomes:

```math
r_{pb} = \frac{M_1 - M_0}{s_y}\sqrt{\frac{n_1\,n_0}{n\,(n-1)}}
```

Both forms always produce the same value of $r_{pb}$.

## 4. Steps to Calculate

1. Code one category as **1** and the other as **0**.
2. Find the mean of $Y$ for each group: $M_1$ and $M_0$.
3. Find the proportions $p$ and $q$.
4. Find the standard deviation $S_y$ of all the $Y$ values together.
5. Put the values into the formula.
6. Interpret the sign and the size of the result.

## 5. Numerical Example

**Question:** Ten students took a statistics test (out of 50). Six of them attended extra coaching classes and four did not. Find the point biserial correlation between coaching attendance and test score.

| Student | Coaching | Code ($X$) | Score ($Y$) |
|:---:|:---:|:---:|:---:|
| 1 | Attended | 1 | 42 |
| 2 | Attended | 1 | 38 |
| 3 | Attended | 1 | 45 |
| 4 | Attended | 1 | 40 |
| 5 | Attended | 1 | 36 |
| 6 | Attended | 1 | 39 |
| 7 | Not Attended | 0 | 30 |
| 8 | Not Attended | 0 | 34 |
| 9 | Not Attended | 0 | 28 |
| 10 | Not Attended | 0 | 32 |

Here the two groups have **unequal sizes** ($n_1 = 6$, $n_0 = 4$), which shows that the method works even when the groups are not balanced.

### Step 1: Group Means

Mean score of students who attended coaching (group 1):

```math
M_1 = \frac{42 + 38 + 45 + 40 + 36 + 39}{6} = \frac{240}{6} = 40
```

Mean score of students who did not attend (group 0):

```math
M_0 = \frac{30 + 34 + 28 + 32}{4} = \frac{124}{4} = 31
```

### Step 2: Proportions $p$ and $q$

```math
p = \frac{n_1}{n} = \frac{6}{10} = 0.6, \qquad q = \frac{n_0}{n} = \frac{4}{10} = 0.4
```

```math
\sqrt{p\,q} = \sqrt{0.6 \times 0.4} = \sqrt{0.24} = 0.4899
```

### Step 3: Standard Deviation of All Scores

Overall mean:

```math
\bar{Y} = \frac{240 + 124}{10} = \frac{364}{10} = 36.4
```

| Score ($Y$) | $Y - \bar{Y}$ | $(Y - \bar{Y})^2$ |
|:---:|:---:|:---:|
| 42 | 5.6 | 31.36 |
| 38 | 1.6 | 2.56 |
| 45 | 8.6 | 73.96 |
| 40 | 3.6 | 12.96 |
| 36 | −0.4 | 0.16 |
| 39 | 2.6 | 6.76 |
| 30 | −6.4 | 40.96 |
| 34 | −2.4 | 5.76 |
| 28 | −8.4 | 70.56 |
| 32 | −4.4 | 19.36 |
| **Total** | **0** | **264.40** |

```math
S_y = \sqrt{\frac{\sum (Y - \bar{Y})^2}{n}} = \sqrt{\frac{264.4}{10}} = \sqrt{26.44} = 5.142
```

### Step 4: Apply the Formula

```math
r_{pb} = \frac{M_1 - M_0}{S_y}\sqrt{p\,q} = \frac{40 - 31}{5.142} \times 0.4899
```

```math
r_{pb} = 1.7503 \times 0.4899 = 0.8575
```

> **Final Answer:** $r_{pb} \approx +0.857$

### Step 5: Verification Using the Alternative Form

Sample standard deviation:

```math
s_y = \sqrt{\frac{264.4}{9}} = \sqrt{29.378} = 5.420
```

```math
r_{pb} = \frac{9}{5.420}\sqrt{\frac{6 \times 4}{10 \times 9}} = 1.6605 \times \sqrt{0.2667} = 1.6605 \times 0.5164 = 0.8575
```

Both forms give $r_{pb} = 0.8575$, so the calculation is correct.

## 6. Interpretation

### Sign of $r_{pb}$

| Value | Meaning |
|---|---|
| Positive $r_{pb}$ | Group coded 1 has the higher mean |
| Negative $r_{pb}$ | Group coded 1 has the lower mean |
| $r_{pb} = 0$ | Both groups have the same mean |

> **Note:** The sign only depends on which group we call "1". If we swap the codes, the sign changes but the strength stays the same.

### Strength of $r_{pb}$

| Absolute value of $r_{pb}$ | Strength |
|:---:|:---:|
| 0.00 – 0.09 | Negligible |
| 0.10 – 0.29 | Weak |
| 0.30 – 0.49 | Moderate |
| 0.50 – 1.00 | Strong |

### What Our Result Means

- $r_{pb} = +0.857$ is a **strong positive** relationship between attending coaching and the test score.
- Students who attended coaching scored **40** on average, while those who did not scored **31**.
- Coefficient of determination:

```math
r_{pb}^2 = (0.8575)^2 = 0.735
```

So about **73.5%** of the variation in test scores is explained by whether the student attended coaching.

## 7. Testing the Significance

To check whether this correlation could have happened just by chance, we use a t-test:

```math
t = \frac{r_{pb}\sqrt{n-2}}{\sqrt{1 - r_{pb}^2}}, \qquad df = n - 2
```

For our example:

```math
t = \frac{0.8575\sqrt{10-2}}{\sqrt{1 - 0.7352}} = \frac{0.8575 \times 2.8284}{0.5146} = \frac{2.4253}{0.5146} = 4.713
```

- Degrees of freedom $= 10 - 2 = 8$
- Critical value at the 5% level (two-tailed): $t_{0.025,\,8} = 2.306$
- Since $4.713 > 2.306$ (p-value $\approx 0.0015$), the correlation is **statistically significant**.

> This t value is exactly the same as the one from an independent two-sample t-test comparing the two group means. So the point biserial correlation and the two-sample t-test always lead to the same conclusion.

## 8. Comparison with Other Correlation Coefficients

| Correlation | Variable 1 | Variable 2 |
|---|---|---|
| Pearson ($r$) | Continuous | Continuous |
| Point Biserial ($r_{pb}$) | Continuous | Naturally dichotomous (e.g. Yes/No) |
| Biserial ($r_b$) | Continuous | Artificially dichotomous (e.g. Pass/Fail created from marks) |
| Phi ($\phi$) | Dichotomous | Dichotomous |

## 9. Advantages and Limitations

### Advantages

1. Easy to compute and easy to understand.
2. Shows both the direction and the strength of the relationship.
3. Works directly with two-category data without any extra transformation.
4. Since it is a form of Pearson's correlation, the usual significance tests can be used.

### Limitations

1. Works only when the categorical variable has exactly two categories.
2. Outliers in the continuous variable can change the result a lot.
3. Assumes normality and equal variances within the groups.
4. Shows association only, not cause and effect.
5. When the group sizes are very unequal, the maximum possible value of $r_{pb}$ becomes smaller.

## Conclusion

Point Biserial Correlation is a simple way to measure how a continuous variable is related to a two-category variable. It compares the two group means and converts their difference into a value between −1 and +1:

- **+1:** perfect positive relationship
- **0:** no linear relationship
- **−1:** perfect negative relationship

In my example, $r_{pb} = +0.857$ shows that attending extra coaching is strongly associated with higher test scores, and the t-test ($t = 4.713 > 2.306$) confirms that this relationship is statistically significant.

---

<div align="center">

**Submitted by: Purnima Bhattrai**

Roll No. 231329 | BE Computer Engineering | Data Science and Analytics

</div>
