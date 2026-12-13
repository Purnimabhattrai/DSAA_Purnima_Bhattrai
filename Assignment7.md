# Assignment 7: Analysis of Variance (ANOVA)

| **Name** | **Roll No.** | **Program** | **Subject** |
|:---|:---|:---|:---|
| Purnima Bhattrai | 231329 | BE Computer Engineering | Data Science and Analytics |

---

## Introduction

**ANOVA (Analysis of Variance)** is a statistical method used to check whether the means of **three or more groups** are equal or not.

- It tells us whether the differences we see between group means are **real** or just due to **random chance**.
- Even though its goal is to compare means, it does this by studying **variances**: it compares the variation **between** the groups with the variation **within** the groups.

**Example:** Checking whether three different teaching methods (lecture, online videos and group study) lead to different average scores.

## 1. Why Not Use Many t-tests?

A t-test can compare only two means at a time. Every t-test carries a 5% risk of a **Type I error** (rejecting a true $H_0$). If we run several t-tests, these risks add up.

For 3 groups we need 3 t-tests:

```math
P(\text{at least one false result}) = 1 - (0.95)^3 = 1 - 0.857 = 0.143
```

For 4 groups we need 6 t-tests:

```math
P(\text{at least one false result}) = 1 - (0.95)^6 = 1 - 0.735 = 0.265
```

So with just four groups the chance of a wrong conclusion jumps from 5% to about 26.5%. ANOVA solves this by testing **all the groups together in one test**, keeping the error rate at 5%.

## 2. Important Terms

| Term | Meaning |
|---|---|
| Factor | The independent variable that divides the data into groups (e.g. Teaching method) |
| Levels | The different categories of the factor (e.g. Lecture, Online, Group study) |
| Dependent variable | The continuous quantity being measured (e.g. Score) |
| Grand mean ($\bar{x}$) | The mean of all observations taken together |
| Sum of Squares (SS) | Sum of squared deviations; measures the amount of variation |
| Degrees of freedom (df) | Number of values that are free to vary |
| Mean Square (MS) | Sum of squares divided by its degrees of freedom, $MS = SS/df$ |
| F-ratio | Mean square between groups divided by mean square within groups |

## 3. Hypotheses

```math
H_0 : \mu_1 = \mu_2 = \mu_3 = \cdots = \mu_k
```

```math
H_1 : \text{At least one group mean is different}
```

- If the calculated $F$ is **greater than the critical value**, we reject $H_0$.
- If $F$ is **close to 1**, the group means are not significantly different.

## 4. Basic Idea of ANOVA

The total variation in the data is broken into two parts:

```math
\text{Total Variation} = \text{Between-Group Variation} + \text{Within-Group Variation}
```

```math
F = \frac{\text{Variation Between Groups}}{\text{Variation Within Groups}}
```

- **Between-group variation:** how far each group mean is from the grand mean. This is caused by the factor (the treatment effect).
- **Within-group variation:** how far each observation is from its own group mean. This is caused by random error.

If the groups are really different, the between-group variation will be much larger than the within-group variation, and $F$ will be large.

## 5. Assumptions of ANOVA

1. **Independence:** Observations within and between groups are independent.
2. **Normality:** The dependent variable is approximately normal in each group.
3. **Homogeneity of variance:** All groups have roughly the same variance.
4. **Continuous scale:** The dependent variable is measured on an interval or ratio scale.

## 6. Types of ANOVA

### 6.1 One-Way ANOVA

One-Way ANOVA compares the means of three or more groups that are formed by **one factor**.

- Only one independent variable is involved.
- It tells us whether at least one group mean differs from the others.
- **Example:** Comparing scores of students taught by three different teaching methods.

**Formulas:**

```math
SST = \sum_{j}\sum_{i} (x_{ij} - \bar{x})^2
```

```math
SSB = \sum_{j} n_j(\bar{x}_j - \bar{x})^2
```

