# Obesity Prediction and Analysis

## 📌 Project Overview

This project focuses on analysing obesity-related data and developing a
machine learning classification model to predict obesity levels using
health, lifestyle, and demographic factors.

The Jupyter Notebook covers the end-to-end machine learning workflow,
including data preprocessing, exploratory data analysis (EDA), feature
engineering, model training, and performance evaluation.

## 🎯 Objectives

-   Explore factors associated with different obesity levels.
-   Clean and preprocess the dataset for machine learning.
-   Visualise distributions, patterns, and relationships in the data.
-   Prepare relevant features for classification.
-   Train machine learning models to predict obesity levels.
-   Evaluate model performance using suitable classification metrics.

## 📊 Dataset

The dataset contains health, lifestyle, and demographic information. The
available variables include:

-   Age
-   Gender
-   Height
-   Weight
-   Physical activity
-   Eating habits
-   Family history
-   Other lifestyle-related factors

### Target Variable

**Obesity Level Classification** --- the category representing an
individual's obesity level.

> Dataset details such as the exact number of records, column names,
> class labels, and data source should be added here once verified
> against the dataset used in the notebook.

## 🛠️ Technologies and Libraries

-   **Python** --- programming language
-   **Jupyter Notebook** --- interactive development environment
-   **Pandas** --- data manipulation and analysis
-   **NumPy** --- numerical operations
-   **Matplotlib** --- data visualisation
-   **Seaborn** --- statistical visualisation
-   **Scikit-learn** --- preprocessing, model training, and evaluation

## 🔍 Project Workflow

1.  **Data loading:** Import the dataset and inspect its structure.
2.  **Data cleaning:** Check for missing values, duplicates,
    inconsistent values, and data types.
3.  **Exploratory data analysis:** Examine feature distributions and
    relationships with obesity levels.
4.  **Preprocessing and feature engineering:** Encode categorical
    variables, scale numerical features where appropriate, and prepare
    the input features and target.
5.  **Model training:** Split the data into training and testing sets
    and train classification model(s).
6.  **Evaluation:** Assess predictions using appropriate classification
    metrics.

## 📂 Project Structure

``` text
Obesity-Prediction-and-Analysis/
├── Obesity.ipynb
├── dataset/
│   └── (add dataset file here)
├── images/
│   └── (add charts or screenshots here)
└── README.md
```

## 🚀 Getting Started

### 1. Clone the repository

``` bash
git clone <your-repository-url>
cd Obesity-Prediction-and-Analysis
```

### 2. Install dependencies

``` bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
```

### 3. Add the dataset

Place the dataset file inside the `dataset/` directory. Update the file
path in `Obesity.ipynb` if necessary.

### 4. Run the notebook

``` bash
jupyter notebook Obesity.ipynb
```

Run the notebook cells in order, from data loading through model
evaluation.

## 📈 Evaluation

Use metrics appropriate for a multi-class classification task, where
applicable:

-   Accuracy
-   Precision
-   Recall
-   F1-score
-   Confusion matrix

The actual model names, metric values, and results should be documented
here after confirming the notebook's outputs. No performance figures are
assumed in this README.

## 📌 Notes

-   This project is intended for educational and analytical purposes.
-   Model predictions are not a medical diagnosis and should not be used
    as a substitute for professional healthcare advice.
-   Associations identified in the dataset do not necessarily imply
    causation.

## 👤 Author

**Piyush Sharma**

Add your GitHub profile, contact details, and project links here.
