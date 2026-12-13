# Assignment 10: Numerical on Multivariate Linear Regression

| **Name** | **Roll No.** | **Program** | **Subject** |
|:---|:---|:---|:---|
| Purnima Bhattrai | 231329 | BE Computer Engineering | Data Science and Analytics |

---

## Introduction

A **multivariate (multiple) linear regression** model predicts a response $Y$ using several predictors $X_1, X_2, \ldots, X_p$:

```math
Y = \beta_0 + \beta_1 X_1 + \beta_2 X_2 + \cdots + \beta_p X_p + \varepsilon
```

In matrix form the model is written as $Y = X\beta + \varepsilon$, and the least squares coefficients are found using the **normal equation**:

```math
\hat{\beta} = (X^{T}X)^{-1}X^{T}Y
```

In this assignment I fit a model with two predictors using this matrix method.

---

## Problem: Predicting Weekly Sales

A small shop recorded its weekly advertising spend ($X_1$, in thousand Rs.), the number of salespersons on duty ($X_2$) and the weekly sales ($Y$, in thousand Rs.) for 5 weeks. Fit the model $Y = \beta_0 + \beta_1 X_1 + \beta_2 X_2$, compute $R^2$ and adjusted $R^2$, and interpret the result.

| Week | 1 | 2 | 3 | 4 | 5 |
|---|:---:|:---:|:---:|:---:|:---:|
| Advertising ($X_1$) | 1 | 2 | 3 | 4 | 5 |
| Salespersons ($X_2$) | 2 | 1 | 3 | 2 | 4 |
| Sales ($Y$) | 12 | 15 | 22 | 23 | 30 |

### Step 1: Matrix Setup

We add a column of 1s to $X$ for the intercept $\beta_0$ ($n = 5$ observations, $p = 2$ predictors):

```math
X = \begin{bmatrix} 1 & 1 & 2 \\ 1 & 2 & 1 \\ 1 & 3 & 3 \\ 1 & 4 & 2 \\ 1 & 5 & 4 \end{bmatrix}, \qquad
Y = \begin{bmatrix} 12 \\ 15 \\ 22 \\ 23 \\ 30 \end{bmatrix}, \qquad
\beta = \begin{bmatrix} \beta_0 \\ \beta_1 \\ \beta_2 \end{bmatrix}
```

### Step 2: Required Sums

| $X_1$ | $X_2$ | $Y$ | $X_1^2$ | $X_2^2$ | $X_1X_2$ | $X_1Y$ | $X_2Y$ |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| 1 | 2 | 12 | 1 | 4 | 2 | 12 | 24 |
| 2 | 1 | 15 | 4 | 1 | 2 | 30 | 15 |
| 3 | 3 | 22 | 9 | 9 | 9 | 66 | 66 |
| 4 | 2 | 23 | 16 | 4 | 8 | 92 | 46 |
| 5 | 4 | 30 | 25 | 16 | 20 | 150 | 120 |
| **15** | **12** | **102** | **55** | **34** | **41** | **350** | **271** |

### Step 3: Compute $X^TX$ and $X^TY$

```math
X^{T}X = \begin{bmatrix} n & \sum X_1 & \sum X_2 \\ \sum X_1 & \sum X_1^2 & \sum X_1X_2 \\ \sum X_2 & \sum X_1X_2 & \sum X_2^2 \end{bmatrix}
= \begin{bmatrix} 5 & 15 & 12 \\ 15 & 55 & 41 \\ 12 & 41 & 34 \end{bmatrix}
```

```math
X^{T}Y = \begin{bmatrix} \sum Y \\ \sum X_1Y \\ \sum X_2Y \end{bmatrix}
= \begin{bmatrix} 102 \\ 350 \\ 271 \end{bmatrix}
```

### Step 4: Inverse of $X^TX$

**Determinant** (expanding along the first row):

```math
\lvert X^{T}X \rvert = 5(55 \cdot 34 - 41^2) - 15(15 \cdot 34 - 41 \cdot 12) + 12(15 \cdot 41 - 55 \cdot 12)
```

```math
= 5(1870 - 1681) - 15(510 - 492) + 12(615 - 660)
```

```math
= 5(189) - 15(18) + 12(-45) = 945 - 270 - 540 = 135
```

**Cofactors:**

```math
C_{11} = 55 \cdot 34 - 41^2 = 189, \qquad C_{12} = -(15 \cdot 34 - 41 \cdot 12) = -18, \qquad C_{13} = 15 \cdot 41 - 55 \cdot 12 = -45
```

```math
C_{22} = 5 \cdot 34 - 12^2 = 26, \qquad C_{23} = -(5 \cdot 41 - 15 \cdot 12) = -25, \qquad C_{33} = 5 \cdot 55 - 15^2 = 50
```

Since $X^TX$ is symmetric, its adjugate (transpose of the cofactor matrix) is also symmetric:

