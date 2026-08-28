# Titanic Survival Analysis

## 📌 Project Overview

This project performs Exploratory Data Analysis (EDA) on the Titanic passenger dataset to understand the factors associated with passenger survival.

The analysis focuses on data understanding, data quality, statistical analysis, visualization, feature engineering, and relationships between passenger characteristics and survival outcomes.

---

## 🎯 Objectives

- Understand the structure and characteristics of the Titanic dataset.
- Identify and handle missing values and duplicate records.
- Analyze numerical and categorical variables.
- Perform univariate and bivariate analysis.
- Perform multivariate analysis to identify relationships between multiple features and survival.
- Identify outliers in numerical features.
- Create useful features such as `Age_range` and `family_size`.
- Analyze correlations between features and survival.
- Extract meaningful insights from the data.

---

## 📂 Dataset

The dataset contains passenger information from the Titanic, including:

| Column | Description |
|---|---|
| `PassengerId` | Unique passenger identifier |
| `Survived` | Survival status (0 = No, 1 = Yes) |
| `Pclass` | Passenger class (1st, 2nd, 3rd) |
| `Name` | Passenger name |
| `Sex` | Passenger sex |
| `Age` | Passenger age |
| `SibSp` | Number of siblings/spouses aboard |
| `Parch` | Number of parents/children aboard |
| `Ticket` | Ticket number |
| `Fare` | Ticket fare |
| `Cabin` | Cabin number |
| `Embarked` | Port of embarkation |

---

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

---

## 🔍 Analysis Performed

### 1. Data Understanding

- Dataset shape and structure
- Column names
- Data types
- Basic dataset inspection

### 2. Data Quality Analysis

- Missing-value analysis
- Duplicate-value analysis
- Identification of potential data-quality issues

### 3. Descriptive Statistics

Analyzed:

- Mean
- Median
- Standard deviation
- Minimum and maximum values
- Quartiles

### 4. Univariate Analysis

Analyzed individual features such as:

- `Survived`
- `Pclass`
- `Sex`
- `Age`
- `Fare`
- `SibSp`
- `Parch`
- `Embarked`

Visualizations include count plots, histograms, KDE plots, and box plots.

### 5. Bivariate Analysis

Examined relationships between individual features and survival:

- `Sex` → `Survived`
- `Pclass` → `Survived`
- `Embarked` → `Survived`
- `Age_range` → `Survived`
- `Fare` → `Survived`
- `family_size` → `Survived`

Both passenger counts and survival rates were analyzed.

### 6. Feature Engineering

Created additional features including:

```python
family_size = SibSp + Parch + 1