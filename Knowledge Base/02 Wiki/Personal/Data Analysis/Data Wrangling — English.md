---
type: concept
status: active
created: 2026-11-23
updated: 2026-11-23
tags:
  - knowledge-base/concept
  - data-analysis
  - data-wrangling
  - coursera
---

# Data Wrangling — English

## Overview

Data wrangling turns raw data into data that is consistent, trustworthy, comparable, and ready for analysis or machine learning.

Typical workflow:

1. Inspect the data and understand each column.
2. Fix formats, units, data types, and missing values.
3. Transform numerical and categorical features.
4. Validate the result before modeling.

## Lesson Summary

- Consistent formatting makes data from different sources comparable.
- Units can be converted in Python, such as city miles per gallon to liters per 100 kilometers.
- Correct data types are necessary for accurate statistics and transformations.
- Normalization reduces scale differences between variables.
- Binning groups numerical values into intervals for interpretation and visualization.
- One-hot encoding converts categorical variables into numerical indicator columns.

## 1. Formatting, Units, and Data Types

A number without a clear unit is not analysis-ready. Dates, booleans, categories, and numeric strings should also use appropriate data types.

```python
import pandas as pd

df["price"] = pd.to_numeric(df["price"], errors="coerce")
df["date"] = pd.to_datetime(df["date"], errors="coerce")
df["is_active"] = df["is_active"].astype("boolean")
df["fuel_type"] = df["fuel_type"].astype("category")
```

Before using the converted data:

- Confirm the source unit and conversion direction.
- Inspect values that became missing after conversion.
- Preserve the raw column when it may be needed for auditing.

Example conversion:

```python
# mpg -> L/100 km, approximately
df["city_L_per_100km"] = 235.215 / df["city_mpg"]
```

## 2. Feature Scaling

Feature scaling changes the numerical range or distribution of features so that variables with large units do not dominate variables with small units.

It is especially useful for distance- or gradient-based methods such as k-nearest neighbors, k-means, support vector machines, neural networks, and regularized linear or logistic regression. It is usually less important for tree-based models.

### Simple Scaling

$$
x' = \frac{x}{x_{max}}
$$

Use it when a feature should be expressed relative to its maximum. It does not generally force the minimum to zero and is sensitive to an extreme maximum value.

```python
df["length_scaled"] = df["length"] / df["length"].max()
```

### Min-Max Scaling

$$
x' = \frac{x - x_{min}}{x_{max} - x_{min}}
$$

The result is normally in the range `[0, 1]`. Use it when a bounded range is useful, such as for neural-network inputs or interpretable feature comparisons.

```python
from sklearn.preprocessing import MinMaxScaler

scaler = MinMaxScaler()
df[["length", "width"]] = scaler.fit_transform(df[["length", "width"]])
```

Notes before using Min-Max scaling:

- It is strongly affected by outliers.
- A future value can fall outside the training range.
- Split the data before fitting the scaler; fitting on the complete dataset causes data leakage.

### Z-Score Standardization

$$
z = \frac{x - \mu}{\sigma}
$$

The transformed feature has approximately mean `0` and standard deviation `1`. Use it when features need a common center and spread, especially for models that respond to variance or distance.

```python
from sklearn.preprocessing import StandardScaler

scaler = StandardScaler()
df[["length", "width"]] = scaler.fit_transform(df[["length", "width"]])
```

Notes before using Z-score:

- It is not automatically outlier-proof; extreme values still influence the mean and standard deviation.
- If the feature is heavily skewed, consider a transformation such as `log1p` or use a robust scaler.
- Save the fitted mean and standard deviation and reuse them on validation, test, and production data.

### Choosing a Scaling Method

| Situation | Suggested approach |
|---|---|
| Need a bounded range and few influential outliers | Min-Max scaling |
| Need mean 0 and standard deviation 1 | Z-score standardization |
| Want a simple ratio to the maximum | Simple scaling |
| Many outliers or strong skew | Investigate outliers; consider RobustScaler or a transformation |
| Tree-based model | Scaling may be unnecessary |

## 3. Binning

Binning converts a continuous numerical feature into intervals such as `low`, `medium`, and `high`. It can improve readability, support group summaries, and make histograms easier to interpret.

```python
import numpy as np

bins = np.linspace(df["price"].min(), df["price"].max(), 4)
labels = ["low", "medium", "high"]
df["price_band"] = pd.cut(
    df["price"], bins=bins, labels=labels, include_lowest=True
)
```

Before using binning:

- Choose boundaries based on business meaning or the data distribution.
- Check how many observations fall into each bin.
- Too many bins create noise; too few bins hide useful variation.
- Keep the original numerical column because binning loses precision.

## 4. One-Hot Encoding

One-hot encoding represents each category as a separate binary column.

```python
encoded = pd.get_dummies(df["fuel_type"], prefix="fuel", dtype=int)
df = pd.concat([df, encoded], axis=1)
```

For `gas`, `diesel`, and `electric`, the result may include `fuel_gas`, `fuel_diesel`, and `fuel_electric`.

Before using one-hot encoding:

- Fit category handling on training data and align columns at inference time.
- Define a policy for unseen categories, commonly `handle_unknown="ignore"` in scikit-learn.
- High-cardinality columns can create many features and increase memory usage.
- For linear regression with an intercept, dropping one dummy column can avoid perfect multicollinearity.

## Practical Checklist

- [ ] Confirm units, meanings, and allowed values.
- [ ] Inspect missing values and invalid conversions.
- [ ] Use appropriate numeric, date, boolean, and categorical types.
- [ ] Split train/test before fitting scalers or encoders.
- [ ] Preserve original columns when transformations are lossy.
- [ ] Check distributions before and after normalization or binning.
- [ ] Confirm that the transformed data still matches the model’s assumptions.

## Evidence

- User-provided summary from the Coursera Data Analyst course, Data Wrangling section, provided on 2026-11-23.
- Existing vault note: [[IBM Generative AI/7. Data Analysis with Python/Data Wrangling]].

## Related

- [[index]]
- [[Data Wrangling — Vietnamese]]
