# Assignment 3: Normalization and Standardization in Data Science

## Introduction

Normalization and Standardization are important data preprocessing techniques used in Data Science and Machine Learning.

In real-world datasets, numerical features may have different scales and ranges. For example, a dataset may contain age values ranging from 18 to 60 and salary values ranging from 20,000 to 200,000.

When features have significantly different scales, some Machine Learning algorithms may give more importance to features with larger numerical values.

Normalization and Standardization help transform numerical data into comparable scales, improving the performance of certain Machine Learning algorithms.

## 1. Normalization

Normalization is a data preprocessing technique used to scale numerical data into a specific range, usually between 0 and 1.

It helps bring different features into a common scale.

### Importance of Normalization

- It brings numerical features into a common range.
- It prevents features with larger values from dominating smaller-valued features in distance-based algorithms.
- It improves the performance of certain Machine Learning algorithms.
- It is commonly used in algorithms such as K-Nearest Neighbors (KNN) and Neural Networks.

### Types of Normalization

There are different techniques used for normalization. Two commonly discussed techniques are:

### A. Min-Max Normalization

Min-Max Normalization is a technique that scales numerical data into a fixed range, usually between 0 and 1.

- The minimum value becomes 0.
- The maximum value becomes 1.
- Other values are adjusted proportionally.

**Formula:**

X' = (X - Xmin) / (Xmax - Xmin)

Where:

| Symbol | Meaning |
|---|---|
| X | Original value |
| Xmin | Minimum value in the dataset |
| Xmax | Maximum value in the dataset |
| X' | Normalized value |

**Example:**

Suppose the minimum value is 10, the maximum value is 50, and the original value is 30.

Using the formula:

X' = (X - Xmin) / (Xmax - Xmin)

X' = (30 - 10) / (50 - 10)

X' = 20 / 40

X' = 0.5

Therefore, the normalized value is **0.5**.

### B. Z-Score Normalization

Z-Score Normalization transforms data based on its mean and standard deviation.

It shows how far a particular value is from the mean in terms of standard deviations.

- The transformed data has a mean of 0 and a standard deviation of 1.
- Values can be positive, negative, or zero.
- It is also commonly known as standardization.

**Formula:**

Z = (X - μ) / σ

Where:

| Symbol | Meaning |
|---|---|
| X | Original value |
| μ | Mean of the dataset |
| σ | Standard deviation |
| Z | Standardized value |

**Example:**

Suppose:

- Original value (X) = 70
- Mean (μ) = 50
- Standard deviation (σ) = 10

Using the formula:

Z = (X - μ) / σ

Z = (70 - 50) / 10

Z = 20 / 10

Z = 2

Therefore, the standardized value is **2**.

This means that the original value is 2 standard deviations above the mean.

## 2. Standardization

Standardization is a data preprocessing technique that transforms numerical data so that it has a mean of 0 and a standard deviation of 1.

Unlike Min-Max Normalization, Standardization does not restrict data to a fixed range.

### Importance of Standardization

- It brings numerical features to a common scale.
- It helps Machine Learning algorithms perform better when features have different scales.
- It is useful for algorithms that depend on distances, gradients, or feature distributions.
- It is commonly used in Logistic Regression, Support Vector Machines (SVM), and Principal Component Analysis (PCA).

### Formula of Standardization

X' = (X - μ) / σ

Where:

| Symbol | Meaning |
|---|---|
| X | Original value |
| μ | Mean of the dataset |
| σ | Standard deviation |
| X' | Standardized value |

### Example:

Suppose:

- Original value (X) = 80
- Mean (μ) = 60
- Standard deviation (σ) = 10

Using the formula:

X' = (X - μ) / σ

X' = (80 - 60) / 10

X' = 20 / 10

X' = 2

Therefore, the standardized value is **2**.

This means that the original value is 2 standard deviations above the mean.

## 3. Difference Between Normalization and Standardization

| Basis | Normalization | Standardization |
|---|---|---|
| Meaning | Scales data into a specific range. | Transforms data to have a mean of 0 and standard deviation of 1. |
| Range | Usually between 0 and 1. | No fixed range. |
| Method | Commonly uses Min-Max scaling. | Uses mean and standard deviation. |
| Formula | (X - Xmin) / (Xmax - Xmin) | (X - μ) / σ |
| Mean | Does not necessarily produce a mean of 0. | Produces a mean of 0. |
| Standard Deviation | Does not necessarily produce a standard deviation of 1. | Produces a standard deviation of 1. |
| Effect of Outliers | Highly affected by outliers in Min-Max scaling. | Also affected by outliers because mean and standard deviation are sensitive to extreme values. |
| Use | Useful when data needs a fixed range. | Useful when algorithms work better with centered and scaled data. |
| Algorithms | Commonly used with KNN and Neural Networks. | Commonly used with SVM, Logistic Regression, and PCA. |

## 4. Applications of Normalization and Standardization

### Applications of Normalization

1. Image Processing: Pixel values are commonly scaled from 0–255 to 0–1 to make image data easier to process.
2. Neural Networks: Normalization can help improve training stability and convergence.
3. K-Nearest Neighbors: It prevents features with larger numerical ranges from dominating distance calculations.
4. Recommendation Systems: It can help scale different numerical features before calculating similarity.

### Applications of Standardization

1. Logistic Regression: Standardization can help optimization algorithms converge more efficiently.
2. Support Vector Machines: It helps prevent features with larger scales from dominating the model.
3. Principal Component Analysis: Standardization is often useful when features have different units or variances.
4. Machine Learning: It helps algorithms that depend on feature scales work more effectively.

## 5. Key Differences and Similarities

Although Normalization and Standardization are different techniques, both are used for feature scaling.

**Similarities:**

- Both are data preprocessing techniques.
- Both help bring numerical features to comparable scales.
- Both can improve the performance of certain Machine Learning algorithms.
- Both are commonly used before training Machine Learning models.

**Differences:**

- Normalization commonly scales data into a fixed range.
- Standardization transforms data based on its mean and standard deviation.
- Normalization is particularly useful when a fixed range is required.
- Standardization is useful when data needs to be centered around zero.

**Note:** Z-score normalization and standardization are often used interchangeably. Z-score scaling is a form of standardization rather than a separate technique from it.

## Conclusion

Normalization and Standardization are important data preprocessing techniques in Data Science and Machine Learning.

Normalization scales numerical data into a specific range, usually between 0 and 1, whereas Standardization transforms data to have a mean of 0 and a standard deviation of 1.

Both techniques help reduce the influence of different feature scales and improve the performance of suitable Machine Learning algorithms.

The choice between them depends on the dataset, the presence of outliers, and the requirements of the Machine Learning algorithm.

---

<div align="center">

**Submitted by: Purnima Bhattrai**

Roll No. 231329 | BE Computer Engineering | Data Science and Analytics

</div>
