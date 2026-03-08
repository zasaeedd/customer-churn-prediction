# Customer Churn Prediction

## Project Overview

This project builds machine learning models to predict customer churn in the telecommunications industry. The goal is to identify customers who are likely to leave the service so that retention strategies can be applied proactively.

## Table of Contents

- [Dataset](#dataset)
- [Project Structure](#project-structure)
- [Installation](#installation)
- [Data Preprocessing](#data-preprocessing)
- [Models Used](#models-used)
- [Results](#results)
- [Key Metrics](#key-metrics)
- [Usage](#usage)
- [Authors](#authors)

## Dataset

- **Source**: [Telco Customer Churn Dataset from Kaggle](https://www.kaggle.com/datasets/blastchar/telco-customer-churn)
- **Description**: A dataset containing customer account information and churn status from a telecommunications company
- **Features**: Customer demographics, account information, services subscribed, and charges
- **Target Variable**: Churn (whether the customer left the service or not)

## Project Structure

The project is organized as follows:

- **Data Loading and Exploration**: Import libraries, load dataset, and analyze initial data distribution
- **Data Preprocessing**: Handle missing values, convert data types, encode categorical variables, and normalize features
- **Feature Engineering**: One-hot encoding for multi-category columns and label encoding for binary features
- **Model Building**: Train multiple classification models
- **Model Evaluation**: Compare model performance using various metrics and visualizations

## Installation

### Prerequisites

- Python 3.x
- Required Libraries:
  - pandas
  - numpy
  - matplotlib
  - seaborn
  - scikit-learn
  - xgboost

### Setup

1. Clone or download the project files
2. Install required packages:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn xgboost
```

3. Update the dataset path in the notebook (currently set to Google Drive path for Colab)

## Data Preprocessing

### Key Steps:

1. **Data Type Conversion**: Convert 'TotalCharges' from object to numeric type
2. **Missing Value Handling**: Fill missing values in 'TotalCharges' using mean imputation
3. **Feature Encoding**:
   - Binary columns: Label encoded (Yes/No, Male/Female)
   - Multi-category columns: One-hot encoded
4. **Feature Scaling**: MinMaxScaler applied to normalize numerical features (tenure, MonthlyCharges, TotalCharges)
5. **Train-Test Split**: 70-30 split with stratification to maintain class distribution

## Models Used

The following classification models were trained and compared:

1. **Logistic Regression**
   - Linear model with class weight balancing
   - Fast training and interpretable results

2. **Decision Tree Classifier**
   - Tree-based model with class weight balancing
   - Good for capturing non-linear relationships

3. **Random Forest Classifier**
   - Ensemble model combining multiple decision trees

4. **Gradient Boosting (XGBoost)**
   - Advanced ensemble method with sequential error correction
   - Best for capturing complex patterns

5. **Tuned Random Forest**
   - Random Forest optimized using GridSearchCV
   - Hyperparameters tuned based on ROC-AUC score

## Results

### Model Performance Comparison

| Model               | Accuracy | Precision | Recall   | F1-Score | ROC-AUC  |
| ------------------- | -------- | --------- | -------- | -------- | -------- |
| Decision Tree       | 0.730241 | 0.492007  | 0.493761 | 0.492883 | 0.653345 |
| Random Forest       | 0.785140 | 0.618102  | 0.499109 | 0.552268 | 0.816817 |
| Gradient Boosting   | 0.793185 | 0.639640  | 0.506239 | 0.565174 | 0.836718 |
| Tuned Random Forest | 0.771888 | 0.552457  | 0.741533 | 0.633181 | 0.841973 |
| Logistic Regression | 0.745386 | 0.513264  | 0.793226 | 0.623249 | 0.843436 |

### Best Performing Models

- **Logistic Regression** achieved the highest ROC-AUC score of **0.843436**, followed closely by **Tuned Random Forest** with **0.841973**
- **Logistic Regression** demonstrated excellent recall performance (0.793226), effectively identifying customers likely to churn
- **Gradient Boosting** showed the highest accuracy (0.793185) and precision (0.639640)

## Key Metrics

### Why These Metrics Were Chosen:

- **ROC-AUC Score**: Effectively separates churners from non-churners across different threshold values, providing a comprehensive performance assessment
- **Recall**: Critical for identifying actual churners; missing churners is costly for the business

### Interpretation:

- ROC-AUC scores range from 0.653 to 0.843, with Logistic Regression and Tuned Random Forest performing best
- Models rank churners above non-churners in the majority of cases
- Logistic Regression has the highest recall (0.793), meaning it identifies 79.3% of customers who will churn
- Gradient Boosting shows strong accuracy (0.793) and precision (0.640)
- Confusion matrices reveal the trade-off between false positives and false negatives for each model

## Usage

1. Open `project_term_ml.ipynb` in Jupyter Notebook or JupyterLab
2. Update the data path to point to your local dataset (if not using Google Colab)
3. Run cells sequentially to execute the analysis pipeline
4. Review visualizations and evaluation metrics

### Key Outputs:

- Data distribution plots
- Churn relationships with various features
- Model comparison metrics
- Confusion matrices for each model
- ROC curves for best performing models

## Authors

- **[zasaeed](https://github.com/zasaedd)** - Zainab Saeed
- **[noniAla](https://github.com/noniAla)** - Noora Waleed Alabbasi

---

## License

This project is open source and available under the MIT License.

## Acknowledgments

- Dataset source: [Kaggle - Telco Customer Churn](https://www.kaggle.com/datasets/blastchar/telco-customer-churn)
- Scikit-learn and XGBoost documentation for model implementations
