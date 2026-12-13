# Assignment 8: Numericals on P-value, T-value and Chi-Square Test

| **Name** | **Roll No.** | **Program** | **Subject** |
|:---|:---|:---|:---|
| Purnima Bhattrai | 231329 | BE Computer Engineering | Data Science and Analytics |

---

## Introduction

This assignment contains solved numerical problems on hypothesis testing using **p-values**, **t-values** and the **chi-square ($\chi^2$) test**.

All tests use a significance level of $\alpha = 0.05$. The decision rule is:

- **Reject $H_0$** if the p-value $< \alpha$ (equivalently, if the test statistic falls beyond the critical value).
- Otherwise, **fail to reject $H_0$**.

---

## A. P-value Problems (Problems 1 – 3)

### Problem 1: One-Sample t-test

A company claims that its power bank gives a mean backup of **12.0 hours**. Six power banks were tested and gave the following backup times (in hours): **12.1, 11.8, 12.4, 12.6, 12.3, 12.5**. Test at the 5% level whether the mean backup is different from 12.0 hours.

**Hypotheses**

```math
H_0 : \mu = 12.0 \qquad H_1 : \mu \neq 12.0 \;\; (\text{two-tailed})
```

**Step 1: Sample Mean**

```math
\bar{x} = \frac{12.1 + 11.8 + 12.4 + 12.6 + 12.3 + 12.5}{6} = \frac{73.7}{6} = 12.283
```

**Step 2: Sample Standard Deviation**

| $x$ | 12.1 | 11.8 | 12.4 | 12.6 | 12.3 | 12.5 | **Total** |
|---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| $x - \bar{x}$ | −0.183 | −0.483 | 0.117 | 0.317 | 0.017 | 0.217 | **0** |
| $(x - \bar{x})^2$ | 0.0336 | 0.2336 | 0.0136 | 0.1003 | 0.0003 | 0.0469 | **0.4283** |

```math
s = \sqrt{\frac{\sum (x - \bar{x})^2}{n-1}} = \sqrt{\frac{0.4283}{5}} = \sqrt{0.08567} = 0.2927
```

**Step 3: Test Statistic**

```math
t = \frac{\bar{x} - \mu_0}{s/\sqrt{n}} = \frac{12.283 - 12.0}{0.2927/\sqrt{6}} = \frac{0.283}{0.1195} = 2.371, \qquad df = n - 1 = 5
```

**Step 4: P-value**

From the t-distribution with 5 df: $p = 2 \times P(t_5 > 2.371) \approx 0.064$. Critical value $t_{0.025,\,5} = 2.571$.

> **Decision:** $p = 0.064 > 0.05$ (and $2.371 < 2.571$) ⇒ **Fail to reject $H_0$**. There is not enough evidence to say that the mean backup time differs from 12.0 hours.

---

### Problem 2: Two-Sample (Independent) t-test

The marks of students from two sections in a quiz are given below. Test whether the mean marks of the two sections differ at the 5% level (assume equal variances).

- **Section 1:** 22, 25, 27, 24, 26
- **Section 2:** 20, 23, 21, 24, 22

**Hypotheses**

```math
H_0 : \mu_1 = \mu_2 \qquad H_1 : \mu_1 \neq \mu_2
```

**Step 1: Means**

```math
\bar{x}_1 = \frac{124}{5} = 24.8, \qquad \bar{x}_2 = \frac{110}{5} = 22.0
```

**Step 2: Variances**

| Squared deviations | 1 | 2 | 3 | 4 | 5 | **Total** |
|---|:---:|:---:|:---:|:---:|:---:|:---:|
| Section 1: $(x - 24.8)^2$ | 7.84 | 0.04 | 4.84 | 0.64 | 1.44 | **14.8** |
| Section 2: $(x - 22.0)^2$ | 4 | 1 | 1 | 4 | 0 | **10** |

```math
s_1^2 = \frac{14.8}{4} = 3.7, \qquad s_2^2 = \frac{10}{4} = 2.5
```

**Step 3: Pooled Variance**

```math
s_p^2 = \frac{(n_1 - 1)s_1^2 + (n_2 - 1)s_2^2}{n_1 + n_2 - 2} = \frac{14.8 + 10}{8} = \frac{24.8}{8} = 3.1
```

**Step 4: Test Statistic**

```math
t = \frac{\bar{x}_1 - \bar{x}_2}{\sqrt{s_p^2\left(\frac{1}{n_1} + \frac{1}{n_2}\right)}} = \frac{2.8}{\sqrt{3.1 \times 0.4}} = \frac{2.8}{\sqrt{1.24}} = \frac{2.8}{1.1136} = 2.514, \qquad df = 8
```

**Step 5: P-value**

$p = 2 \times P(t_8 > 2.514) \approx 0.036$. Critical value $t_{0.025,\,8} = 2.306$.

> **Decision:** $p = 0.036 < 0.05$ (and $2.514 > 2.306$) ⇒ **Reject $H_0$**. The mean marks of the two sections are significantly different.

---

