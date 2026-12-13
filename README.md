# 🏠 House Price Prediction using Machine Learning

A machine learning project that predicts residential house sale prices based on property characteristics, location-related attributes, and structural features. The project uses **Linear Regression** implemented with Scikit-learn and explores the impact of feature scaling using `StandardScaler`.

## 📌 Project Overview

The objective of this project is to build a regression model that estimates house sale prices from relevant housing attributes. It covers the fundamental stages of a machine learning workflow, including data exploration, preprocessing, categorical encoding, feature scaling, model training, and performance evaluation.

## 📂 Dataset Overview

- **Dataset:** `HousePricePrediction.csv`
- **Initial Dimensions:** 2,919 rows × 13 columns
- **Target Variable:** `SalePrice`
- **Selected Features:**
  - `MSSubClass` – Building class
  - `MSZoning` – General zoning classification
  - `LotArea` – Lot size in square feet
  - `LotConfig` – Lot configuration
  - `BldgType` – Type of dwelling
  - `OverallCond` – Overall condition of the property
  - `YearBuilt` – Original construction year
  - `YearRemodAdd` – Remodeling year
  - `Exterior1st` – Exterior covering material
  - `BsmtFinSF2` – Type 2 finished basement area
  - `TotalBsmtSF` – Total basement area

## ⚙️ Project Workflow

### 1. Data Exploration
- Inspected dataset dimensions, column names, data types, and statistical summaries.
- Identified missing values using Pandas.
- Examined the dataset before preprocessing.

### 2. Data Preprocessing
- Removed the `Id` column as it does not represent a meaningful predictive feature.
- Imputed missing `SalePrice` values using the column mean.
- Removed remaining records containing missing values using `dropna()`.

### 3. Categorical Feature Encoding
- Applied **One-Hot Encoding** using `pandas.get_dummies()`.
- Encoded the following categorical variables:
  - `MSZoning`
  - `LotConfig`
  - `BldgType`
  - `Exterior1st`
- Used `drop_first=True` to avoid redundant dummy variables.

### 4. Train-Test Split
- Divided the dataset into:
  - Training set: 80%
  - Testing set: 20%
- Used `random_state=0` to ensure reproducibility.

### 5. Model Training and Feature Scaling
- Implemented a baseline **Linear Regression** model using Scikit-learn.
- Applied `StandardScaler` to standardize input features.
- Compared model performance before and after feature scaling.

### 6. Model Evaluation
Evaluated predictions using four regression metrics:
- R² Score
- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)
- Mean Absolute Percentage Error (MAPE)

## 📊 Model Performance

The following results were obtained on the test dataset:

| Evaluation Metric | Result |
|:---|---:|
| R² Score | 0.3741 |
| MAE | 30,829.94 |
| RMSE | 41,138.56 |
| MAPE | 18.74% |

Both the unscaled and StandardScaler-based Linear Regression models produced the same reported evaluation metrics.

## 🛠️ Technologies Used

- **Programming Language:** Python
- **Data Manipulation:** Pandas, NumPy
- **Machine Learning:** Scikit-learn
- **Data Preprocessing:** StandardScaler, One-Hot Encoding
- **Development Environment:** Jupyter Notebook

## 🚀 Getting Started

### 1. Clone the Repository

```bash
git clone <your-repository-url>
cd House-Price-Prediction
```

### 2. Install Dependencies

```bash
pip install pandas numpy scikit-learn jupyter
```

### 3. Add the Dataset

Place `HousePricePrediction.csv` in the project root directory.

### 4. Run the Notebook

```bash
jupyter notebook
```

Open the project notebook and execute the cells sequentially.

## 🔮 Future Improvements

- Experiment with Ridge and Lasso Regression.
- Explore non-linear regression models such as Decision Trees and Random Forests.
- Improve missing-value handling and feature selection.
- Perform hyperparameter tuning and cross-validation.
- Compare different regression algorithms to improve prediction accuracy.

## 👨‍💻 Author

**Siddharth**
