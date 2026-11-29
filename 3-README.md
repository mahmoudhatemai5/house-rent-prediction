# House Rent Prediction

An end-to-end Machine Learning project that predicts house rental prices from property features such as city, size, number of rooms, and furnishing status. The notebook walks through the full workflow in Egyptian Arabic: data cleaning, exploratory data analysis, feature engineering, model training, and evaluation.

## Dataset

`House_Rent_Dataset.csv` — 4,700+ rental listings across major Indian cities with 12 features:

| Feature | Description |
| --- | --- |
| Posted On | Listing date |
| BHK | Number of bedrooms, hall, and kitchen |
| Rent | Monthly rent (target variable) |
| Size | Property area in square feet |
| Floor | Floor level |
| Area Type | Area measurement basis (Super / Carpet / Built-up) |
| Area Locality | Neighborhood |
| City | City of the listing |
| Furnishing Status | Furnished / Semi-Furnished / Unfurnished |
| Tenant Preferred | Preferred tenant type |
| Bathroom | Number of bathrooms |
| Point of Contact | Owner or agent |

## Project Workflow

1. **Data cleaning** — dropping rows with missing target values, median imputation for numeric features, and mode imputation for categorical ones.
2. **Exploratory data analysis** — rent distribution by city, area type, furnishing status, number of rooms, and posting month.
3. **Feature engineering** — extracting the posting month, One-Hot Encoding for low-cardinality categories, frequency encoding for localities, and label encoding for floors.
4. **Modeling** — Linear Regression with a log transformation of the target to handle skewed rent values.
5. **Evaluation** — MAE, MSE, RMSE, R², and MAPE on a held-out test set.

## Tech Stack

- Python
- Pandas, NumPy
- Matplotlib, Seaborn
- Scikit-learn

## How to Run

1. Clone the repository:
   ```bash
   git clone https://github.com/mahmoudhatemai5/house-rent-prediction.git
   cd house-rent-prediction
   ```
2. Install the dependencies:
   ```bash
   pip install pandas numpy matplotlib seaborn scikit-learn jupyter
   ```
3. Launch the notebook:
   ```bash
   jupyter notebook house_rent_prediction.ipynb
   ```

## Repository Contents

- `house_rent_prediction.ipynb` — the full analysis notebook, documented step by step in Egyptian Arabic.
- `House_Rent_Dataset.csv` — the dataset used by the notebook.