```math
SSW = \sum_{j}\sum_{i} (x_{ij} - \bar{x}_j)^2
```

```math
SST = SSB + SSW
```

```math
MSB = \frac{SSB}{k-1}, \qquad MSW = \frac{SSW}{N-k}, \qquad F = \frac{MSB}{MSW}
```

Where:

| Symbol | Meaning |
|---|---|
| $SST$ | Total sum of squares |
| $SSB$ | Sum of squares between groups |
| $SSW$ | Sum of squares within groups |
| $MSB$ | Mean square between groups |
| $MSW$ | Mean square within groups |
| $x_{ij}$ | $i$-th observation in group $j$ |
| $\bar{x}_j$ | Mean of group $j$ |
| $n_j$ | Number of observations in group $j$ |
| $k$ | Number of groups |
| $N$ | Total number of observations |

**One-Way ANOVA Table:**

| Source of Variation | SS | df | MS | F |
|---|:---:|:---:|:---:|:---:|
| Between Groups | $SSB$ | $k-1$ | $MSB$ | $MSB/MSW$ |
| Within Groups (Error) | $SSW$ | $N-k$ | $MSW$ | |
| Total | $SST$ | $N-1$ | | |

### 6.2 Two-Way ANOVA

Two-Way ANOVA studies the effect of **two factors at the same time** on one dependent variable.

- It checks the **main effect** of each factor separately.
- It also checks the **interaction effect**, i.e. whether the effect of one factor changes depending on the level of the other factor.
- **Example:** Studying how teaching method and study time (morning/evening) together affect students' scores.

**Partition of variation:**

```math
SST = SS_A + SS_B + SS_{AB} + SS_E
```

**F-ratios:**

```math
F_A = \frac{MS_A}{MS_E}, \qquad F_B = \frac{MS_B}{MS_E}, \qquad F_{AB} = \frac{MS_{AB}}{MS_E}
```

Where:

| Symbol | Meaning |
|---|---|
| $MS_A$ | Mean square for factor A |
| $MS_B$ | Mean square for factor B |
| $MS_{AB}$ | Mean square for the interaction of A and B |
| $MS_E$ | Mean square error (within cells) |
| $a, b$ | Number of levels of factor A and factor B |
| $n$ | Number of observations in each cell |

**Two-Way ANOVA Table:**

| Source of Variation | df | MS | F |
|---|:---:|:---:|:---:|
| Factor A | $a-1$ | $MS_A$ | $MS_A/MS_E$ |
| Factor B | $b-1$ | $MS_B$ | $MS_B/MS_E$ |
| Interaction A × B | $(a-1)(b-1)$ | $MS_{AB}$ | $MS_{AB}/MS_E$ |
| Error | $ab(n-1)$ | $MS_E$ | |
| Total | $abn-1$ | | |

Therefore, a Two-Way ANOVA produces **three F-tests**: one for factor A, one for factor B and one for their interaction.

### 6.3 Repeated Measures ANOVA

Repeated Measures ANOVA is used when the **same subjects** are measured several times, under different conditions or at different points in time.

- It compares the means of repeated observations taken on the same people.
- It removes the variation caused by differences between individuals, so it is more powerful than an ordinary one-way ANOVA.
- **Example:** Measuring the typing speed of the same students in week 1, week 4 and week 8 of a typing course.

**Partition of variation:**

```math
SST = SS_{\text{Condition}} + SS_{\text{Subjects}} + SS_{\text{Error}}
```

**F-ratio:**

```math
F = \frac{MS_{\text{Condition}}}{MS_{\text{Error}}}
```

| Symbol | Meaning | df |
|---|---|:---:|
| $MS_{\text{Condition}}$ | Mean square between conditions | $k-1$ |
| $MS_{\text{Subjects}}$ | Mean square between subjects (removed from the error) | $n-1$ |
| $MS_{\text{Error}}$ | Mean square error | $(k-1)(n-1)$ |

