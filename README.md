

# Student Performance Analysis

## Project Overview

This project analyzes student performance data to identify factors that influence academic achievement. The dataset contains demographic, social, and educational attributes of students, along with their scores in different subjects.

The goal is to explore relationships between student characteristics and academic performance using data analysis and visualization techniques.

---

## Dataset Description

The dataset contains the following features:

| Feature                     | Description                                       |
| --------------------------- | ------------------------------------------------- |
| gender                      | Student gender (Male/Female)                      |
| race/ethnicity              | Student ethnic group classification               |
| parental level of education | Highest education level completed by parents      |
| lunch                       | Type of lunch received (Standard/Free or Reduced) |
| test preparation course     | Completion status of test preparation course      |
| math score                  | Score obtained in Mathematics                     |
| reading score               | Score obtained in Reading                         |
| writing score               | Score obtained in Writing                         |

---

## Project Objectives

* Understand the distribution of student scores.
* Analyze the impact of gender on academic performance.
* Examine the relationship between parental education and student achievement.
* Investigate the effect of lunch type on performance.
* Evaluate whether completing a test preparation course improves scores.
* Identify correlations among Math, Reading, and Writing scores.
* Generate insights through visualizations and statistical analysis.

---

## Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn
* Jupyter Notebook

---

## Project Structure

```text
Student-Performance-Analysis/
│
├── data/
│   └── StudentsPerformance.csv
│
├── notebooks/
│   └── Student_Performance_Analysis.ipynb
│
├── images/
│   └── visualizations
│
├── README.md
│
└── requirements.txt
```

---

## Data Preprocessing

The following preprocessing steps were performed:

1. Loaded the dataset using Pandas.
2. Checked for missing values.
3. Verified data types.
4. Encoded categorical variables when necessary.
5. Performed exploratory data analysis (EDA).
6. Created visualizations for better understanding.

---

## Exploratory Data Analysis

The analysis includes:

* Distribution of Math, Reading, and Writing Scores
* Gender-wise Performance Comparison
* Parental Education Analysis
* Lunch Type vs Student Scores
* Test Preparation Course Impact
* Correlation Heatmap
* Subject-wise Performance Analysis

---

## Key Findings

* Students who completed the test preparation course generally scored higher.
* Reading and Writing scores show a strong positive correlation.
* Students with highly educated parents tend to perform better on average.
* Lunch type appears to have an influence on academic performance.
* Gender-based differences exist across certain subjects.

---

## Visualizations

The project includes:

* Histograms
* Box Plots
* Bar Charts
* Count Plots
* Heatmaps
* Pair Plots

These visualizations help uncover patterns and trends within the dataset.

---

## Future Enhancements

* Build predictive models for student performance.
* Implement classification algorithms to predict score categories.
* Develop an interactive dashboard using Tableau or Power BI.
* Perform feature importance analysis using machine learning models.

---

## Conclusion

This project provides valuable insights into the factors affecting student academic performance. Through exploratory data analysis and visualization, it helps educators and researchers better understand how demographic and educational variables influence student outcomes.
