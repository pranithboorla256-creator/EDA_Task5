# Task 5: Exploratory Data Analysis (EDA) – Titanic Dataset

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458?logo=pandas&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualization-11557c)
![Seaborn](https://img.shields.io/badge/Seaborn-Statistical%20Plots-4c72b0)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)

## Project Overview
This project performs a comprehensive **Exploratory Data Analysis (EDA)** on the Kaggle Titanic dataset (`train.csv`). Using statistical summaries and multivariate visualizations in Python, the analysis uncovers survival patterns, socioeconomic trends, demographic distributions, and data quality anomalies across 891 passenger records.

Completed as **Task 5: Exploratory Data Analysis (EDA)** to build hands-on proficiency in identifying patterns, trends, correlations, and outliers in real-world tabular data.

---

## Repository Structure
```text
EDA Task 5/
├── Titanic_EDA_Task5.ipynb   # Complete Jupyter Notebook with code, charts, and outputs
├── Titanic_EDA_Task5.pdf     # Exported PDF report of findings and visualizations
├── train.csv                 # Kaggle Titanic training dataset (891 rows, 12 columns)
└── README.md                 # Project documentation
```

---

## Tech Stack & Tools
- **Language:** Python 3 (via Anaconda / Jupyter Notebook)
- **Data Manipulation:** `Pandas`, `NumPy`
- **Data Visualization:** `Matplotlib`, `Seaborn`
- **Dataset Source:** [Kaggle Titanic – Machine Learning from Disaster (`train.csv`)](https://www.kaggle.com/c/titanic/data?select=train.csv)

---

## Methodology & Analysis Workflow
1. **Data Inspection & Statistical Summary**
   - Checked schema, data types, and missing values using `.info()` and `.isnull().sum()`.
   - Generated central tendency, spread, and outlier checks using `.describe()`.
   - Evaluated categorical distributions (`Survived`, `Pclass`, `Sex`, `Embarked`) with `.value_counts()`.
2. **Data Preparation & Feature Engineering**
   - Imputed missing `Age` values with the median and missing `Embarked` values with the mode.
   - Engineered a `FamilySize` feature (`SibSp + Parch + 1`) to capture group travel dynamics.
3. **Univariate & Multivariate Visualization**
   - **Histograms (`sns.histplot`)**: Examined `Age` and `Fare` distributions segmented by survival.
   - **Boxplots (`sns.boxplot`)**: Compared `Age` and `Fare` spreads across passenger classes and detected outliers.
   - **Scatterplot (`sns.scatterplot`)**: Evaluated the relationship between `Age`, `Fare`, `Pclass`, and `Survived`.
   - **Pairplot (`sns.pairplot`)**: Visualized pairwise feature relationships and KDE distributions by survival class.
   - **Correlation Heatmap (`sns.heatmap`)**: Quantified linear correlations among numerical features.

---

## Key Insights & Findings
- **Survival Imbalance:** Only **38.4%** of passengers in the training set survived, while **61.6%** did not.
- **Socioeconomic Status Drove Survival:** Passenger class (`Pclass`) and ticket fare (`Fare`) showed the strongest numerical correlations with survival (`Pclass` vs. `Survived`: **-0.34**, `Fare` vs. `Survived`: **+0.26**). First-class passengers paid significantly higher fares (`Pclass` vs. `Fare`: **-0.55**) and survived at much higher rates than third-class passengers.
- **Age & Evacuation Priority:** Most passengers were young adults aged 20–35. Although overall linear correlation between `Age` and `Survived` is weak (**-0.06**), children under 10 showed a visibly higher survival proportion—consistent with the *"women and children first"* evacuation protocol.
- **Family Size Dynamics:** Solo travelers (`FamilySize = 1`) and large families (`FamilySize >= 5`) experienced lower survival rates compared to small families (2–4 members). As expected, `FamilySize` correlates strongly with `SibSp` (**0.89**) and `Parch` (**0.78**).
- **Data Quality & Anomalies:**
  - `Cabin` has **687** missing values (~77.1%) and `Age` has **177** missing values (~19.9%); `Embarked` has **2** missing values.
  - `Fare` is heavily right-skewed: the mean is **32.20** versus a median of **14.45**, with extreme 1st-class outliers reaching **512.33**.

---

## How to Run Locally
1. **Clone the repository:**
   ```bash
   git clone https://github.com/<your-username>/Titanic-EDA-Task5.git
   cd Titanic-EDA-Task5
   ```
2. **Launch Jupyter Notebook:**
   ```bash
   jupyter notebook
   ```
3. Open `Titanic_EDA_Task5.ipynb` and run all cells (`Kernel → Restart Kernel and Run All Cells`).
   - *Note:* If your notebook is located in a different directory than `train.csv`, update the file path in Cell 1 inside `pd.read_csv(...)`.

---

## Deliverables
- **Interactive Notebook:** `Titanic_EDA_Task5.ipynb`
- **PDF Report:** `Titanic_EDA_Task5.pdf`

---

## Author
**Pranith**  
*Data Analytics Portfolio – Task 5: Exploratory Data Analysis (EDA)*