# Task 3: Pandas Data Analysis

## Project Overview
This repository contains my submission for **Task 3**, which focuses on building foundational and practical data analysis skills using **pandas**.

The task is divided into two parts:

---

## Part 1: Custom Dataset Creation
In this notebook, I created my own dataset using a Python dictionary and converted it into a pandas DataFrame.

### Requirements completed:
- Created a dataset of my choice
- Included **5 columns (features)**
- Included **15 rows**
- Assigned a **custom index**

Notebook:
- `notebooks/part1_custom_dataset.ipynb`

---

## Part 2: Titanic Dataset Analysis
In this notebook, I worked with the Titanic dataset and performed the following steps:

### 1. Data Exploration
- Viewed the first rows using `.head()`
- Inspected data types and missing values using `.info()`
- Generated summary statistics using `.describe()`

### 2. Data Cleaning
- Filled missing values in **Age** using the **median**
- Filled missing values in **Embarked** using the **mode**
- Dropped the **Cabin** column
- Removed duplicate rows

### 3. Data Analysis
Used `groupby()` to analyze:
- Survival rate by gender
- Survival rate by passenger class
- Average age per class
- Survival rate by age group

### 4. Data Filtering
Filtered:
- Female passengers who survived
- Children who survived
- First-class passengers with high survival probability

### 5. Insights
Key insights were extracted to answer:
- Who was more likely to survive?
- Did class affect survival?
- Were children prioritized?
- What combination had the highest survival rate?

Notebook:
- `notebooks/part2_titanic_analysis.ipynb`

Dataset:
- `data/dataset-2.csv`

---

## Tools Used
- Python
- Pandas
- Google Colab
- GitHub
- VS Code

---

## Key Findings from Titanic Analysis
- Female passengers had a much higher survival rate than male passengers
- First-class passengers were more likely to survive than lower-class passengers
- Children showed better survival outcomes than adults and seniors
- Female passengers in higher classes had the strongest survival advantage

---

## Author
**Betelhem Hailu**
git add README.md
git commit -m "readme added"
git branch -M main
git remote add origin https://github.com/BeteLhem401/DS-bootcamp-task3.git
git push -u origin main