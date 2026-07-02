# Student Performance Analysis

This project explores student academic performance using Python, Pandas, NumPy, and Matplotlib. It focuses on analyzing subject-wise marks, calculating performance metrics, and visualizing trends through Exploratory Data Analysis (EDA).

## Project Overview

The objective of this project is to analyze students' marks in Mathematics, Science, and English to understand overall academic performance. The project includes data inspection, feature engineering, statistical analysis, and data visualization to identify meaningful patterns and insights.

## Dataset

The dataset contains the following columns:

| Column | Description |
|--------|-------------|
| Name | Student Name |
| Math | Mathematics Marks |
| Science | Science Marks |
| English | English Marks |

During the analysis, the following features were created:

- Total Marks
- Percentage
- Grade
- Result
- Rank

## Project Workflow

1. Import required libraries
2. Load the dataset
3. Inspect and clean the data
4. Perform feature engineering
5. Explore the dataset using descriptive statistics
6. Create visualizations
7. Extract insights
8. Summarize findings

## Analysis Performed

- Dataset inspection
- Missing value analysis
- Descriptive statistics
- Subject-wise average marks
- Grade distribution
- Student ranking
- Top 3 performers
- Hardest subject analysis
- Percentage distribution
- Box plot analysis

## Visualizations

The notebook includes the following visualizations:

- Subject-wise Average Marks
- Grade Distribution
- Percentage Distribution
- Marks Box Plot
- Subject Performance Comparison

## Key Insights

- Students were ranked based on their total marks.
- Sameer achieved the highest score with **270 marks (90%)**.
- The top three students performed consistently well across all subjects.
- English had the lowest average marks (**64.17**), making it the most challenging subject in this dataset.
- Most students obtained grades between **B** and **C**.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Jupyter Notebook

## Project Structure

```
Student-Performance-Analysis/
│
├── data/
│   └── students_dataset.csv
│
├── notebook/
│   └── student_performance_analysis.ipynb
│
├── images/
│   ├── average_marks.png
│   ├── grade_distribution.png
│   ├── percentage_distribution.png
│   ├── marks_boxplot.png
│   └── subject_trend.png
│
├── README.md
├── requirements.txt
├── .gitignore
└── LICENSE
```

## Getting Started

Clone the repository:

```bash
git clone https://github.com/m0h4mmedio/Student-Performance-Analysis.git
```

Install the required libraries:

```bash
pip install -r requirements.txt
```

Open the notebook:

```bash
jupyter notebook
```