Here $k$ = number of conditions and $n$ = number of subjects.

> **Additional assumption:** Repeated Measures ANOVA also requires **sphericity**, meaning the variances of the differences between every pair of conditions should be equal.

## 7. Numerical Example (One-Way ANOVA)

**Question:** Fifteen students were divided into three groups of five, and each group was taught using a different method. Their test scores are given below. Test at the 5% level of significance whether the mean scores of the three methods are different.

| Student | Method A (Lecture) | Method B (Group Study) | Method C (Online) |
|:---:|:---:|:---:|:---:|
| 1 | 62 | 70 | 66 |
| 2 | 58 | 68 | 62 |
| 3 | 65 | 74 | 69 |
| 4 | 60 | 66 | 63 |
| 5 | 55 | 72 | 65 |
| **Total** | **300** | **350** | **325** |

### Step 1: Hypotheses

```math
H_0 : \mu_A = \mu_B = \mu_C
```

```math
H_1 : \text{At least one method has a different mean score}
```

### Step 2: Group Means and Grand Mean

```math
\bar{x}_A = \frac{300}{5} = 60, \qquad \bar{x}_B = \frac{350}{5} = 70, \qquad \bar{x}_C = \frac{325}{5} = 65
```

```math
\bar{x} = \frac{300 + 350 + 325}{15} = \frac{975}{15} = 65
```

### Step 3: Sum of Squares Between Groups (SSB)

```math
SSB = \sum n_j(\bar{x}_j - \bar{x})^2
```

```math
SSB = 5(60-65)^2 + 5(70-65)^2 + 5(65-65)^2
```

```math
SSB = 5(25) + 5(25) + 5(0) = 125 + 125 + 0 = 250
```

### Step 4: Sum of Squares Within Groups (SSW)

| Method A: $(x-60)^2$ | Method B: $(x-70)^2$ | Method C: $(x-65)^2$ |
|:---:|:---:|:---:|
| $(2)^2 = 4$ | $(0)^2 = 0$ | $(1)^2 = 1$ |
| $(-2)^2 = 4$ | $(-2)^2 = 4$ | $(-3)^2 = 9$ |
| $(5)^2 = 25$ | $(4)^2 = 16$ | $(4)^2 = 16$ |
| $(0)^2 = 0$ | $(-4)^2 = 16$ | $(-2)^2 = 4$ |
| $(-5)^2 = 25$ | $(2)^2 = 4$ | $(0)^2 = 0$ |
| **58** | **40** | **30** |

```math
SSW = 58 + 40 + 30 = 128
```

### Step 5: Total Sum of Squares (Check)

```math
SST = SSB + SSW = 250 + 128 = 378
```

Checking directly using $\sum (x - 65)^2$ for every score:

- Method A: $9 + 49 + 0 + 25 + 100 = 183$
- Method B: $25 + 9 + 81 + 1 + 49 = 165$
- Method C: $1 + 9 + 16 + 4 + 0 = 30$

```math
SST = 183 + 165 + 30 = 378 \quad \checkmark
```

### Step 6: Degrees of Freedom

```math
df_{\text{between}} = k - 1 = 3 - 1 = 2
```

```math
df_{\text{within}} = N - k = 15 - 3 = 12
```

```math
df_{\text{total}} = N - 1 = 15 - 1 = 14
```

### Step 7: Mean Squares and F-ratio

```math
MSB = \frac{SSB}{k-1} = \frac{250}{2} = 125
```

```math
MSW = \frac{SSW}{N-k} = \frac{128}{12} = 10.667
```

```math
F = \frac{MSB}{MSW} = \frac{125}{10.667} = 11.72
```

### Step 8: ANOVA Table

| Source of Variation | SS | df | MS | F |
|---|:---:|:---:|:---:|:---:|
| Between Groups | 250 | 2 | 125.000 | 11.72 |
| Within Groups | 128 | 12 | 10.667 | |
| Total | 378 | 14 | | |

