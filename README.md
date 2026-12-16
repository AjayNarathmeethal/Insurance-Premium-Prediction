# Insurance Premium Prediction

A machine learning project that predicts estimated individual medical insurance charges using a **Linear Regression** model. The project includes exploratory data analysis, model training and evaluation in a Jupyter Notebook, a saved model, and a Streamlit web application for interactive predictions.

> **Disclaimer:** This is an educational prediction project. Its output is an estimate based on the training data, not an actual insurance quote, underwriting decision, or financial/medical advice.

## Project Overview

The goal is to estimate an individual's insurance charges from a small set of demographic and lifestyle-related inputs.

The project workflow is:

1. Load and inspect the insurance dataset.
2. Explore relationships between input variables and insurance charges.
3. Convert categorical variables into numerical features using one-hot encoding.
4. Fit and evaluate a Linear Regression model.
5. Save the trained model with `joblib`.
6. Load the saved model in a Streamlit application and generate predictions from user input.

## Features Used

The prediction application uses the following inputs:

| Feature | Description |
|---|---|
| `age` | Individual's age in years |
| `bmi` | Body Mass Index |
| `children` | Number of children |
| `smoker_yes` | Whether the individual smokes (`1` = yes, `0` = no) |
| `region_northwest` | Northwest region indicator |
| `region_southeast` | Southeast region indicator |
| `region_southwest` | Southwest region indicator |

The Northeast region is the baseline category. The model input order is important and must remain consistent with the order used during training.

The notebook also explores `sex`, but removes the `sex_male` feature before training the final model.

## Model and Evaluation

The model is trained with scikit-learn's `LinearRegression`.

The notebook uses an 80/20 train-test split with `random_state=100` and evaluates predictions using Mean Absolute Error (MAE) and the coefficient of determination (R²).

The notebook records the following evaluation output:

| Metric | Recorded result |
|---|---:|
| Mean Absolute Error (MAE) | `$3,916.32` |
| R² (as printed in the notebook) | `0.714` |

**Evaluation note:** The notebook currently calls `r2_score(ins_charge_pred, ins_charge_test)`, passing predictions before the true values. For the conventional R² calculation, use `r2_score(ins_charge_test, ins_charge_pred)` and rerun the evaluation cell. The R² value above is reproduced as recorded; it should not be treated as the corrected test-set R² until recalculated. MAE is unaffected by the argument order.

## Repository Structure

```text
Insurance-Premium-Prediction/
│
├── InsurancePremiumPrediction.ipynb   # EDA, preprocessing, model training and evaluation
├── InsurancePremiumRegression.py     # Streamlit application
├── InsurancePremiumPrediction.pkl    # Serialized trained Linear Regression model
├── insurance.csv                     # Input dataset (add this file to the repository)
├── requirements.txt                  # Python dependencies
└── README.md
```

The notebook reads the dataset from `insurance.csv`. Add the dataset to the project root before running the notebook. The `.pkl` model file is loaded by the Streamlit application and should be kept in the same directory as `InsurancePremiumRegression.py`, unless you update the model path in the app.

## Installation

### 1. Clone the repository

```bash
git clone https://github.com/<your-username>/<your-repository-name>.git
cd <your-repository-name>
```

### 2. Create and activate a virtual environment (recommended)

```bash
python -m venv .venv
```

Windows PowerShell:

```powershell
.venv\Scripts\Activate.ps1
```

macOS / Linux:

```bash
source .venv/bin/activate
```

### 3. Install dependencies

Create a `requirements.txt` file with:

```text
joblib
matplotlib
numpy
pandas
scikit-learn
seaborn
statsmodels
streamlit
```

Then install the packages:

```bash
pip install -r requirements.txt
```

For reproducible deployments, consider pinning the package versions used when the model was trained and saved. The serialized model was created with scikit-learn; loading it with a substantially different scikit-learn version may cause compatibility warnings or errors.

## Run the Streamlit Application

Make sure `InsurancePremiumPrediction.pkl` is in the project directory, then run:

```bash
streamlit run InsurancePremiumRegression.py
```

Streamlit will provide a local URL in the terminal (usually `http://localhost:8501`). Open it in your browser.

### Using the application

1. Enter the individual's age.
2. Enter the number of children.
3. Select smoker status.
4. Enter BMI.
5. Select the region of residence.
6. Click **Calculate insurance Premium**.
7. View the estimated insurance charges displayed by the app.

The current app input controls allow ages from 18 to 85, number of children from 0 to 10, and BMI values from 10 to 60. These are interface limits, not a guarantee that the model is reliable across the entire range. The dataset's recorded age range in the notebook is 18 to 64.

## Run the Notebook

To explore the data and retrain the model:

1. Ensure `insurance.csv` is in the repository root.
2. Start Jupyter:

   ```bash
   jupyter notebook
   ```

3. Open `InsurancePremiumPrediction.ipynb`.
4. Run the cells in order.

The notebook saves the trained model as `InsurancePremiumPrediction.pkl` using `joblib.dump()`.

## Technologies Used

- **Python** — project implementation
- **Pandas and NumPy** — data handling and numerical operations
- **Matplotlib and Seaborn** — exploratory data visualizations
- **Statsmodels** — OLS regression analysis
- **Scikit-learn** — train-test split, Linear Regression, and evaluation metrics
- **Joblib** — model serialization
- **Streamlit** — interactive prediction interface
- **Jupyter Notebook** — experimentation and model development

## Important Considerations

- Predictions depend on the data used to train the model and may not generalize to other populations or insurance products.
- The model estimates the `charges` target represented in the dataset; it does not calculate a real insurer's premium.
- The application manually encodes smoker status and region. If the model is retrained or its feature set changes, update the app's input encoding and feature order to match.
- The notebook's evaluation metric should be rerun with the corrected R² argument order, as described above.
- Only load trusted `.pkl` files. Pickle-based model files can execute code when loaded.

## Future Improvements

- Correct and document the R² evaluation, and add further validation.
- Package preprocessing and the estimator in a scikit-learn `Pipeline` to reduce the risk of training-serving feature mismatches.
- Add automated tests for feature encoding and prediction.
- Improve model comparison and validation using cross-validation and alternative regression algorithms.
- Add clearer input validation and explain the limitations of estimates.
- Deploy the Streamlit app using Streamlit Community Cloud.

## Author

**Your Name**

- GitHub: [Your GitHub Profile](https://github.com/<your-username>)

---

If you found this project useful, feel free to ⭐ the repository.
