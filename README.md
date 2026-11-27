# Insurance Cost Prediction

## Project Overview
This project uses Machine Learning to predict individual medical insurance costs based on personal and demographic information.

The model is built using **Multiple Linear Regression** from Scikit-learn.

## Dataset
The dataset contains 1,338 records and 7 original columns.

### Features
- `age`: Customer's age
- `sex`: Customer's gender
- `bmi`: Body Mass Index
- `children`: Number of children
- `smoker`: Smoking status
- `region`: Residential region

### Target
- `charges`: Individual medical insurance cost

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## Project Workflow
1. Data loading and exploration
2. Statistical analysis
3. Data type inspection
4. Categorical feature encoding
5. Missing value inspection
6. Feature and target separation
7. Train-test splitting (80/20)
8. Linear Regression model training
9. Prediction on test data
10. Model evaluation using Mean Squared Error (MSE)

## Model
**Algorithm:** Multiple Linear Regression

**Library:** Scikit-learn

## Evaluation
The model is evaluated using Mean Squared Error (MSE).

## Installation

Install the required libraries:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```

## How to Run
1. Clone this repository.
2. Install the required libraries.
3. Place `insurance.csv` in the project directory.
4. Open `insurance.ipynb` using Jupyter Notebook.
5. Run the notebook cells.

## Project Goal
The main goal is to practice data preprocessing, categorical encoding, supervised learning, regression modeling, and model evaluation using Python.

---

**Author:** Your Name

**Project Type:** Machine Learning / Regression
