# Disease Prediction Toolkit: Building and Evaluating ML Models

## Project Description
This project aims to predict the presence of heart disease in patients based on various clinical factors. A machine learning toolkit was developed by training and evaluating several classification models on a real-world health dataset. The goal was to identify the most accurate and reliable model for this diagnostic task, with a special focus on minimizing missed diagnoses (False Negatives).

## Dataset
The dataset used for this project is the "Heart Disease UCI" dataset, sourced from Kaggle. It contains patient data across 14 clinical attributes.
- **Link to Dataset**: [https://www.kaggle.com/datasets/redwankarimsony/heart-disease-data](https://www.kaggle.com/datasets/redwankarimsony/heart-disease-data)

## Project Workflow
1.  **Environment Setup**: Configured Google Colab and connected to the Kaggle API for reproducible data access.
2.  **Data Cleaning & Preprocessing**: Addressed significant missing values, corrected clinically impossible zero values (e.g., cholesterol of 0), and converted the target variable into a binary format (0 for No Disease, 1 for Has Disease).
3.  **Feature Engineering**: Transformed categorical features (e.g., 'sex', 'cp') into a numerical format using one-hot encoding to make them suitable for machine learning models.
4.  **Model Training**: Trained and evaluated three different classification models: Logistic Regression, a default Random Forest, and a tuned Random Forest.
5.  **Hyperparameter Tuning**: Optimized the Random Forest model using `GridSearchCV` to find the best settings, specifically tuning to maximize the recall score and reduce false negatives.

## Model Performance
Three models were evaluated. The Optimized Random Forest was selected as the final model due to its superior balance of accuracy and recall.

| Metric                | Logistic Regression | Default Random Forest | **Optimized Random Forest** |
|-----------------------|---------------------|-----------------------|-----------------------------|
| **Accuracy** | 79.9%               | 79.4%                 | **81.5%** |
| **False Negatives** | 14                  | 18                    | **14** |
| **Recall (Has Disease)** | 0.86                | 0.82                  | **0.86** |

## Conclusion
The final, optimized Random Forest model provides the best performance with an overall accuracy of **81.5%**. Most importantly, it successfully identifies **86%** of patients with heart disease (Recall), matching the best score on our primary medical objective while being more accurate overall. This project successfully demonstrates a complete, end-to-end machine learning workflow for a challenging real-world medical problem.

## How to Use
1.  Download the `Heart_Disease_Prediction.ipynb` file and the dataset.
2.  Upload the notebook to Google Colab.
3.  Ensure you have your `kaggle.json` API key ready for upload when prompted by the notebook to download the data.
4.  Run the cells sequentially from top to bottom to reproduce the cleaning, training, and evaluation process.