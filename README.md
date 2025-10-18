# 📊 Traffic Situation Analyser

## 📘 Project Overview
The **Traffic Situation Analyser** project aims to analyze and predict traffic conditions — specifically whether the traffic is **Low**, **Normal**, **High**, or **Heavy**.

The dataset contains information from **3,000 time records** collected via camera surveillance.  
Each record includes details such as:

- **Time**  
- **Date**  
- **Day of the Week**  
- **Car Count**  
- **Bike Count**  
- **Bus Count**  
- **Truck Count**  
- **Total Vehicles**  
- **Traffic Situation**

---

## 🎯 Aim
To **predict the traffic situation** (Normal, Low, High, or Heavy) using **machine learning techniques** for better traffic management and planning.

---

## 🧠 Libraries Used

The following essential libraries were utilized for data manipulation, visualization, model building, and evaluation:

* **`numpy`**: Fundamental package for scientific computing and array operations.
* **`pandas`**: For data manipulation and analysis.
* **`seaborn`** & **`matplotlib.pyplot`**: For Exploratory Data Analysis (EDA) and visualization.
* **`sklearn.model_selection.train_test_split`**: To split the dataset into training and testing sets.
* **`sklearn.tree.DecisionTreeClassifier`**, **`plot_tree`**, **`export_text`**: For model training and visualization of the resulting decision tree.
* **`sklearn.metrics.ConfusionMatrixDisplay`** & **`score`**: For model performance evaluation.
* **'sklearn.preprocessing.LabelEncoder'** : to converting variable catagorical to countable numerical.

---

## 🛠️ Project Workflow

The project followed a systematic approach to model development:

1.  **Data Import and Initial Assessment**: Loading the dataset and examining its structure.
2.  **Exploratory Data Analysis (EDA)**: Identifying patterns, checking for missing values, and visualizing key feature distributions.
3.  **Data Splitting**: Dividing the cleaned data into training and testing sets.
4.  **Model Training**: Fitting the **Decision Tree Classifier** to the training data.
5.  **Feature Importance and Optimization**: Analyzing feature contributions and considering potential model traing
6.  **Model Evaluation**: Assessing performance using metrics like **accuracy score** and displaying the **confusion matrix**.


---
## Test Score
100%

---
## ⚙️ Model and Algorithm

### **Algorithm Used: Decision Tree Classifier** 🌳

* The machine learning model chosen for this prediction task is the **Decision Tree Classifier** from `scikit-learn`.
* The model is trained based on the **entropy** criterion, which measures the impurity or randomness of the data to guide the optimal splitting of nodes in the tree. This helps in building a tree that provides the most information gain at each split, leading to better classification of churn and non-churn customers.

---
## Link
**[check out on kaggle]->(https://www.kaggle.com/code/shreyanshkandu/traffic-situation)**
