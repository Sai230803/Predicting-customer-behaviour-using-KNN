# Predicting-customer-behaviour-using-KNN
This project implements the **K-Nearest Neighbors (KNN)** algorithm to make predictions based on similarity between data points.   KNN is a simple and effective **supervised machine learning algorithm** used for **classification and regression** tasks.

The project demonstrates data preprocessing, model training, prediction, and evaluation using Python.

---

## 🎯 Objective
- Understand the working of the KNN algorithm  
- Apply KNN to a real dataset  
- Analyze model performance for different values of **K**  

---

## 🛠️ Technologies Used
- Python  
- Jupyter Notebook  
- Pandas  
- NumPy  
- Matplotlib  
- Scikit-learn  

---

## 📂 Project Structure   
├── KNN.ipynb   
├── dataset.csv   
├── README.md   
 
---

## 📊 Dataset Description   
- The dataset contains multiple numerical features used to measure similarity.   
- No missing values after preprocessing.   
- Feature scaling is applied to improve distance-based calculations.   

---

## 🔍 Methodology   
1. Load and explore the dataset     
2. Perform data cleaning and preprocessing     
3. Apply feature scaling     
4. Split data into training and testing sets   
5. Train KNN model using different K values    
6. Make predictions  
7. Evaluate model performance  

---

## 🧠 KNN Algorithm Explanation   
KNN works by:   
- Calculating the distance between a test point and all training points     
- Selecting the **K nearest neighbors**     
- Making predictions based on majority vote (classification) or average value (regression)

Distance metric used:   
-   Euclidean Distance   

---

## 📈 Model Evaluation   
- Accuracy / Error metrics are used to evaluate performance   
- Performance varies with different K values   
- Optimal K gives better generalization and avoids overfitting   

---

## 📊 Results & Insights   
- Smaller K values may lead to overfitting     
- Larger K values smooth predictions but may reduce accuracy     
- Feature scaling significantly improves model performance  

---

## 🚀 How to Run the Project   
1. Clone the repository:   
   ```bash
   git clone https://github.com/Sai230803/your-knn-project.git
2. Navigate to the project directory:   
  cd your-knn-project

3. Open the notebook:   
jupyter notebook KNN.ipynb

-----
🎓 Learning Outcomes   
* Strong understanding of distance-based algorithms
* Hands-on experience with KNN implementation
* Improved skills in data preprocessing and model evaluation   
---
👤 Author   
N Sai Pranadeep   
Data Science and Machine Learning