```math
\operatorname{adj}(X^{T}X) = \begin{bmatrix} 189 & -18 & -45 \\ -18 & 26 & -25 \\ -45 & -25 & 50 \end{bmatrix}, \qquad
(X^{T}X)^{-1} = \frac{1}{135}\begin{bmatrix} 189 & -18 & -45 \\ -18 & 26 & -25 \\ -45 & -25 & 50 \end{bmatrix}
```

### Step 5: Coefficients $\hat{\beta} = (X^TX)^{-1}X^TY$

```math
\hat{\beta} = \frac{1}{135}\begin{bmatrix} 189(102) - 18(350) - 45(271) \\ -18(102) + 26(350) - 25(271) \\ -45(102) - 25(350) + 50(271) \end{bmatrix}
= \frac{1}{135}\begin{bmatrix} 19278 - 6300 - 12195 \\ -1836 + 9100 - 6775 \\ -4590 - 8750 + 13550 \end{bmatrix}
```

```math
\hat{\beta} = \frac{1}{135}\begin{bmatrix} 783 \\ 489 \\ 210 \end{bmatrix}
= \begin{bmatrix} 5.800 \\ 3.622 \\ 1.556 \end{bmatrix}
```

> **Fitted model:** $\hat{Y} = 5.800 + 3.622\,X_1 + 1.556\,X_2$

### Step 6: Predictions and Residuals

```math
\bar{Y} = \frac{102}{5} = 20.4
```

| Week | $Y$ | $\hat{Y}$ | $e = Y - \hat{Y}$ | $e^2$ | $(Y - \bar{Y})^2$ |
|:---:|:---:|:---:|:---:|:---:|:---:|
| 1 | 12 | 12.533 | −0.533 | 0.284 | 70.56 |
| 2 | 15 | 14.600 | 0.400 | 0.160 | 29.16 |
| 3 | 22 | 21.333 | 0.667 | 0.444 | 2.56 |
| 4 | 23 | 23.400 | −0.400 | 0.160 | 6.76 |
| 5 | 30 | 30.133 | −0.133 | 0.018 | 92.16 |
| **Total** | **102** | **102** | **0** | **1.067** | **201.20** |

### Step 7: Sums of Squares

```math
SST = \sum (Y - \bar{Y})^2 = 201.2, \qquad SSE = \sum (Y - \hat{Y})^2 = 1.067, \qquad SSR = SST - SSE = 200.133
```

### Step 8: $R^2$ and Adjusted $R^2$

```math
R^2 = 1 - \frac{SSE}{SST} = 1 - \frac{1.067}{201.2} = 1 - 0.0053 = 0.9947
```

```math
R^2_{adj} = 1 - (1 - R^2)\frac{n - 1}{n - p - 1} = 1 - (0.0053)\frac{4}{2} = 1 - 0.0106 = 0.9894
```

> **Result:** The model explains about **99.5%** of the variation in weekly sales (adjusted $R^2 \approx 98.9\%$), so it fits the data extremely well.

### Interpretation

1. $\beta_0 = 5.800$: the predicted sales (Rs. 5,800) when $X_1 = X_2 = 0$. This is only a baseline value, since a week with no advertising and no salespersons is not realistic.
2. $\beta_1 = 3.622$: each extra Rs. 1 thousand spent on advertising increases the predicted weekly sales by about **Rs. 3.62 thousand**, keeping the number of salespersons fixed.
3. $\beta_2 = 1.556$: each extra salesperson on duty increases the predicted weekly sales by about **Rs. 1.56 thousand**, keeping advertising fixed.
4. Both coefficients are positive, which matches common sense: more advertising and more staff both lead to higher sales. Advertising has the stronger effect per unit.
5. **Example prediction:** for a week with Rs. 6 thousand of advertising and 3 salespersons:

```math
\hat{Y} = 5.800 + 3.622(6) + 1.556(3) = 5.800 + 21.733 + 4.667 = 32.2
```

So the expected sales are about **Rs. 32.2 thousand**.

---

## Key Formulas

| Model | Sums of Squares | Goodness of Fit |
|---|---|---|
| $Y = X\beta + \varepsilon$ | $SST = \sum (Y - \bar{Y})^2$ | $R^2 = 1 - SSE/SST$ |
| $\hat{\beta} = (X^TX)^{-1}X^TY$ | $SSE = \sum (Y - \hat{Y})^2$ | $R^2_{adj} = 1 - (1 - R^2)\dfrac{n-1}{n-p-1}$ |
| $\hat{Y} = X\hat{\beta}$ | $SSR = SST - SSE$ | |

## Conclusion

Using the normal equation $\hat{\beta} = (X^TX)^{-1}X^TY$, the fitted model is $\hat{Y} = 5.800 + 3.622X_1 + 1.556X_2$. With $R^2 = 0.9947$ and adjusted $R^2 = 0.9894$, advertising spend and the number of salespersons together explain almost all of the variation in weekly sales.

---

<div align="center">

**Submitted by: Purnima Bhattrai**

Roll No. 231329 | BE Computer Engineering | Data Science and Analytics

</div>
