# Maincrafts Data Science Internship – Task 3

## Mini Exploratory Data Analysis (EDA) – Titanic Dataset

This project is completed as part of the **Maincrafts Data Science with Python Internship – Task 3**.

The objective of this task is to perform a Mini Exploratory Data Analysis (EDA) on the Titanic dataset by cleaning the data, performing group-based analysis, and creating meaningful visualizations.

---

## 📌 Objectives

- Handle missing values using imputation.
- Clean and preprocess the Titanic dataset.
- Analyze survival rates based on different passenger groups.
- Create visualizations to identify patterns and relationships.
- Generate insights from the analysis.

---

## 🧹 Data Cleaning

The following data cleaning steps were performed:

- Missing values in the `Age` column were filled using the **mean Age**.
- The irrelevant `Cabin` column was removed.
- An `AgeGroup` feature was created to categorize passengers based on age.
- A `FamilySize` feature was created using:

```python
FamilySize = SibSp + Parch
## 👨‍💻 Author

**Aaron Abhishek**

Data Science Intern  
Maincrafts Technologies