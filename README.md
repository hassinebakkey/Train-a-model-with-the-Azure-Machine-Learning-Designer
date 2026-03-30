# Diabetes Classification Model - Azure Machine Learning Designer

## Overview

This project implements a machine learning pipeline using **Azure Machine Learning Designer** to classify and predict diabetes cases. The pipeline compares two classification algorithms to identify the best-performing model for diabetes prediction.

## Objective

Build and evaluate machine learning models to accurately classify patients with and without diabetes, enabling data-driven healthcare decision-making.

## Architecture

The pipeline follows a structured data science workflow:

```
Data Preparation → Data Cleaning → Normalization → Model Training → Model Evaluation
```

**Pipeline Components:**
1. **Data Source**: Diabetes dataset from the diabetes-folder
2. **Data Cleaning**: Remove Empty Rows component eliminates incomplete records
3. **Feature Normalization**: Normalize Numerical Columns standardizes feature values
4. **Model Training**: Two classification algorithms trained in parallel for comparison
5. **Evaluation**: Performance metrics generated for both models

## Models Comparison

### Model Performance Metrics

| Model | Accuracy | AUC |
|-------|----------|-----|
| **Decision Tree Classifier** | **0.8883** | **0.8749** |
| Logistic Regression Classifier | 0.7740 | 0.8485 |

**Winner**: Decision Tree Classifier provides superior accuracy (88.83%) while maintaining strong AUC performance (0.8749), making it the recommended model for diabetes classification in this scenario.

## Key Findings

- **Decision Tree Model** outperforms Logistic Regression with an ~11% accuracy improvement
- Strong AUC scores from both models indicate good discriminative ability
- The streamlined pipeline demonstrates Azure ML Designer's effectiveness for rapid model prototyping and comparison

## Technologies Used

- **Azure Machine Learning Designer**: No-code ML workflow orchestration
- **Azure ML Compute Cluster**: Scalable training infrastructure
- **Classification Algorithms**: Decision Tree, Logistic Regression
- **Data Processing**: Feature normalization and data validation

## Files & Scripts

- `train-decision-tree.py`: Decision Tree model training logic
- `train-logistic-regression.py`: Logistic Regression model training logic
- `normalize-data.py`: Feature normalization pipeline component
- `fix-missing-data.py`: Data cleaning and validation component
- `data/`: Input dataset directory
- `Pipeline.png`: Visual representation of the ML pipeline
- `Metrics.png`: Detailed performance metrics visualization

## How to Reproduce

1. Set up an Azure ML workspace with compute resources
2. Import the pipeline definition into Azure ML Designer
3. Use the diabetes dataset as input
4. Execute the pipeline to train both models
5. Compare metrics in the output dashboard

## Results & Outcomes

The project successfully demonstrates:
- Effective use of Azure ML Designer for model experimentation
- Data preprocessing best practices
- Systematic model comparison methodology
- Decision Tree as the optimal classifier for this diabetes prediction task

## Future Enhancements

- Feature engineering for improved model performance
- Hyperparameter tuning of top-performing model
- Cross-validation for robust evaluation
- Deployment to Azure ML endpoints for production inference

---

**Status**: ✅ Completed
**Last Updated**: March 2026
