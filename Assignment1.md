# Assignment 1: Difference Between KDD and Data Mining

## Introduction

Knowledge Discovery in Databases (KDD) and Data Mining are important concepts in Data Science. Both are used to discover useful information, patterns, and knowledge from large amounts of data.

Although these terms are often used together, they have different meanings. KDD refers to the complete process of discovering useful knowledge from data, whereas Data Mining is one of the important steps within the KDD process.

## 1. Knowledge Discovery in Databases (KDD)

Knowledge Discovery in Databases (KDD) is the overall process of identifying valid, useful, understandable, and meaningful patterns from large datasets.

It involves several steps, starting from collecting and selecting data to interpreting and presenting the discovered knowledge.

### Main Steps of KDD

The KDD process consists of the following steps:

**A. Data Selection**

- In this step, relevant data is selected from different databases or data sources.
- Unnecessary data is removed.
- Only the data required for analysis is selected.

**B. Data Cleaning (Preprocessing)**

- In this step, incorrect, incomplete, duplicate, or inconsistent data is identified and corrected.
- Missing values and noisy data are handled.
- It improves the quality and reliability of the dataset.

**C. Data Transformation**

- The selected data is converted into a suitable format for analysis.
- Data may be normalized, aggregated, or combined.
- It makes the data more suitable for Data Mining algorithms.

**D. Data Mining**

- This is the core step of the KDD process.
- Different algorithms and techniques are applied to discover useful patterns and relationships.
- Techniques such as classification, clustering, and association rule mining are used.

**E. Pattern Evaluation**

- The discovered patterns are evaluated to determine whether they are useful, valid, and meaningful.
- Unimportant or irrelevant patterns are removed.

**F. Knowledge Presentation**

- The final discovered knowledge is presented in an understandable form.
- Tables, graphs, charts, and reports can be used.
- The results help users make better decisions.

## 2. Data Mining

Data Mining is the process of discovering hidden patterns, relationships, trends, and useful information from large datasets using statistical, mathematical, and machine learning techniques.

It helps organizations understand their data and make informed decisions.

### Main Techniques of Data Mining

**A. Classification**

- Classification is used to assign data into predefined categories or classes.
- It is commonly used for prediction.
- Example: Classifying emails as spam or non-spam.

**B. Clustering**

- Clustering groups similar data points together based on their characteristics.
- It does not require predefined categories.
- Example: Grouping customers based on their purchasing behavior.

**C. Association Rule Mining**

- It identifies relationships and associations between different items in a dataset.
- It is commonly used in market basket analysis.
- Example: Discovering that customers who purchase bread often purchase butter.

**D. Regression**

- Regression is used to predict continuous numerical values based on existing data.
- Example: Predicting house prices based on location, size, and number of rooms.

**E. Anomaly Detection**

- It identifies unusual patterns or observations that differ significantly from normal data.
- Example: Detecting unusual credit card transactions that may indicate fraud.

## 3. Difference Between KDD and Data Mining

| Basis | KDD | Data Mining |
|---|---|---|
| Meaning | Complete process of discovering useful knowledge from data. | Process of discovering patterns and relationships from data. |
| Scope | Broad process. | Narrower process within KDD. |
| Purpose | To extract meaningful and useful knowledge. | To identify hidden patterns and relationships. |
| Steps | Includes selection, cleaning, transformation, mining, evaluation, and presentation. | Mainly involves applying algorithms to discover patterns. |
| Techniques | Uses different processes and methods, including Data Mining. | Uses classification, clustering, regression, and association rules. |
| Output | Meaningful and understandable knowledge. | Patterns, relationships, and models. |
| Role | Manages the entire knowledge discovery process. | Performs the actual pattern discovery. |

## 4. Example of KDD and Data Mining

Consider an online shopping company that wants to understand customer purchasing behavior.

**KDD Process:**

1. Data Selection: Collect customer purchase records.
2. Data Cleaning: Remove duplicate and incorrect records.
3. Data Transformation: Convert the data into a suitable format.
4. Data Mining: Apply association rule mining to discover purchasing patterns.
5. Pattern Evaluation: Evaluate the discovered relationships.
6. Knowledge Presentation: Present the results through reports and charts.

**Data Mining Example:**

The company discovers that customers who purchase mobile phones frequently purchase phone covers as well.

This relationship is discovered using association rule mining, which is a Data Mining technique.

The discovered pattern can help the company recommend related products to customers.

## Conclusion

KDD and Data Mining are closely related concepts in Data Science. KDD is the complete process of discovering useful knowledge from large datasets, whereas Data Mining is one of its major steps that focuses on identifying hidden patterns and relationships.

In simple terms, Data Mining is a part of KDD, and KDD provides the overall framework for converting raw data into meaningful knowledge.

---

<div align="center">

**Submitted by: Purnima Bhattrai**

Roll No. 231329 | BE Computer Engineering | Data Science and Analytics

</div>
