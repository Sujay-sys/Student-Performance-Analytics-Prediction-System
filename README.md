# Student Performance Factors - Data Cleaning & Prediction

A comprehensive data cleaning and machine learning project that processes student performance data, handles missing values, and builds a logistic regression model to predict student grades.

## 📋 Project Overview

This project demonstrates a complete data science workflow:
- **Data Loading**: Reads messy CSV data with missing values
- **Data Cleaning**: Removes duplicates, handles missing values, cleans column names
- **Feature Engineering**: One-hot encoding for categorical variables
- **Model Training**: Logistic regression classification model
- **Evaluation**: Accuracy metrics and confusion matrix visualization

## 📊 Dataset: StudentPerformanceFactors.csv

The dataset contains 25 student records with the following features:

| Column | Description |
|--------|-------------|
| StudyHours | Number of hours spent studying |
| Attendance | Attendance percentage (0-100) |
| GPA | Grade Point Average |
| PreviousScore | Previous exam score |
| ParticipationLevel | Class participation (High/Medium/Low) |
| TeacherRating | Teacher's rating (Good/Average/Poor) |
| FinalGrade | Target variable (Pass/Fail) |

### Data Quality Issues Included:
- ❌ **Missing values** in GPA, PreviousScore, and Attendance columns
- ❌ **Duplicate rows** for testing deduplication
- ❌ **Extra whitespace** in column names
- ❌ **Categorical variables** requiring encoding

## 🧹 Data Cleaning Operations

The `main.py` script performs:

1. **Remove Duplicates**: Eliminates duplicate rows
2. **Handle Missing Values**: Drops rows with NaN values
3. **Clean Column Names**: Strips leading/trailing whitespace
4. **Categorical Encoding**: Converts categorical features to numeric using one-hot encoding
5. **Feature Scaling**: Standardizes numerical features for model training

## 🤖 Machine Learning Pipeline

- **Train-Test Split**: 80% training, 20% testing
- **Algorithm**: Logistic Regression
- **Metric**: Accuracy score
- **Visualization**: Confusion matrix heatmap

## 📈 Results

The model outputs:
- Accuracy score on test data
- Confusion matrix showing true positives, false positives, true negatives, and false negatives
- Visual heatmap of the confusion matrix

## 🚀 Usage

### Prerequisites
```bash
pip install pandas scikit-learn matplotlib seaborn
```

### Run the Project
```bash
python main.py
```

### Expected Output
- Console output displaying model accuracy
- Confusion matrix visualization plot

## 📁 Project Structure

```
data cleaning/
├── main.py                          # Main script with data cleaning & ML pipeline
├── StudentPerformanceFactors.csv   # Raw dataset with missing values
└── README.md                        # This file
```

## 🔧 Technologies Used

- **Python 3.x**
- **Pandas** - Data manipulation and cleaning
- **Scikit-learn** - Machine learning model and preprocessing
- **Matplotlib & Seaborn** - Data visualization

## 📝 Key Features

✅ Complete data cleaning pipeline  
✅ Real-world missing data scenarios  
✅ End-to-end machine learning workflow  
✅ Model evaluation with confusion matrix  
✅ Professional visualization  

## 💡 Learning Outcomes

This project demonstrates:
- Handling missing values in datasets
- Data preprocessing and cleaning best practices
- Feature engineering with categorical variables
- Train-test splitting for model validation
- Binary classification with logistic regression
- Model performance evaluation and visualization

---

**Author**: Data Science Project  
**Date**: June 2026  
**Status**: Complete
