# ADR: Pandas for EDA and Feature Engineering

## Table of Contents
- [Intro](#intro)
- [Context](#context)
- [Decision](#decision)
- [Consequences](#consequences)
- [Implementation](#implementation)
- [References](#references)
- [Revision History](#revision-history)

---

## Intro
Exploratory Data Analysis (EDA) and feature engineering are critical stages in our project, particularly for optimizing wind turbine maintenance. These steps enable us to comprehend the data structure, identify patterns, handle missing values, and create model-ready features. A robust and flexible tool is required to handle large datasets while providing comprehensive functionality.

---
## Context
Our project involves working with wind turbine data, which includes variables prone to challenges like multicollinearity and the curse of dimensionality. Effective EDA and feature engineering allow us to address these issues while deriving insights and preparing the data for model optimization. Given the project's scope, we required a library capable of:
- Efficiently processing large datasets.
- Supporting versatile data manipulation.
- Integrating with Python’s data analysis and visualization ecosystem.

---

## Decision
We chose the **Pandas** library as the primary EDA and feature engineering tool.

---

## Consequences
### Benefits
- **User-Friendly API**: Accelerates EDA and transformation tasks with intuitive syntax.
- **Broad Functionality**: Supports missing value handling, filtering, joining, grouping, and visualization.
- **Seamless Integration**: Works well with NumPy, Matplotlib, Seaborn, and scikit-learn.
- **Improved Maintainability**: Data pipelines built with Pandas enhance code clarity.

### Drawbacks
- **In-Memory Limitations**: Pandas may struggle with huge datasets. (Not a problem for our project)
- **Verbose Transformations**: Complex workflows can lead to lengthy code; this was addressed through chaining and reusable functions.

---

## Implementation
### EDA Workflow
1. **Data Loading**: 
   - Imported data using `pd.read_csv()` and `pd.read_excel()`. 
   - Handled large files with chunking.
   
2. **Data Overview**:
   - Used `.info()`, `.describe()`, and `.shape` for summary statistics and data structure.

3. **Data Quality**:
   - Missing values identified with `.isna().sum()` and replaced using `.fillna()` or `.interpolate()`.
   - Removed duplicates with `.duplicated()` and `.drop_duplicates()`.

4. **Visualization**:
   - Used `.plot()` for basic visualizations.
   - Created detailed visualizations with Matplotlib for deeper insights.

5. **Correlation Analysis**:
   - Computed pairwise correlations with `.corr()`.
   - Visualized relationships using Seaborn heatmaps.

### Feature Engineering Workflow
1. **Transformations**:
   - Derived new features using `.apply()`, `.map()`, and arithmetic operations.
   - Binned continuous variables into categories with `pd.cut()` and `pd.qcut()`.

2. **Encoding**:
   - One-hot encoded categorical variables with `pd.get_dummies()`.
   - Used `.astype('category')` for memory optimization.

3. **Time-Series Analysis**:
   - Extracted date components using `pd.to_datetime()`.
   - Calculated lag features and rolling statistics with `.shift()` and `.rolling()`.

---

## References
- [Pandas Documentation](https://pandas.pydata.org/docs/)
- [Matplotlib Documentation](https://matplotlib.org/stable/contents.html)
- [Seaborn Documentation](https://seaborn.pydata.org/)

---

## Revision History
- **Version 1.0**: Initial adoption and implementation of Pandas for EDA and feature engineering.
- **Version 1.1**: Added reusable pipeline scripts and chunk processing for scalability.
- **Version 1.2**: Integrated Dask for handling larger-than-memory datasets.

---
