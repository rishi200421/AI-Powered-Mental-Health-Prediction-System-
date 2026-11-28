# AI-Powered-Mental-Health-Prediction-System-

📌 Project Overview

This project focuses on analyzing student mental health data and developing a machine learning-based system to predict the Depression label using academic, personal, lifestyle, and mental health-related factors.

The project combines traditional machine learning algorithms, ensemble learning, a Multi-Layer Perceptron (MLP) neural network, and a Qwen Large Language Model (LLM) to create an interactive prediction assistant.

Users can describe their situation in natural language. The system extracts relevant information, processes the input, generates predictions using multiple machine learning models, and provides a simple explanation using an LLM.

Note: This is an educational machine learning project, not a clinically validated depression screening or diagnostic system.


🎯 Project Objectives

Analyze student mental health-related factors.

Understand the relationship between academic pressure, financial stress, sleep, lifestyle, and the Depression target.

Perform data cleaning and preprocessing.

Build and evaluate multiple machine learning classification models.

Develop a hybrid prediction approach using majority voting and an MLP neural network.

Integrate a Qwen LLM for natural-language input processing and user-friendly explanations.

Compare model performance using standard classification metrics.



📂 Dataset Information

The project uses the Student Depression Dataset.

Dataset details observed in the notebook:

Original dataset records: 27,901

Records remaining after missing-value removal: 27,898

Selected input features: 16

Encoded feature columns: 109


Features Used

The project uses the following features:

Gender

Age

City

Profession

Academic Pressure

Work Pressure

CGPA

Study Satisfaction

Job Satisfaction

Sleep Duration

Dietary Habits

Degree

Suicidal Thoughts History

Work/Study Hours

Financial Stress

Family History of Mental Illness

Target Variable: Depression

The target represents the Depression label in the dataset.


🛠️ Technologies and Libraries

Python

Pandas

NumPy

Matplotlib / Seaborn (where used for analysis)

Scikit-learn

Hugging Face Transformers

Qwen2.5-1.5B-Instruct

Jupyter Notebook / Google Colab


⚙️ Project Workflow

1. Data Loading and Exploration

Load the student depression dataset.

Inspect dataset structure, columns, data types, and descriptive statistics.

Examine missing values.

2. Data Preprocessing

Handle missing values by removing incomplete records.

Separate independent and dependent variables.

Convert categorical features using One-Hot Encoding.

Convert the target variable into binary values.

Apply feature scaling using StandardScaler.

3. Individual Machine Learning Models

Five machine learning algorithms are implemented:

Logistic Regression

Decision Tree Classifier

Random Forest Classifier

Linear Support Vector Machine (SVM)

K-Nearest Neighbors (KNN)

4. Hybrid Majority Voting Model

The five individual models contribute predictions to a majority voting approach.

At least three out of five models must predict class 1 for the majority voting result to be class 1.

5. MLP Hybrid Model

A Multi-Layer Perceptron (MLP) neural network is developed using:

Original scaled input features.

Predictions from the five individual machine learning models.

Majority voting prediction.

The MLP architecture uses two hidden layers:

First hidden layer: 64 neurons

Second hidden layer: 32 neurons

6. Model Evaluation

Stratified 5-Fold Cross-Validation is used to evaluate the upgraded MLP hybrid model.

The following evaluation metrics are calculated:

Accuracy

Precision

Recall

F1-Score

7. LLM Integration

The project integrates Qwen2.5-1.5B-Instruct through Hugging Face Transformers.

The LLM component:

Accepts natural-language descriptions.

Extracts relevant student information.

Requests missing information from the user.

Passes structured information to the trained machine learning models.

Generates a simple, supportive explanation of the model's output.


🏗️ System Architecture

Student Depression Dataset
          |
          v
 Data Cleaning and Preprocessing
          |
          v
    Feature Encoding
          |
          v
    Feature Scaling
          |
          v
  Five ML Classification Models
          |
          v
    Majority Voting
          |
          v
      MLP Hybrid Model
          |
          v
   Final Model Prediction
          |
          v
     Qwen2.5 LLM
          |
          v
 User-Friendly Explanation


🔮 Future Improvements

Implement proper out-of-fold predictions for the stacking model.

Compare all individual models and hybrid models using the same evaluation procedure.

Add confusion matrices, ROC curves, and feature importance analysis.

Improve hyperparameter tuning.

Develop a Streamlit or Flask web application.

Save trained models and preprocessing objects for easier deployment.

Improve natural-language input validation.

Evaluate the system on independent data.

Add explainable AI techniques such as SHAP.


⚠️ Disclaimer

This project is developed for academic and educational purposes only.

The machine learning output is an experimental prediction based on patterns in the supplied dataset. It is not a medical diagnosis, a clinically validated risk assessment, or a substitute for professional mental healthcare.

The Qwen LLM generates explanatory text and does not independently validate the machine learning prediction.
