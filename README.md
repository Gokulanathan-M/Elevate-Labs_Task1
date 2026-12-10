<div align="center">

# 🚢 Titanic Data Cleaning & Preprocessing

### Turning raw passenger data into clean, analysis-ready datasets

![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Cleaning-150458?style=for-the-badge&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-Numerical%20Computing-013243?style=for-the-badge&logo=numpy&logoColor=white)
![Google Colab](https://img.shields.io/badge/Google%20Colab-Notebook-F9AB00?style=for-the-badge&logo=googlecolab&logoColor=black)

</div>

---

## 📌 Project Overview

This project demonstrates a complete **data cleaning and preprocessing workflow** using the Titanic passenger dataset. The objective is to identify and handle data-quality issues, prepare categorical variables, detect potential outliers, and create scaled versions of the dataset.

The work was completed using **Python in Google Colab**, with Pandas and NumPy for data manipulation and Matplotlib and Seaborn for visual exploration.

## 🎯 Objectives

- Inspect the dataset and understand its structure.
- Identify and handle missing values.
- Check for and remove duplicate records.
- Encode categorical variables into numerical representations.
- Detect potential outliers using the Interquartile Range (IQR) method.
- Apply Min-Max normalization and standardization.
- Export the processed datasets as CSV files.

## 🧰 Tools & Technologies

| Tool / Library | Purpose |
|---|---|
| Python | Main programming language |
| Pandas | Data loading, inspection and cleaning |
| NumPy | Numerical operations |
| Matplotlib | Data visualization |
| Seaborn | Statistical plots and missing-value visualization |
| Scikit-learn | MinMaxScaler and StandardScaler |
| Google Colab | Notebook environment |

## 📂 Repository Structure

```text
Task-1-Data-Cleaning-Preprocessing/
│
├── Task_1_Data_Cleaning.ipynb
├── Titanic-Dataset.csv
├── Titanic_Cleaned.csv
├── Titanic_Normalized.csv
├── Titanic_Standardized.csv
├── README.md
└── images/
    └── preprocessing_results.png
```

## 📊 Dataset Description

The project uses the Titanic passenger dataset, which contains passenger information such as:

- `PassengerId` – Unique passenger identifier
- `Survived` – Survival status
- `Pclass` – Passenger class
- `Name` – Passenger name
- `Sex` – Passenger sex
- `Age` – Passenger age
- `SibSp` – Number of siblings/spouses aboard
- `Parch` – Number of parents/children aboard
- `Ticket` – Ticket identifier
- `Fare` – Passenger fare
- `Cabin` – Cabin identifier
- `Embarked` – Port of embarkation

**Original dataset shape:** 891 rows × 12 columns.

## ⚙️ Data Preprocessing Workflow

### 1. Data Loading and Inspection
Loaded the CSV file using Pandas and examined the first few records, dimensions, column data types, missing-value counts and duplicate records.

### 2. Missing-Value Treatment
| Column | Missing values | Treatment |
|---|---:|---|
| `Age` | 177 | Filled using the median |
| `Cabin` | 687 | Dropped due to a high proportion of missing values |
| `Embarked` | 2 | Filled using the mode |

### 3. Duplicate Removal
Checked for duplicate rows and applied duplicate removal. No duplicate rows were present in the original dataset.

### 4. Categorical Encoding
- Converted `Sex` into binary values (`male = 1`, `female = 0`).
- Applied one-hot encoding to `Embarked`, using `drop_first=True`.
- Kept `Ticket` as a text column because ticket identifiers contain mixed letters, numbers and symbols.

### 5. Outlier Detection and Treatment
Used boxplots and the **Interquartile Range (IQR)** method to identify potential outliers in `Age` and `Fare`. Rows outside the selected IQR limits were excluded from the final working dataset.

> **Note:** An IQR outlier is not automatically an incorrect observation. This project applies the IQR filtering rule as a preprocessing exercise; in a real-world analysis, extreme values should be investigated before removal.

### 6. Feature Scaling

Two additional versions were created from the final filtered dataset:

- **Min-Max Normalization:** Scales the selected numerical features to a range of 0 to 1.
- **Standardization:** Transforms the selected numerical features to approximately zero mean and unit standard deviation.

Features scaled: `Pclass`, `Age`, `SibSp`, `Parch`, and `Fare`.

Identifier and target columns were not scaled.

## 📈 Results

![Preprocessing Results](images/preprocessing_results.png)

| Validation | Result |
|---|---:|
| Original dataset | 891 rows × 12 columns |
| Final cleaned dataset | 721 rows × 12 columns |
| Rows excluded by IQR filtering | 170 |
| Missing values after cleaning | 0 |
| Duplicate rows after cleaning | 0 |
| Normalized feature range | 0 to 1 |
| Standardized feature mean | Approximately 0 |
| Standardized feature standard deviation | Approximately 1 |

### 📁 Output Files

| File | Description |
|---|---|
| `Titanic_Cleaned.csv` | Cleaned and encoded dataset, retaining original numerical scales |
| `Titanic_Normalized.csv` | Cleaned dataset with selected numerical features normalized |
| `Titanic_Standardized.csv` | Cleaned dataset with selected numerical features standardized |

## ▶️ How to Run

1. Clone or download this repository.
2. Open `Task_1_Data_Cleaning.ipynb` in Google Colab or Jupyter Notebook.
3. Upload `Titanic-Dataset.csv` to the notebook environment, or update the file path to match your location.
4. Run the notebook cells in order.
5. The notebook creates the cleaned, normalized and standardized CSV files.

### Install dependencies

```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```

## 💡 Key Learnings

- How to inspect a dataset and identify data-quality issues.
- How to handle numerical and categorical missing values.
- How to encode categorical features.
- How to detect potential outliers using IQR.
- How normalization differs from standardization.
- How to validate and export processed datasets.

## ⚠️ Note on Machine Learning Workflows

For model evaluation, split the data into training and testing sets **before fitting preprocessing transformations**. Fit imputers, encoders and scalers on the training data only, then apply the fitted transformations to the test data. This helps prevent data leakage.

## 👤 Author

**Gokulanathan M**  
B.Tech – Artificial Intelligence and Data Science

---

<div align="center">

**Task 1 — Data Cleaning & Preprocessing**

*Learning the foundations of reliable machine learning through clean data.*

</div>
