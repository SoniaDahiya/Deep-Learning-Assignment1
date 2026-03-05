# Neural Network–Based Credit Risk Prediction Using MLP

## Overview

This project implements a **Multi-Layer Perceptron (MLP) neural network** for predicting loan default risk. It demonstrates the application of deep learning techniques to financial data analysis and binary classification problems.

### Project Purpose

The project aims to build a predictive model that can accurately determine whether a loan applicant is likely to default on their loan, based on various borrower and loan-related attributes. This type of model is valuable for financial institutions in making informed loan approval decisions and managing credit risk.

### Dataset

The project uses the **Loan Default Dataset** containing comprehensive financial information including:
- Credit scores and credit history
- Income levels
- Loan amounts and interest rates
- Property values
- Borrower demographics
- Loan terms and conditions

The dataset contains approximately 148,000 records with 33 features, where the target variable indicates whether a loan defaulted (Status = 1) or not (Status = 0).

### Methodology

The project follows a structured deep learning workflow:

1. **Data Preprocessing**
   - Removal of irrelevant features (ID columns)
   - Handling missing values using median for numerical and mode for categorical features
   - One-Hot Encoding for categorical variables
   - Feature standardization using StandardScaler

2. **Model Architecture**
   - Multi-Layer Perceptron with two hidden layers (64 and 32 neurons)
   - ReLU activation functions in hidden layers
   - Sigmoid activation function in output layer for binary classification
   - Binary Cross-Entropy loss function
   - Adam optimizer

3. **Training and Evaluation**
   - 80-20 train-test split
   - Training over 20 epochs
   - Performance evaluation using accuracy, precision, recall, F1-score, and confusion matrix

### Results

The model achieves exceptional performance with approximately **99.85% accuracy** on the test dataset, demonstrating that deep learning approaches are highly effective for credit risk prediction tasks when properly implemented with appropriate preprocessing and model design.

### Project Structure

```
Deep-Learning-Assignment1/
├── dataset/
│   └── Loan_Default.csv
├── notebook/
│   └── Assignment1.ipynb
└── report/
```

### Student Information

- **Name**: Sonia
- **Roll Number**: 2501940032
- **Course**: MCA (AI & ML)
- **Subject**: Introduction to Deep Learning

---

This project demonstrates the practical application of neural networks in financial risk assessment and showcases the complete machine learning pipeline from data preprocessing to model evaluation.
