# Customer Churn Prediction - Telco Dataset

## 📊 Project Overview

This project implements machine learning models to predict customer churn for a telecommunications company using the Telco Customer Churn dataset. The analysis includes comprehensive model evaluation, feature importance analysis using SHAP, and business insights to help reduce customer attrition.

## 🎯 Business Problem

Customer churn is a critical business metric for telecommunications companies. Predicting which customers are likely to leave allows companies to:
- Implement targeted retention strategies
- Reduce customer acquisition costs
- Improve customer lifetime value
- Enhance overall business profitability

## 📈 Key Findings

### Model Performance
- **XGBoost** achieved the best performance with:
  - Accuracy: 84.40%
  - AUC: 92.76%
  - F1 Score: 84.70%
  - Cross-validated AUC: 92.70% ± 0.49%

### Top Predictive Features
1. **Monthly Charges** (SHAP Importance: 1.3640) - High monthly charges may lead to higher churn
2. **Contract Type** (SHAP Importance: 1.1614) - Long-term contracts reduce churn risk
3. **Tenure** (SHAP Importance: 0.6704) - Customers with longer tenure are less likely to churn
4. **Total Charges** (SHAP Importance: 0.4055) - Cumulative billing impact
5. **Tech Support** (SHAP Importance: 0.3710) - Service quality indicator

## 🛠️ Technical Implementation

### Data Preprocessing
- Handled missing values in TotalCharges
- Applied Label Encoding to categorical variables
- Implemented SMOTE for class imbalance handling
- Split data into training (80%) and testing (20%) sets

### Models Evaluated
1. **Decision Tree Classifier**
2. **Random Forest Classifier**
3. **XGBoost Classifier**

### Evaluation Metrics
- Accuracy, Precision, Recall, F1-Score
- ROC-AUC with cross-validation
- Statistical significance testing (paired t-tests)
- SHAP-based feature importance analysis

## 📊 Model Performance Comparison

| Model | Accuracy | AUC | F1 Score | Precision | Recall | CV Mean AUC |
|-------|----------|-----|----------|-----------|--------|-------------|
| Decision Tree | 79.66% | 79.65% | 80.11% | 79.40% | 80.84% | 79.15% |
| Random Forest | 86.09% | 92.98% | 86.21% | 86.62% | 85.80% | 92.51% |
| **XGBoost** | **84.40%** | **92.76%** | **84.70%** | **84.18%** | **85.22%** | **92.70%** |

## 🎯 Business Recommendations

Based on the analysis, here are key recommendations to reduce customer churn:

### 1. Contract Strategy
- **Focus on long-term contracts**: Customers with longer contracts show significantly lower churn rates
- **Implement contract incentives**: Offer discounts for annual or biennial commitments

### 2. Pricing Strategy
- **Review monthly charges**: High monthly charges are the strongest predictor of churn
- **Implement tiered pricing**: Create more flexible pricing options for different customer segments

### 3. Customer Retention
- **Tenure-based rewards**: Implement loyalty programs for long-term customers
- **Proactive support**: Focus on tech support quality as it significantly impacts churn

### 4. Service Quality
- **Enhance tech support**: Improve technical support services
- **Bundle services**: Offer comprehensive service packages to increase switching costs

## 📁 Project Structure

```
telecom/
├── Untitled2123.ipynb          # Main analysis notebook
├── README.md                   # Project documentation
├── requirements.txt            # Python dependencies
└── data/                      # Dataset directory (not included)
    └── WA_Fn-UseC_-Telco-Customer-Churn.csv
```

## 🚀 Getting Started

### Prerequisites
- Python 3.7+
- Jupyter Notebook
- Required packages (see requirements.txt)

### Installation

1. Clone the repository:
```bash
git clone https://github.com/Moustafawzy/Moustafawzy-customer-churn-prediction-using-the-Telco-Customer-Churn-dataset.git
cd Moustafawzy-customer-churn-prediction-using-the-Telco-Customer-Churn-dataset
```

2. Install dependencies:
```bash
pip install -r requirements.txt
```

3. Download the dataset:
   - The Telco Customer Churn dataset can be found on Kaggle: [Telco Customer Churn](https://www.kaggle.com/datasets/blastchar/telco-customer-churn)
   - Place the CSV file in the `data/` directory

4. Run the analysis:
```bash
jupyter notebook Untitled2123.ipynb
```

## 📋 Dependencies

- numpy
- pandas
- matplotlib
- seaborn
- scikit-learn
- xgboost
- imbalanced-learn
- shap

## 🔍 Analysis Highlights

### Feature Importance Analysis
The SHAP analysis reveals that monthly charges and contract type are the most critical factors in predicting customer churn. This provides actionable insights for business strategy.

### Model Comparison
Statistical testing shows that both Random Forest and XGBoost significantly outperform Decision Trees, while there's no significant difference between Random Forest and XGBoost performance.

### Cross-Validation Results
All models show consistent performance across different data folds, indicating robust model generalization.

## 📞 Contact

For questions or collaboration opportunities, please reach out through GitHub or LinkedIn.

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

---

**Note**: This analysis is based on the Telco Customer Churn dataset and provides insights for telecommunications companies. Results may vary based on specific business contexts and data characteristics. 