### Problem 3: One-Proportion z-test

In a survey of **200** students, **116** said they prefer online classes. Test at the 5% level whether the true proportion is different from **0.5**.

**Hypotheses**

```math
H_0 : p = 0.5 \qquad H_1 : p \neq 0.5
```

**Solution**

```math
\hat{p} = \frac{116}{200} = 0.58, \qquad SE = \sqrt{\frac{p_0(1 - p_0)}{n}} = \sqrt{\frac{0.5 \times 0.5}{200}} = 0.03536
```

```math
z = \frac{\hat{p} - p_0}{SE} = \frac{0.58 - 0.5}{0.03536} = \frac{0.08}{0.03536} = 2.263
```

```math
\text{p-value} = 2 \times P(Z > 2.263) = 2 \times 0.0118 = 0.0237
```

> **Decision:** $p = 0.0237 < 0.05$ (and $\lvert z \rvert = 2.263 > 1.96$) ⇒ **Reject $H_0$**. The proportion of students who prefer online classes is significantly different from 50%.

---

## B. T-value Problems (Problems 4 – 5)

### Problem 4: One-Sample t-value

A sample of $n = 16$ smartphone users has a mean daily screen time of $\bar{x} = 53$ minutes on a particular app, with standard deviation $s = 8$. Calculate the t-value for testing $H_0 : \mu = 48$.

**Solution**

```math
t = \frac{\bar{x} - \mu_0}{s/\sqrt{n}} = \frac{53 - 48}{8/\sqrt{16}} = \frac{5}{8/4} = \frac{5}{2} = 2.5, \qquad df = 15
```

> **Result:** $t = 2.5$. Since $t = 2.5 > t_{0.025,\,15} = 2.131$ (p $\approx 0.025$), we **reject $H_0$** at the 5% level (two-tailed).

---

### Problem 5: Two-Sample t-value (Pooled)

- **Sample 1:** $n_1 = 8$, $\bar{x}_1 = 72$, $s_1 = 6$
- **Sample 2:** $n_2 = 10$, $\bar{x}_2 = 66$, $s_2 = 7$

Calculate the t-value and test at the 5% level.

**Step 1: Pooled Variance**

```math
s_p^2 = \frac{(n_1 - 1)s_1^2 + (n_2 - 1)s_2^2}{n_1 + n_2 - 2} = \frac{7(36) + 9(49)}{16} = \frac{252 + 441}{16} = \frac{693}{16} = 43.3125
```

**Step 2: Test Statistic**

```math
t = \frac{\bar{x}_1 - \bar{x}_2}{\sqrt{s_p^2\left(\frac{1}{n_1} + \frac{1}{n_2}\right)}} = \frac{72 - 66}{\sqrt{43.3125\left(\frac{1}{8} + \frac{1}{10}\right)}} = \frac{6}{\sqrt{9.7453}} = \frac{6}{3.1217} = 1.922
```

```math
df = n_1 + n_2 - 2 = 16
```

> **Result:** $t = 1.922$. Since $t = 1.922 < t_{0.025,\,16} = 2.120$ (p $\approx 0.073$), we **fail to reject $H_0$**. The difference between the two means is not significant at the 5% level.

---

## C. Chi-Square ($\chi^2$) Problems (Problems 6 – 8)

Formula used in all three problems:

```math
\chi^2 = \sum \frac{(O - E)^2}{E}
```

### Problem 6: Goodness of Fit – Fair Die

A die is rolled **120** times with the results shown below. Test whether the die is fair.

If the die is fair, each face is expected $E = 120/6 = 20$ times.

| Face | 1 | 2 | 3 | 4 | 5 | 6 | **Total** |
|---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| Observed $O$ | 18 | 22 | 25 | 15 | 19 | 21 | 120 |
| Expected $E$ | 20 | 20 | 20 | 20 | 20 | 20 | 120 |
| $(O - E)^2/E$ | 0.20 | 0.20 | 1.25 | 1.25 | 0.05 | 0.05 | **3.00** |

```math
\chi^2 = 0.20 + 0.20 + 1.25 + 1.25 + 0.05 + 0.05 = 3.00, \qquad df = 6 - 1 = 5
```

> **Decision:** $\chi^2 = 3.00 < \chi^2_{0.05,\,5} = 11.07$ (p $\approx 0.700$) ⇒ **Fail to reject $H_0$**. The die can be considered fair.

---

### Problem 7: Test of Independence – 2 × 2 Table

A survey of 100 students recorded their gender and their preferred mode of class. Test whether gender and class preference are independent.

| | Online | Offline | **Row Total** |
|---|:---:|:---:|:---:|
| Male | 35 | 15 | 50 |
| Female | 20 | 30 | 50 |
| **Column Total** | 55 | 45 | 100 |

**Step 1: Expected Frequencies**

```math
E = \frac{\text{Row total} \times \text{Column total}}{n}
```

```math
E_{\text{Male, Online}} = \frac{50 \times 55}{100} = 27.5, \qquad E_{\text{Male, Offline}} = \frac{50 \times 45}{100} = 22.5
```

