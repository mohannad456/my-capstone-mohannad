# Student Capstone Project Report
**Course:** Machine Learning, Deep Learning & NLP Applications  
**Bootcamp Programme:** Tuwaiq Academy  

## 1. Introduction
For my capstone project, I selected the Titanic survival dataset (`train.csv`) from the official project options. The main goal of this project is to build a complete machine-learning pipeline to predict passenger survival based on personal and demographic characteristics, such as age, gender, and ticket class.

## 2. Dataset Description
The dataset contains information about various passengers on the Titanic. It includes numerical features like Age, SibSp (siblings/spouses aboard), Parch (parents/children aboard), and Fare, as well as categorical features like Sex and Embarked. During the exploratory data analysis, I checked for class balance and found that approximately 61.6% of the passengers did not survive, while 38.3% survived. Since the data shows a mild class imbalance, evaluating multiple metrics like Accuracy and F1-Score is essential for a reliable analysis.

## 3. Models Used
In the first phase of the project, I implemented three traditional machine learning algorithms to build a baseline classification pipeline: Logistic Regression, Random Forest Classifier, and K-Nearest Neighbors (KNN). To prepare the data cleanly, missing values in 'Age' were filled using the median, and 'Embarked' missing values were filled using the mode. Categorical columns were transformed using label encoding, and all numerical traits were normalized using a standard scaler to ensure consistency and avoid any data leakage.

## 4. Neural Network
In the second phase, I constructed a Deep Learning sequential model using Keras to see if a neural network could capture more complex patterns. The network architecture consists of fully connected Dense layers with ReLU activation functions. To actively prevent overfitting, I integrated Dropout layers (30% and 20%) into the architecture. The model was compiled with the Adam optimizer and trained over 20 epochs. I utilized a separated validation set during the training loop to monitor performance stability.

## 5. Results & Comparison
After testing all models on the unseen evaluation split, the compiled results showed that the traditional Random Forest Classifier and the Multi-Layer Perceptron Neural Network both achieved strong, competitive performance. Random Forest performed exceptionally well due to its robust ensemble tree structure on tabular data. The Neural Network proved highly capable of matching this accuracy because the embedded Dropout regularization effectively kept the model from overfitting on a smaller dataset.

## 6. What I Learned
This capstone experience taught me that structured data engineering—such as proper missing data imputation and scaling without causing data leakage—is just as crucial as model selection. Additionally, I discovered that while deep neural networks offer incredible architecture flexibility, traditional algorithms like Random Forest remain remarkably reliable, powerful, and computationally faster when dealing with smaller tabular datasets.