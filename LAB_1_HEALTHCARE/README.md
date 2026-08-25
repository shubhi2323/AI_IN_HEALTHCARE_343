# AI in Healthcare --- Data Preprocessing & Cleaning Lab

This repository contains the Google Colab notebook for the **AI in
Healthcare** laboratory assignment. The notebook demonstrates a complete
data preprocessing and cleaning workflow using the **Heart Failure
Clinical Records Dataset**.

## 📌 Project Overview

The lab focuses on practical data preprocessing techniques commonly used
before applying machine-learning models to healthcare data.

The notebook covers:

-   Dataset acquisition and loading
-   Dataset inspection and summary
-   Missing-value detection and visualization
-   Missing-value imputation
-   Outlier removal using the IQR method
-   Inconsistency detection and correction
-   Feature engineering
-   Categorical-variable encoding
-   Numerical-feature normalization
-   Before/after statistical comparison
-   Visualization of cleaned numerical features
-   Final data-quality validation

## 📂 Files

  -----------------------------------------------------------------------
  File                                Description
  ----------------------------------- -----------------------------------
  `Lab_1_Healthcare.ipynb`            Google Colab/Jupyter notebook
                                      containing the complete lab
                                      implementation

  `README.md`                         Project documentation
  -----------------------------------------------------------------------

## 🗃️ Dataset

The notebook uses the **Heart Failure Clinical Records Dataset**,
containing clinical information for 299 patients and 13 columns.

The dataset is loaded directly into a Pandas DataFrame using:

``` python
df = pd.read_csv(url)
```

The dataset includes features such as:

-   `age`
-   `anaemia`
-   `creatinine_phosphokinase`
-   `diabetes`
-   `ejection_fraction`
-   `high_blood_pressure`
-   `platelets`
-   `serum_creatinine`
-   `serum_sodium`
-   `sex`
-   `smoking`
-   `time`
-   `DEATH_EVENT`

## 🛠️ Technologies & Libraries

The notebook uses:

-   **Python**
-   **Pandas** --- data loading, manipulation, filtering and analysis
-   **NumPy** --- numerical operations and handling `NaN`
-   **Matplotlib** --- data visualization
-   **Seaborn** --- heatmaps and boxplots
-   **Scikit-learn** --- MinMaxScaler for feature normalization
-   **Google Colab / Jupyter Notebook**

## 🔬 Workflow

### 1. Dataset Acquisition

The dataset is loaded from a CSV source and its shape is checked.

``` python
df.shape
```

The dataset contains:

-   **299 rows**
-   **13 columns**

### 2. Dataset Inspection

The first five rows are displayed using:

``` python
df.head()
```

The notebook also checks:

``` python
df.shape
df.dtypes
df.isnull().sum()
```

### 3. Missing-Value Analysis

Missing values are visualized using a Seaborn heatmap.

The original dataset contains no missing values, so missing values were
intentionally introduced into a separate experimental copy (`df_exp`) to
demonstrate the imputation workflow.

### 4. Missing-Value Imputation

Three numerical values were intentionally converted to `NaN` for
experimentation:

-   `age`
-   `serum_creatinine`
-   `ejection_fraction`

These missing values were then filled using the **median** of their
respective columns.

### 5. Outlier Removal

Outliers are removed from numerical features using the **Interquartile
Range (IQR)** method.

The basic logic is:

``` text
IQR = Q3 - Q1

Lower Limit = Q1 - 1.5 × IQR
Upper Limit = Q3 + 1.5 × IQR
```

Values outside these limits are treated as outliers.

### 6. Inconsistency Correction

An invalid negative age was intentionally created for experimentation.

The invalid value was detected and replaced with `NaN`, after which it
was imputed using the median age.

### 7. Feature Engineering

Two new features were created:

#### `age_group`

Age was divided into three categories:

-   `<40`
-   `40-60`
-   `>60`

#### `risk_score`

A raw score was calculated using:

``` text
ejection_fraction × serum_creatinine
```

The resulting score was then normalized to a 0--1 range.

### 8. Categorical Encoding

The `sex` and `smoking` variables were converted to categorical/string
form and one-hot encoded using Pandas:

``` python
pd.get_dummies()
```

This creates separate binary columns for the categories.

### 9. Feature Normalization

`MinMaxScaler` from Scikit-learn was used to scale:

-   `age`
-   `platelets`

to a 0--1 range.

### 10. Statistical Comparison

Mean, median and standard deviation were calculated before and after
cleaning using:

``` python
.agg(["mean", "median", "std"])
```

### 11. Visualization

Separate boxplots were generated for:

-   Age
-   Platelets
-   Ejection Fraction
-   Serum Creatinine

These plots help inspect the distributions and possible outliers after
preprocessing.

### 12. Final Validation

The final dataset is checked for remaining missing values:

``` python
df_clean.isnull().sum()
```

The total number of missing values is also calculated to verify the
final data quality.

## 📊 Key Learning Outcomes

After completing this lab, the following concepts are demonstrated:

-   Working with healthcare datasets using Pandas
-   Understanding rows, columns and data types
-   Detecting and visualizing missing data
-   Performing median-based imputation
-   Detecting and removing outliers using IQR
-   Handling invalid/inconsistent values
-   Creating new features from existing clinical variables
-   Encoding categorical variables
-   Normalizing numerical features
-   Comparing statistical properties before and after cleaning
-   Validating a cleaned dataset

## ⚠️ Note on Experimental Data

The original dataset was kept in the variable `df`.

For demonstration purposes, a copy named `df_exp` was created and
artificial missing values were introduced. Similarly, an invalid
negative age was temporarily introduced into the cleaning workflow.

These modifications were made **only to demonstrate preprocessing
techniques** and do not represent missing or invalid values in the
original dataset.

## ▶️ How to Run

### Google Colab

1.  Open `Lab_1_Healthcare.ipynb` in Google Colab.
2.  Run the cells from top to bottom.
3.  The notebook downloads the dataset and performs the complete
    preprocessing workflow.

### Local Jupyter Notebook

Install the required libraries:

``` bash
pip install pandas numpy matplotlib seaborn scikit-learn
```

Then open the notebook using Jupyter Notebook or JupyterLab.

## 👨‍💻 Author

**Shubhi Choudhary**

AI in Healthcare --- Laboratory Work

## 📚 Dataset Reference

Heart Failure Clinical Records Dataset, UCI Machine Learning Repository.

The notebook's dataset-loading code uses a CSV mirror of the dataset.
