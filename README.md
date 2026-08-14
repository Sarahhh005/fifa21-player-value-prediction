# FIFA 21 Player Market Value Prediction

A regression project that cleans and analyzes the **FIFA 21 raw player dataset**, then builds models to predict a player's **market value**. The project focuses heavily on cleaning messy, real-world text fields typical of scraped sports data.

## Dataset
[FIFA 21 Complete Player Dataset](https://www.kaggle.com/datasets/stefanoleone992/fifa-21-complete-player-dataset) — raw scraped data on FIFA 21 players including attributes, ratings, contract info, and market value.

## Workflow

1. **Data Overview**
   - Inspected shape, structure, and dtypes of the raw dataset

2. **Data Cleaning**
   - Parsed **height** (`5'10"` → cm) and **weight** (`lbs`/`kg` → kg) into numeric values
   - Cleaned **currency fields** (`Value`, `Wage`, `Release Clause`) from strings like `€1.2M` into numeric values
   - Cleaned **star ratings** (`★★★` → integer)
   - Cleaned **Hits** column (e.g., `1.2K` → 1200)
   - Parsed `Team & Contract` text into team name and contract start/end years
   - Extracted `On_Loan` status from loan date info

3. **Feature Engineering**
   - Extracted `Primary_Position` and grouped into `Position_Category` (GK / DEF / MID / ATT)
   - Created `Age_Category` bins (Young, Prime, Experienced, Veteran)
   - Built composite performance scores (`Attack_Score`, `Defense_Score`, `Passing_Score`, etc.)

4. **Missing Values & Outliers**
   - Filled numerical columns with median, categorical columns with "Unknown"
   - Capped outliers in `Height` and `Weight` using the IQR method

5. **Encoding**
   - Binary encoding for `foot`
   - Ordinal mapping for work rates (`A/W`, `D/W`)
   - One-Hot Encoding for `Position_Category`

6. **Modeling**
   - **Linear Regression**, **Ridge**, and **Lasso** regression to predict player `Value`
   - Evaluated with R², RMSE, MAE
   - Compared train vs. test performance to check for overfitting

## Tech Stack
- Python, pandas, NumPy
- scikit-learn (LinearRegression, Ridge, Lasso, StandardScaler)
- seaborn, matplotlib
- re (regex for text cleaning)

## How to Run
```bash
pip install pandas numpy scikit-learn seaborn matplotlib
jupyter notebook fifa21_value_prediction.ipynb
```

Download `fifa21_raw_data.csv` from Kaggle and place it in the same directory as the notebook.
