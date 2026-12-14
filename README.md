# Housing Price Prediction with Linear Regression

This project uses a linear regression model to predict housing prices from the features in `Housing.csv`. The complete data-loading, preprocessing, training, evaluation, and visualization workflow is available in `main.ipynb`.

## Dataset

The dataset contains 545 rows and 13 columns.

- **Target:** `price`
- **Numeric features:** `area`, `bedrooms`, `bathrooms`, `stories`, and `parking`
- **Binary features:** `mainroad`, `guestroom`, `basement`, `hotwaterheating`, `airconditioning`, and `prefarea`
- **Categorical feature:** `furnishingstatus`

The binary string features are encoded as `1` for `yes` and `0` for `no`.

## Project Workflow

1. Load `Housing.csv` with pandas.
2. Separate `price` as the target and use the remaining columns as features.
3. Check the features and target for missing values.
4. Encode the six binary yes/no columns as numeric values.
5. Split the data into an 80% training set and a 20% test set.
6. Standardize `area` and `price` with `StandardScaler`.
7. One-hot encode `furnishingstatus` and drop its first category.
8. Train a `LinearRegression` model.
9. Evaluate the model with MAE, MSE, and R-squared.
10. Plot actual test values against predicted values with a regression line.

## Model Performance

The saved notebook run reports:

| Metric | Value |
|---|---:|
| Mean Absolute Error (MAE) | 0.4687 |
| Mean Squared Error (MSE) | 0.3783 |
| R-squared (`R2`) | 0.6299 |

`MAE` and `MSE` are measured after standardizing the target variable. The R-squared score indicates that the model explains approximately 63% of the variance in the standardized test target values.

## Requirements

- Python 3
- Jupyter Notebook or JupyterLab
- pandas
- NumPy
- matplotlib
- seaborn
- scikit-learn

A project virtual environment named `.venv` is included in this folder.

## Setup and Usage

### Windows

From this folder, activate the existing virtual environment:

```powershell
.venv\Scripts\Activate.ps1
```

If the environment is not activated or a new environment is required:

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install pandas numpy matplotlib seaborn scikit-learn jupyter
```

Start Jupyter Notebook:

```powershell
jupyter notebook
```

Open `main.ipynb` and run all cells in order.

## Repository Files

- `main.ipynb` - data analysis and linear regression notebook
- `Housing.csv` - housing data used for training and testing
- `README.md` - project documentation

## Notes

- The notebook uses `random_state=2` for the train/test split.
- The notebook also uses `drop='first'` when one-hot encoding `furnishingstatus`.
- `sns.regplot(x=Y_Test, y=y_pred)` visualizes the relationship between actual and predicted standardized test prices.
