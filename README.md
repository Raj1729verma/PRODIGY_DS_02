# PRODIGY_DS_02 — Titanic Dataset: Data Cleaning & Exploratory Data Analysis

**Task 02 of the Prodigy InfoTech Data Science Internship**

## 📌 Task Description

Perform data cleaning and exploratory data analysis (EDA) on a dataset of your choice, such as the Titanic dataset from Kaggle. Explore the relationships between variables and identify patterns and trends in the data.

## 📊 Overview

This project analyzes the **Titanic dataset**, which contains demographic and travel information for passengers aboard the RMS Titanic, along with whether they survived the disaster. The goal is to clean the raw data, handle missing values and inconsistencies, and explore relationships between variables (e.g., class, gender, age, fare) to uncover patterns that influenced survival.

## 🗂️ Dataset

- **Source:** [Prodigy-InfoTech/data-science-datasets — Task 2](https://github.com/Prodigy-InfoTech/data-science-datasets/tree/main/Task%202) (Titanic dataset, originally from [Kaggle](https://www.kaggle.com/c/titanic/data))

**Key columns:**

| Column | Description |
|---|---|
| PassengerId | Unique identifier for each passenger |
| Survived | Survival status (0 = No, 1 = Yes) |
| Pclass | Ticket class (1st, 2nd, 3rd) |
| Name | Passenger's name |
| Sex | Gender |
| Age | Age in years |
| SibSp | # of siblings/spouses aboard |
| Parch | # of parents/children aboard |
| Ticket | Ticket number |
| Fare | Passenger fare |
| Cabin | Cabin number |
| Embarked | Port of embarkation (C, Q, S) |

## 🛠️ Tools & Libraries

- Python 3.x
- [pandas](https://pandas.pydata.org/) — data loading, cleaning, and manipulation
- [numpy](https://numpy.org/) — numerical operations
- [matplotlib](https://matplotlib.org/) — plotting
- [seaborn](https://seaborn.pydata.org/) — statistical visualizations
- Jupyter Notebook

## 📁 Repository Structure

```
PRODIGY_DS_02/
│
├── data/                  # Dataset file(s) (train.csv / titanic.csv)
├── PRODIGY_DS_02.ipynb    # Main Jupyter Notebook with cleaning + EDA
├── images/                # Exported chart images (optional)
└── README.md              # Project documentation
```

## ⚙️ How to Run

1. **Clone the repository**
   ```bash
   git clone https://github.com/<your-username>/PRODIGY_DS_02.git
   cd PRODIGY_DS_02
   ```

2. **Install dependencies**
   ```bash
   pip install pandas numpy matplotlib seaborn jupyter
   ```

3. **Run the notebook**
   ```bash
   jupyter notebook PRODIGY_DS_02.ipynb
   ```

## 🔍 Approach

### 1. Data Cleaning
- Loaded the dataset using `pandas`.
- Checked for missing values (`Age`, `Cabin`, `Embarked` typically have gaps).
- Imputed or dropped missing values as appropriate (e.g., median age, mode for `Embarked`).
- Removed or flagged duplicate records.
- Handled outliers in numerical columns (e.g., `Fare`).
- Converted categorical columns to appropriate data types.

### 2. Exploratory Data Analysis
- **Univariate analysis:** distribution of `Age`, `Fare`, `Pclass`, `Sex`, `Survived`.
- **Bivariate analysis:** survival rate by gender, class, age group, and embarkation port.
- **Correlation analysis:** heatmap of numerical feature correlations.
- **Multivariate analysis:** combined effect of `Sex` + `Pclass` on survival.

### 3. Visualization
- Count plots and bar charts for categorical variables.
- Histograms/KDE plots for continuous variables (`Age`, `Fare`).
- Heatmap for correlations.
- Box plots to spot outliers and compare distributions across groups.

## 📈 Sample Visualizations

*(Add screenshots of your generated charts here, e.g.:)*

```
![Survival by Gender](images/survival_by_gender.png)
![Survival by Class](images/survival_by_class.png)
![Age Distribution](images/age_distribution.png)
![Correlation Heatmap](images/correlation_heatmap.png)
```

## 💡 Key Insights

- Summarize your notable findings here, for example:
  - Women had a significantly higher survival rate than men.
  - 1st class passengers survived at a higher rate than 2nd/3rd class.
  - Younger passengers (children) had a relatively higher survival rate.
  - Higher fare paid correlated with higher survival chances.

## 🙌 Acknowledgements

- [Prodigy InfoTech](https://github.com/Prodigy-InfoTech) for providing the internship task.
- [Kaggle Titanic Competition](https://www.kaggle.com/c/titanic) for the original dataset.

## 📬 Contact

Feel free to connect or reach out with feedback or questions!

- GitHub: @Raj1729verma (https://github.com/Raj1729verma)
- LinkedIn: Raj Verma (www.linkedin.com/in/
raj-verma-66986a28a
)

---

*This project is part of my Data Science Internship at Prodigy InfoTech.*
