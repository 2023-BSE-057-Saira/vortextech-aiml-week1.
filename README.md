# Week 1 - Data Cleaning and Exploratory Data Analysis

## AI & ML Internship – Vortex Tech

### Project Overview

This project is part of the **Vortex Tech AI & ML Internship (Week 1)**. The objective of this task is to perform data cleaning and exploratory data analysis (EDA) on a real-world dataset using Python and Pandas.

The project demonstrates the essential preprocessing steps required before applying machine learning algorithms.

---

## Objective

The main objectives of this project are to:

* Load a real-world dataset using Pandas.
* Identify missing values, duplicate rows, and incorrect data types.
* Clean the dataset using appropriate preprocessing techniques.
* Generate summary statistics.
* Visualize the data using charts.
* Prepare the dataset for future machine learning tasks.

---

## Dataset

**Dataset Name:** Titanic Dataset

The dataset contains information about passengers aboard the Titanic, including:

* Passenger ID
* Survival Status
* Passenger Class
* Name
* Gender
* Age
* Ticket Information
* Fare
* Cabin
* Embarkation Port

Dataset Source:
https://www.kaggle.com/datasets/yasserh/titanic-dataset

---

## Technologies Used

* Python
* Jupyter Notebook
* Pandas
* Matplotlib
* Seaborn

---

## Project Workflow

1. Import required libraries.
2. Load the dataset.
3. Explore dataset structure.
4. Check missing values.
5. Check duplicate records.
6. Handle missing values.
7. Remove duplicate rows.
8. Verify data types.
9. Generate summary statistics.
10. Create visualizations.
11. Save the cleaned dataset.

---

## Data Cleaning Performed

* Filled missing values in the **Age** column using the median.
* Filled missing values in the **Embarked** column using the mode.
* Removed the **Cabin** column due to a large number of missing values.
* Removed duplicate rows.
* Verified data types for all columns.

---

## Summary Statistics

The notebook includes:

* Mean
* Median
* Descriptive Statistics
* Value Counts

---

## Visualizations

The following visualizations were created:

* Histogram of Passenger Age Distribution
* Bar Chart of Passenger Gender Distribution

---

## Project Structure

```
Week1_AI_ML/
│
├── Titanic-Dataset.csv
├── Week1_DataCleaning_Titanic.ipynb
├── Cleaned_Titanic.csv
└── README.md
```

---

## How to Run

### 1. Clone the Repository

```bash
git clone https://github.com/yourusername/vortextech-aiml-week1.git
```

### 2. Install Required Libraries

```bash
pip install pandas matplotlib seaborn notebook
```

### 3. Open the Notebook

```bash
jupyter notebook
```

Open:

```
Week1_DataCleaning_Titanic.ipynb
```

Run all cells from top to bottom.

---

## Results

The dataset was successfully cleaned and analyzed.

* Missing values were handled.
* Duplicate records were removed.
* Data quality was improved.
* Summary statistics were generated.
* Visualizations helped understand the distribution of important features.

---

## Conclusion

This project demonstrates the fundamental steps involved in data preprocessing and exploratory data analysis. Clean and well-understood data is essential for building accurate machine learning models, and this notebook provides a strong foundation for future AI and ML projects.

---

## Author

**Name:** *Saira Ejaz*

**AI & ML Internship**

**Vortex Tech – 2026**
