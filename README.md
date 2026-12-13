# Predicting Carbon Monoxide Concentrations Using Machine Learning

## Project Overview

This project uses machine learning regression algorithms to predict carbon monoxide (CO) concentrations using the UCI Air Quality dataset.

The notebook includes:
- Data inspection and exploratory data analysis (EDA).
- Data cleaning and preprocessing.
- Training and testing dataset preparation.
- Linear Regression, Decision Tree and Random Forest models.
- Hyperparameter tuning using GridSearchCV.
- Model evaluation using MAE, RMSE and R².
- Visualisations and comparison of model performance.

## Project Structure

```text
project/
│
├── data/
│   └── AirQualityUCI.xlsx
│
├── notebooks/
│   └── 01_data_inspection.ipynb
│
├── requirements.txt
└── README.md
```

## Requirements

- Python 3.10 or later
- Jupyter Notebook
- Required Python libraries listed in `requirements.txt`

## Installation and Setup

**1. Clone the repository**

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

**2. Open the project folder**

```bash
cd YOUR_PROJECT_FOLDER
```

**3. Create a virtual environment (recommended)**

```bash
python -m venv venv
```

Activate it on Windows:

```bash
venv\Scripts\activate
```

**4. Install the required libraries**

```bash
pip install -r requirements.txt
```

## Running the Notebook

Start Jupyter Notebook:

```bash
jupyter notebook
```

Open the `notebooks` folder and select `01_data_inspection.ipynb`.

Run the notebook cells in order using **Run All** or execute them individually from top to bottom.

Make sure the dataset `AirQualityUCI.xlsx` is located inside the `data` folder before running the notebook.

## Dataset

The project uses the Air Quality dataset from the UCI Machine Learning Repository.

Source: https://archive.ics.uci.edu/dataset/360/air+quality

## Machine Learning Models

The following regression algorithms are implemented and compared:

- Linear Regression
- Decision Tree Regressor
- Random Forest Regressor

The final model is evaluated using Mean Absolute Error (MAE), Root Mean Squared Error (RMSE) and the coefficient of determination (R²).
