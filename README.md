# K-Nearest Neighbors (KNN) Classification

This project demonstrates the implementation of the *K-Nearest Neighbors (KNN)* algorithm for classification using a *CSV dataset (Iris dataset)*.

---

## 📌 Objective

* Understand and implement *KNN classification*.
* Normalize features.
* Test different values of *K*.
* Evaluate the model using *accuracy* & *confusion matrix*.
* Visualize *decision boundaries* using two features.

---

## 📁 Dataset

Use the *Iris dataset in CSV format*.

Example columns:


sepal_length,sepal_width,petal_length,petal_width,Species


Replace the file path in the code if your CSV file name is different.

---

## 📦 Tools Used

* *Python*
* *Pandas*
* *NumPy*
* *Matplotlib*
* *Scikit-learn* (KNN, scaling, evaluation)

---

## 🚀 Steps Performed

### 1. Import Libraries

Import required libraries such as Pandas, NumPy, matplotlib, and scikit-learn modules.

### 2. Load Dataset

Load the Iris dataset from a CSV file using:


pd.read_csv("iris.csv")


### 3. Preprocessing

* Separate features and target.
* Normalize features using *StandardScaler*.

### 4. Train-Test Split

Split data into *70% training* and *30% testing* using:


train_test_split()


### 5. KNN Model

* Train KNN classifier using different *K values* (1, 3, 5, 7, 9).
* Compare accuracies to choose the best K.

### 6. Model Evaluation

* Compute *accuracy*.
* Plot *confusion matrix*.

### 7. Decision Boundary Plot

Visualize the decision boundary using two features (petal length & petal width).

---

## 🧪 Output You Will Get

* Accuracy for different K values
* Confusion matrix plot
* Decision boundary visualization

---

## ▶ Run the Program

Just run the full Python script in:

* VS Code
* PyCharm
* Jupyter Notebook
* Google Colab

Ensure the dataset is in the same folder or update the CSV path.

---

## 📄 Notes

* KNN requires scaling because it is a *distance-based* algorithm.
* Choosing K carefully is important for best accuracy.
* Decision boundaries are only visualized using *2 features*.

---

## ✔ Task Completed

This README provides everything needed to understand and run the KNN classification project.