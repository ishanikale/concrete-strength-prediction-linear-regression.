# Concrete Compressive Strength Prediction

A beginner-friendly machine-learning project that predicts concrete compressive strength (MPa) from concrete mixture proportions and specimen age using **multiple linear regression**.

## Project overview

The notebook performs the following workflow:

1. Loads the original concrete dataset.
2. Checks missing values and exact duplicate rows.
3. Removes exact duplicates for analysis.
4. Calculates descriptive statistics and plots cement content against compressive strength.
5. Splits the cleaned data into training and test sets (80:20, `random_state=42`).
6. Trains a `LinearRegression` model and evaluates it using mean absolute error (MAE).
7. Displays five actual-versus-predicted test observations and predicts one example mix.

## Results

- Original dataset: **1,030 rows**, 9 columns.
- Missing cells: **0**.
- Exact duplicate rows: **25**.
- Cleaned dataset: **1,005 rows**.
- Training / test records: **804 / 201**.
- Test MAE: **8.896 MPa**.
- Example mix prediction: **33.53 MPa**.

The example prediction uses cement = 300 kg/m³, blast-furnace slag = 100 kg/m³, fly ash = 0 kg/m³, water = 180 kg/m³, superplasticizer = 5 kg/m³, coarse aggregate = 1,000 kg/m³, fine aggregate = 750 kg/m³, and age = 28 days.

> **Important:** This is an educational baseline model. Linear regression assumes linear relationships and may not capture complex interactions between ingredients and curing age. Predictions are estimates, not laboratory measurements, and should not replace experimental testing or engineering validation.

## Repository structure

```text
concrete-strength-linear-regression/
├── data/
│   ├── concrete_dataset_original.csv
│   └── concrete_dataset_cleaned.csv
├── images/
│   └── scatter_cement_strength.png
├── Concrete_Strength_Linear_Regression.ipynb
├── README.md
├── requirements.txt
└── .gitignore
```

## Getting started

### 1. Clone the repository

```bash
git clone <your-github-repository-url>
cd concrete-strength-linear-regression
```

### 2. Install dependencies

It is recommended to use a virtual environment.

```bash
python -m venv .venv
```

Activate it:

- macOS / Linux: `source .venv/bin/activate`
- Windows: `.venv\\Scripts\\activate`

Then install packages:

```bash
pip install -r requirements.txt
```

### 3. Run the notebook

```bash
jupyter notebook Concrete_Strength_Linear_Regression.ipynb
```

Run the cells from top to bottom. Keep the repository's `data/` and `images/` folders in place. The notebook can also be opened in Google Colab; if using Colab, upload the repository files while preserving the folder structure.

## Dataset columns

The dataset contains eight input variables and one target:

- Cement (kg/m³)
- Blast-furnace slag (kg/m³)
- Fly ash (kg/m³)
- Water (kg/m³)
- Superplasticizer (kg/m³)
- Coarse aggregate (kg/m³)
- Fine aggregate (kg/m³)
- Specimen age (days)
- **Target:** Compressive strength (MPa)

## Visualization

The scatter plot below shows the relationship between cement content and concrete compressive strength.

![Cement content vs concrete compressive strength](images/scatter_cement_strength.png)

## Notes

- `concrete_dataset_original.csv` preserves the supplied 1,030-row dataset.
- `concrete_dataset_cleaned.csv` contains the 1,005 rows after exact duplicate removal.
- The notebook reads the original CSV and performs duplicate removal itself, so the workflow is reproducible.
- Confirm that you have permission to redistribute the dataset before making the repository public. Add the dataset's original source and license here if known.
- The assignment report is not included in this public-ready package because the submitted copies contain personal student/submission identifiers. Keep those copies private or create a redacted version before publishing.
