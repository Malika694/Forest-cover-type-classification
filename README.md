# 🌲 Forest Cover Type Classification

This project is part of a machine learning internship task, where the goal is to predict the **forest cover type** (categorical classes) from cartographic variables using a supervised learning approach.

## 📌 Project Overview

* **Objective**: Classify different forest cover types based on provided features.
* **Dataset**: Forest Cover Type dataset (from UCI / Kaggle).
* **Algorithm Used**: Random Forest Classifier.
* **Evaluation Metrics**: Classification Report, Confusion Matrix.

## 🛠️ Steps in the Project

1. **Import Libraries**

   * pandas, numpy, matplotlib, seaborn
   * scikit-learn (train\_test\_split, RandomForestClassifier, metrics, preprocessing)

2. **Load the Dataset**

   * Read the CSV file (compressed inside `.zip`).

3. **Data Exploration**

   * Shape of dataset
   * Unique target classes
   * Class distribution

4. **Feature Engineering**

   * Separate features `X` and target `y`
   * Standardize features using `StandardScaler`

5. **Model Training**

   * Train-Test split (80/20)
   * Train a **Random Forest Classifier**

6. **Model Evaluation**

   * Classification report (precision, recall, f1-score)
   * Confusion matrix heatmap

## 📊 Results

* The Random Forest Classifier achieved good performance across multiple classes.
* Classification metrics and confusion matrix are displayed in the notebook.

## 🚀 How to Run the Project

1. Clone the repository:

   ```bash
   git clone https://github.com/yourusername/forest-cover-type-classification.git
   cd forest-cover-type-classification
   ```

2. Install required dependencies:

   ```bash
   pip install -r requirements.txt
   ```

3. Run the Jupyter Notebook:

   ```bash
   jupyter notebook Task_3_Forest_Cover_Type_Classification.ipynb
   ```

## 📦 Requirements

* Python 3.8+
* pandas
* numpy
* matplotlib
* seaborn
* scikit-learn

Install them via:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```

## 📌 Future Improvements

* Try other ML algorithms (e.g., XGBoost, LightGBM).
* Hyperparameter tuning with GridSearchCV.
* Feature importance analysis.

---

📍 **Author**: Malaika
🔗 Internship Task – Applied Machine Learning