### Step 9: Decision

- Critical value: $F_{0.05}(2,\,12) = 3.89$
- Calculated value: $F = 11.72$
- Since $11.72 > 3.89$ (p-value $\approx 0.0015$), we **reject $H_0$**.

> **Final Answer:** The mean scores of the three teaching methods are significantly different at the 5% level.

### Step 10: Effect Size

```math
\eta^2 = \frac{SSB}{SST} = \frac{250}{378} = 0.661
```

About **66.1%** of the total variation in scores is explained by the teaching method used.

## 8. Post-Hoc Tests

ANOVA only tells us that **some** difference exists; it does not tell us **which** groups are different. To find that out, we use post-hoc tests:

- **Tukey's HSD (Honestly Significant Difference):** compares every possible pair of groups.
- **Bonferroni test:** divides the significance level by the number of comparisons.
- **Scheffé test:** a stricter test, useful for complex comparisons.

### Tukey's HSD for the Example

```math
HSD = q_{\alpha}\sqrt{\frac{MSW}{n}} = 3.77\sqrt{\frac{10.667}{5}} = 3.77 \times 1.4606 = 5.51
```

Here $q_{\alpha} = 3.77$ is the critical value of the studentized range for $k = 3$ groups and $df = 12$ at $\alpha = 0.05$.

| Pair | Difference in Means | Compared with 5.51 | Result |
|---|:---:|:---:|:---:|
| A vs B | $\lvert 60 - 70 \rvert = 10$ | $10 > 5.51$ | Significant |
| A vs C | $\lvert 60 - 65 \rvert = 5$ | $5 < 5.51$ | Not significant |
| B vs C | $\lvert 70 - 65 \rvert = 5$ | $5 < 5.51$ | Not significant |

So the only significant difference is between **Method A (Lecture)** and **Method B (Group Study)**. Method C lies in between and is not significantly different from either.

## 9. Difference Between the Three Types of ANOVA

| Basis | One-Way ANOVA | Two-Way ANOVA | Repeated Measures ANOVA |
|---|---|---|---|
| Number of factors | One | Two | Usually one (time or condition) |
| Participants | Different people in each group | Different people in each group | Same people in every condition |
| Interaction effect | Not studied | Studied | Not studied (one-factor design) |
| Number of F-tests | One | Three (A, B and A × B) | One for conditions |
| Error term | Within-group variation | Within-cell variation | Error after removing subject differences |
| Purpose | Compare group means | Study two factors and their interaction | Compare repeated measurements |
| Example | Scores from 3 teaching methods | Scores by teaching method and study time | Typing speed in week 1, 4 and 8 |

## 10. Advantages and Limitations

### Advantages

1. Compares many groups in a single test, so the Type I error stays at the chosen level.
2. Can handle more than one factor and their interaction (Two-Way ANOVA).
3. Divides the total variation into clear and meaningful parts.
4. Widely used in experiments, education, agriculture, medicine, business and software testing.

### Limitations

1. It only says that a difference exists; post-hoc tests are needed to find where it is.
2. Results may be misleading if the assumptions (normality, equal variances) are seriously violated.
3. Sensitive to outliers.
4. Requires the dependent variable to be continuous.

## Conclusion

ANOVA compares the means of three or more groups by comparing the variation between the groups with the variation within the groups through the F-ratio.

- **One-Way ANOVA** uses a single factor.
- **Two-Way ANOVA** uses two factors and also tests their interaction.
- **Repeated Measures ANOVA** compares repeated measurements of the same subjects.

In my example, $F = 11.72 > 3.89$, so the three teaching methods give significantly different mean scores, and Tukey's HSD shows that the real difference lies between the Lecture method and the Group Study method.

---

<div align="center">

**Submitted by: Purnima Bhattrai**

Roll No. 231329 | BE Computer Engineering | Data Science and Analytics

</div>
