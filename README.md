# Exploratory Data Analysis (EDA) – Titanic Dataset

## Elevate Labs AI & ML Internship – Task 2

### Objective

The objective of this task is to perform **Exploratory Data Analysis (EDA)** on the Titanic dataset to understand the data using descriptive statistics and visualizations. The analysis helps identify patterns, relationships, trends, and anomalies before building Machine Learning models.

---

## Dataset

* **Dataset Name:** Titanic Dataset
* **Source:** Kaggle Titanic Dataset
* **File Used:** `Titanic_Cleaned.csv`

---

## Technologies Used

* Python
* Jupyter Notebook (Anaconda)
* Pandas
* NumPy
* Matplotlib
* Seaborn

---

## Project Workflow

1. Imported required libraries.
2. Loaded the cleaned Titanic dataset.
3. Explored the dataset using:

   * `head()`
   * `info()`
   * `shape`
   * `describe()`
4. Generated summary statistics.
5. Created histograms for numerical features.
6. Created boxplots to detect outliers.
7. Generated a correlation heatmap.
8. Created a pairplot to study feature relationships.
9. Performed survival analysis using visualizations.
10. Drew observations and conclusions from the analysis.

---

## Visualizations Created

* Histogram of Age
* Histogram of Fare
* Boxplot of Age
* Boxplot of Fare
* Correlation Heatmap
* Pairplot
* Survival Count Plot
* Survival by Gender
* Survival by Passenger Class

---

## Key Observations

* Most passengers were between 20 and 40 years of age.
* Fare distribution was right-skewed.
* Female passengers had a higher survival rate than male passengers.
* First-class passengers survived more often than second- and third-class passengers.
* Most numerical features showed weak to moderate correlation.
* The dataset is clean and suitable for Machine Learning tasks.

---

## Folder Structure

```
EL_Task2_Exploratory_Data_Analysis/
│
├── Task2_EDA.ipynb
├── README.md
├── requirements.txt
├── data/
│   └── Titanic_Cleaned.csv
├── images/
└── outputs/
```

---

## Requirements

Install the required libraries using:

```bash
pip install -r requirements.txt
```

---

## How to Run

1. Clone this repository.
2. Open the project in Jupyter Notebook.
3. Run all cells in `Task2_EDA.ipynb`.
4. Review the generated visualizations and observations.

---

## Conclusion

This project demonstrates the complete Exploratory Data Analysis (EDA) process using the Titanic dataset. Various statistical techniques and visualizations were used to understand the data, identify relationships between features, and gain insights that will help in future Machine Learning model development.

---

## Internship Information

**Program:** Elevate Labs AI & ML Internship

**Task:** Task 2 – Exploratory Data Analysis (EDA)
