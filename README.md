# Gurugram House Price Prediction

## Overview
This project contains a machine learning pipeline in Python (via a Jupyter Notebook) that predicts house prices in Gurugram based on properties' details and nearby amenities. It performs exploratory data analysis, data preprocessing, model training, and evaluation using three distinct regression models to estimate property prices.

## Dataset
The project expects the dataset `Gurugram_House_Price_Dataset.csv` in the same directory. The dataset includes various features such as:
- **Property Features:** BHK, Property_Type, Super_Builtup_Area, Carpet_Area
- **Location & Status:** Location, Furnishing_Status
- **Amenities:** Power_Backup, Gated_Security
- **Proximity factors:** Nearby_Metro, Nearby_School, Nearby_Hospital

## Data Preprocessing
Before feeding data to our machine learning models, the following preprocessing steps are executed:
- **Dropping Identifiers:** Removing the `Property_ID` column.
- **Label Encoding:** Applied to binary categorical variables (`Power_Backup`, `Gated_Security`) as well as features with limited categories (`Furnishing_Status`, `Property_Type`).
- **One-Hot Encoding:** Applied to the `Location` feature representing various districts/areas.
- **Feature Scaling:** Continuous variables (like areas and distances) are scaled using `StandardScaler` to bring them onto the same scale.

## Exploratory Data Analysis (EDA)
The notebook features detailed visualizations built with `matplotlib` and `seaborn` to understand the dependencies and distributions in the dataset:
- **Price Distribution:** Histogram depicting the spread of house prices.
- **Location vs. Price:** Bar plot displaying average house prices across different locations.
- **BHK vs. Price:** Box plots to inspect how the number of bedrooms affects house pricing.
- **Linearity Checks:** Regression plots for continuous features vs. target price.

## Machine Learning Models
The notebook trains and evaluates the following regression models:
1. **Linear Regression**
2. **Random Forest Regressor** 
3. **Support Vector Regressor (SVR)**

*Additionally, `shap` is imported for model interpretability and calculating feature importance.*

## Evaluation Metrics
The models' performances are measured by comparing actual vs. predicted prices using:
- **$R^2$ Score (Coefficient of Determination)**
- **RMSE (Root Mean Squared Error)**

## Requirements & Usage
### Prerequisites
Make sure you have the required libraries installed. You can install them via pip:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn shap
```

### Running the Notebook
1. Clone this repository or download the files.
2. Ensure `Gurugram_House_Price_Dataset.csv` is placed in the same directory as the notebook `MLprj.ipynb`.
3. Open `MLprj.ipynb` in Jupyter Notebook, Jupyter Lab, or VS Code.
4. Run all cells sequentially to follow along with the data preprocessing, visualization, and model building processes.
