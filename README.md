# DecodeLabs - Project 1

## Advanced EDA & Feature Engineering

### Project Overview

This project was completed as part of the DecodeLabs Data Science Industrial Training Program.

The objective of this project was to transform a raw e-commerce dataset into a clean, machine learning ready dataset through Exploratory Data Analysis (EDA), data cleaning, outlier treatment, feature engineering, and validation.

---

## Dataset

**Dataset:** E-commerce Order Analytics Dataset

**Original Shape:**

* Rows: 1200
* Columns: 14

**Target Variable:**

* TotalPrice

---

## Phase 1 - Exploratory Data Analysis (EDA)

Exploratory Data Analysis was performed to understand the structure and quality of the dataset.

### Analysis Performed

* Dataset overview and structure
* Missing value assessment
* Statistical summary
* Distribution analysis
* Correlation analysis
* Categorical feature exploration

### Visualizations Generated

* Missing Values Heatmap
* Total Price Distribution
* Quantity Distribution
* Total Price Boxplot
* Unit Price Boxplot
* Payment Method Distribution
* Order Status Distribution
* Correlation Heatmap

---

## Phase 2 - Data Cleaning

### Missing Value Treatment

The dataset contained missing values in the **CouponCode** column.

| Column     | Missing Values |
| ---------- | -------------- |
| CouponCode | 309            |

Missing values were handled using **Mode Imputation**, replacing null values with the most frequently occurring coupon code.

### Results

* Missing Values Before: 309
* Missing Values After: 0

---

### Outlier Treatment

Outliers were identified and removed using the **Interquartile Range (IQR)** method.

Numeric columns analyzed:

* Quantity
* UnitPrice
* TotalPrice

The IQR method was used to detect extreme values and improve data quality for machine learning applications.

---

## Phase 3 - Feature Engineering

Several new predictive features were created from existing columns.

### AvgItemCost

Average cost per purchased item.

Formula:

```text
AvgItemCost = TotalPrice / Quantity
```

### CartEfficiency

Measures purchasing efficiency relative to cart size.

Formula:

```text
CartEfficiency = Quantity / ItemsInCart
```

### UsedCoupon

Binary feature indicating coupon usage.

Values:

```text
1 = Coupon Used
0 = Coupon Not Used
```

### OrderMonth

Month extracted from the order date.

### OrderYear

Year extracted from the order date.

---

## Correlation Analysis

A correlation matrix was generated to examine relationships between numerical variables.

Insights were visualized using a heatmap to identify strong positive and negative correlations among features.

---

## Data Validation

The cleaned dataset was validated using multiple quality checks.

### Validation Checks

* No missing values
* No duplicate records
* Positive Quantity values
* Positive UnitPrice values
* Positive TotalPrice values
* Successful feature generation
* Consistent data types

### Result

✅ Validation Passed Successfully

---

## Final Output

### Final Dataset

* Missing Values Removed
* Outliers Treated
* Features Engineered
* Ready for Machine Learning

### Output File

```text
cleaned_decodelabs_ecommerce_data.csv
```

---

## Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-Learn

---

## Key Skills Demonstrated

* Exploratory Data Analysis (EDA)
* Data Cleaning
* Statistical Imputation
* Outlier Detection
* Feature Engineering
* Data Visualization
* Data Validation
* Machine Learning Data Preparation

---

## Author

**Aimash Waheed**

Data Science Intern, DecodeLabs (2026)
