# Walk-Run Classification Using Machine Learning

## Project Overview
This project focuses on classifying human physical activity as Walking or Running using machine learning techniques. The model analyzes motion-related features from the dataset and predicts whether the activity performed is walking or running.

This type of classification system is commonly used in fitness trackers, smartwatches, and health monitoring applications.

## Objectives
- Build a machine learning model to classify walking and running activities.
- Analyze motion data and identify patterns.
- Compare multiple machine learning algorithms.
- Select the best performing model based on evaluation metrics.

## Dataset
The dataset contains motion-based features representing human physical activity.

Example features may include:
- Acceleration values
- Motion intensity
- Sensor readings

Target variable:
- Activity
  - Walk
  - Run

## Technologies Used
- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn
- LightGBM

## Machine Learning Models Used
The following models were tested:

- Logistic Regression
- Random Forest Classifier
- Support Vector Machine (SVM)
- Gradient Boosting
- LightGBM

LightGBM provided the best performance for this project due to its efficiency and strong predictive capability.

## Model Evaluation Metrics
The models were evaluated using:

- Accuracy
- Precision
- Recall
- F1 Score
- Confusion Matrix

## Project Workflow
1. Data Collection
2. Data Preprocessing
3. Exploratory Data Analysis
4. Feature Selection
5. Model Training
6. Model Evaluation
7. Prediction

## Installation
To run this project locally, install the required libraries:

pip install pandas numpy scikit-learn matplotlib seaborn lightgbm

## Usage
Clone the repository:

git clone https://github.com/your-username/walk-run-classification.git

Navigate to the project directory and run the Python script or Jupyter Notebook.

## Results
The LightGBM model achieved the best accuracy compared to other models, making it suitable for classifying walking and running activities.

## Future Enhancements
- Use deep learning models for improved performance.
- Deploy the model as a web application.
- Integrate with wearable devices for real-time prediction.
- Use larger and more complex datasets.

## Author
Krishna Teja  
B.Tech – Artificial Intelligence and Machine Learning