Similarly, $E_{\text{Female, Online}} = 27.5$ and $E_{\text{Female, Offline}} = 22.5$.

**Step 2: Chi-Square Statistic**

| Cell | $O$ | $E$ | $(O - E)^2/E$ |
|---|:---:|:---:|:---:|
| Male, Online | 35 | 27.5 | 2.0455 |
| Male, Offline | 15 | 22.5 | 2.5000 |
| Female, Online | 20 | 27.5 | 2.0455 |
| Female, Offline | 30 | 22.5 | 2.5000 |
| **$\chi^2$** | | | **9.0910** |

```math
df = (r - 1)(c - 1) = (2 - 1)(2 - 1) = 1
```

> **Decision:** $\chi^2 = 9.09 > \chi^2_{0.05,\,1} = 3.841$ (p $\approx 0.0026$) ⇒ **Reject $H_0$**. Gender and class preference are **not** independent: male students lean towards online classes, female students towards offline classes.

---

### Problem 8: Goodness of Fit – Mendel's 1 : 2 : 1 Ratio

In a genetics experiment on a monohybrid cross, the offspring were classified into three genotypes with observed counts **48, 110, 42** ($n = 200$). Test whether the data follow the theoretical ratio **1 : 2 : 1**.

**Step 1: Expected Frequencies**

```math
E_1 = \frac{1}{4}(200) = 50, \qquad E_2 = \frac{2}{4}(200) = 100, \qquad E_3 = \frac{1}{4}(200) = 50
```

**Step 2: Chi-Square Statistic**

| Genotype | AA | Aa | aa | **Total** |
|---|:---:|:---:|:---:|:---:|
| Observed $O$ | 48 | 110 | 42 | 200 |
| Expected $E$ | 50 | 100 | 50 | 200 |
| $(O - E)^2/E$ | 0.08 | 1.00 | 1.28 | **2.36** |

```math
\chi^2 = 0.08 + 1.00 + 1.28 = 2.36, \qquad df = 3 - 1 = 2
```

> **Decision:** $\chi^2 = 2.36 < \chi^2_{0.05,\,2} = 5.991$ (p $\approx 0.307$) ⇒ **Fail to reject $H_0$**. The data fit the 1 : 2 : 1 ratio.

---

## Key Takeaways

### P-value

- It is the probability of getting a result at least as extreme as the observed one, **assuming $H_0$ is true**.
- A small p-value ($< \alpha$) means strong evidence against $H_0$.
- It does **not** give the probability that $H_0$ is true.

### T-value

- It measures how many standard errors the sample mean is away from the hypothesised mean.
- It is used when the population standard deviation $\sigma$ is unknown and samples are small.
- The larger the absolute value of $t$, the stronger the evidence against $H_0$.

### Chi-square ($\chi^2$)

- It compares observed and expected frequencies of categorical data.
- It is used for goodness-of-fit tests and tests of independence.
- It is always $\geq 0$; a larger value means a bigger mismatch between observed and expected.

### Summary of Formulas

| Test | Statistic | Degrees of Freedom | Used For |
|---|:---:|:---:|---|
| One-sample t | $t = \dfrac{\bar{x} - \mu_0}{s/\sqrt{n}}$ | $n - 1$ | Mean vs a fixed value |
| Two-sample t (pooled) | $t = \dfrac{\bar{x}_1 - \bar{x}_2}{s_p\sqrt{1/n_1 + 1/n_2}}$ | $n_1 + n_2 - 2$ | Comparing two means |
| One-proportion z | $z = \dfrac{\hat{p} - p_0}{\sqrt{p_0(1 - p_0)/n}}$ | — | Proportion vs a fixed value |
| Chi-square | $\chi^2 = \sum \dfrac{(O - E)^2}{E}$ | $k - 1$ or $(r-1)(c-1)$ | Categorical frequencies |

### Summary of My Results

| Problem | Test | Statistic | p-value | Decision |
|:---:|---|:---:|:---:|---|
| 1 | One-sample t | $t = 2.371$ | 0.064 | Fail to reject $H_0$ |
| 2 | Two-sample t | $t = 2.514$ | 0.036 | Reject $H_0$ |
| 3 | One-proportion z | $z = 2.263$ | 0.024 | Reject $H_0$ |
| 4 | One-sample t-value | $t = 2.500$ | 0.025 | Reject $H_0$ |
| 5 | Two-sample t-value | $t = 1.922$ | 0.073 | Fail to reject $H_0$ |
| 6 | $\chi^2$ goodness of fit | $\chi^2 = 3.00$ | 0.700 | Fail to reject $H_0$ |
| 7 | $\chi^2$ independence | $\chi^2 = 9.09$ | 0.003 | Reject $H_0$ |
| 8 | $\chi^2$ goodness of fit | $\chi^2 = 2.36$ | 0.307 | Fail to reject $H_0$ |

---

<div align="center">

**Submitted by: Purnima Bhattrai**

Roll No. 231329 | BE Computer Engineering | Data Science and Analytics

</div>
