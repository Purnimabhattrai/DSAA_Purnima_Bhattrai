# Assignment 9: Linear Regression

| **Name** | **Roll No.** | **Program** | **Subject** |
|:---|:---|:---|:---|
| Purnima Bhattrai | 231329 | BE Computer Engineering | Data Science and Analytics |

---

## 1. Definition

**Linear Regression** is a statistical technique (and one of the simplest supervised machine learning algorithms) that models the relationship between a **dependent variable** ($y$) and one or more **independent variables** ($x$) by fitting a **straight line** through the data. It is used to **predict continuous values**.

**Example:** Predicting the monthly sales of a shop from the amount it spends on advertising.

## 2. Types of Linear Regression

### (a) Simple Linear Regression

Uses only **one** independent variable.

```math
\hat{y} = b_0 + b_1 x
```

### (b) Multiple Linear Regression

Uses **two or more** independent variables.

```math
\hat{y} = b_0 + b_1 x_1 + b_2 x_2 + \cdots + b_k x_k
```

| Symbol | Meaning |
|---|---|
| $\hat{y}$ | Predicted value of the dependent variable |
| $x$ | Independent (predictor) variable |
| $b_0$ | Intercept: the value of $\hat{y}$ when $x = 0$ |
| $b_1$ | Slope (regression coefficient): change in $\hat{y}$ for a one-unit increase in $x$ |
| $e = y - \hat{y}$ | Residual (error) |

## 3. Least Squares Method

Out of all possible straight lines, the **best-fit line** is the one that makes the **sum of squared errors (SSE)** between the actual and predicted values as small as possible:

```math
SSE = \sum_{i=1}^{n} (y_i - \hat{y}_i)^2
```

Minimising SSE gives the following formulas for the slope and the intercept:

```math
b_1 = \frac{\sum (x - \bar{x})(y - \bar{y})}{\sum (x - \bar{x})^2} = \frac{n\sum xy - \sum x \sum y}{n\sum x^2 - \left(\sum x\right)^2}
```

```math
b_0 = \bar{y} - b_1 \bar{x}
```

> The regression line always passes through the mean point $(\bar{x}, \bar{y})$.

## 4. Goodness of Fit ($R^2$)

The **coefficient of determination** tells us what fraction of the variation in $y$ is explained by the regression line:

```math
R^2 = 1 - \frac{SSE}{SST}, \qquad SST = \sum (y - \bar{y})^2
```

- $R^2$ lies between 0 and 1.
- $R^2 = 1$ means a perfect fit, and $R^2 = 0$ means the line explains nothing.
- In simple linear regression, $R^2 = r^2$, the square of Pearson's correlation coefficient.

## 5. Numerical Example

**Question:** The table shows the monthly advertising expenditure (in thousand Rs.) and the monthly sales (in lakh Rs.) of a shop for five months. Fit a regression line of $y$ on $x$, predict the sales when Rs. 12 thousand is spent on advertising, and find $R^2$.

| Advertising Expense ($x$) | 2 | 4 | 6 | 8 | 10 |
|---|:---:|:---:|:---:|:---:|:---:|
| **Sales ($y$)** | **3** | **7** | **5** | **10** | **10** |

### Step 1: Means

```math
\bar{x} = \frac{2 + 4 + 6 + 8 + 10}{5} = \frac{30}{5} = 6, \qquad \bar{y} = \frac{3 + 7 + 5 + 10 + 10}{5} = \frac{35}{5} = 7
```

### Step 2: Calculation Table

| $x$ | $y$ | $x - \bar{x}$ | $y - \bar{y}$ | $(x - \bar{x})(y - \bar{y})$ | $(x - \bar{x})^2$ |
|:---:|:---:|:---:|:---:|:---:|:---:|
| 2 | 3 | −4 | −4 | 16 | 16 |
| 4 | 7 | −2 | 0 | 0 | 4 |
| 6 | 5 | 0 | −2 | 0 | 0 |
| 8 | 10 | 2 | 3 | 6 | 4 |
| 10 | 10 | 4 | 3 | 12 | 16 |
| **Total** | | | | **34** | **40** |

### Step 3: Slope and Intercept

```math
b_1 = \frac{\sum (x - \bar{x})(y - \bar{y})}{\sum (x - \bar{x})^2} = \frac{34}{40} = 0.85
```

```math
b_0 = \bar{y} - b_1 \bar{x} = 7 - 0.85 \times 6 = 7 - 5.1 = 1.9
```

**Check using the shortcut formula** ($\sum x = 30$, $\sum y = 35$, $\sum xy = 244$, $\sum x^2 = 220$):

```math
b_1 = \frac{5(244) - (30)(35)}{5(220) - (30)^2} = \frac{1220 - 1050}{1100 - 900} = \frac{170}{200} = 0.85 \quad \checkmark
```

### Step 4: Regression Equation

```math
\hat{y} = 1.9 + 0.85x
```

**Interpretation:** For every extra Rs. 1 thousand spent on advertising, the predicted sales increase by **0.85 lakh** (Rs. 85,000).

### Step 5: Prediction for $x = 12$

```math
\hat{y} = 1.9 + 0.85(12) = 1.9 + 10.2 = 12.1
```

So the expected sales are about **Rs. 12.1 lakh** when Rs. 12 thousand is spent on advertising.

### Step 6: Coefficient of Determination

| $x$ | $y$ | $\hat{y} = 1.9 + 0.85x$ | $(y - \hat{y})^2$ | $(y - \bar{y})^2$ |
|:---:|:---:|:---:|:---:|:---:|
| 2 | 3 | 3.6 | 0.36 | 16 |
| 4 | 7 | 5.3 | 2.89 | 0 |
| 6 | 5 | 7.0 | 4.00 | 4 |
| 8 | 10 | 8.7 | 1.69 | 9 |
| 10 | 10 | 10.4 | 0.16 | 9 |
| **Total** | | | **SSE = 9.10** | **SST = 38** |

```math
R^2 = 1 - \frac{SSE}{SST} = 1 - \frac{9.1}{38} = 1 - 0.2395 = 0.7605
```

```math
r = \sqrt{R^2} = \sqrt{0.7605} \approx 0.872
```

> **Answer:** The fitted line is $\hat{y} = 1.9 + 0.85x$. The predicted sales for Rs. 12 thousand of advertising are **12.1 lakh**, and $R^2 = 0.7605$, so about **76%** of the variation in sales is explained by advertising expenditure (correlation $r \approx 0.872$).

## 6. Assumptions

1. **Linearity:** The relationship between $x$ and $y$ is linear.
2. **Independence:** The observations are independent of each other.
3. **Homoscedasticity:** The residuals have constant variance at all values of $x$.
4. **Normality:** The residuals are approximately normally distributed.
5. **No multicollinearity:** In multiple regression, the independent variables should not be highly correlated with each other.

## 7. Applications

- **Business:** forecasting sales from advertising or price.
- **Education:** predicting marks from study hours or attendance.
- **Real estate:** estimating house prices from area.
- **Engineering:** modelling the relationship between load and deformation.

## Conclusion

Linear Regression finds the straight line $\hat{y} = b_0 + b_1 x$ that minimises the sum of squared errors. The slope and intercept are calculated using the least squares method, and $R^2$ tells us how well the line fits the data. In my example, the fitted line is $\hat{y} = 1.9 + 0.85x$ with $R^2 = 0.7605$, which shows a strong positive linear relationship between advertising expenditure and sales.

---

<div align="center">

**Submitted by: Purnima Bhattrai**

Roll No. 231329 | BE Computer Engineering | Data Science and Analytics

</div>
