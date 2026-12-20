# Polynomial Regression from Scratch

An implementation of cubic polynomial regression using
batch gradient descent, built from scratch with NumPy
without relying on prebuilt machine learning models.

## Features

- Input feature scaling
- Third-degree polynomial prediction
- Mean squared error loss
- Manual gradient calculations
- Batch gradient descent
- Data and prediction visualization
- Model performance evaluation

## Mathematical Model

The model fits a third-degree polynomial:

y = ax³ + bx² + cx + d

The coefficients are optimized by minimizing mean
squared error using batch gradient descent.

## Training Configuration

- Learning rate: 0.1
- Training iterations: 10,000
- Optimization method: Batch gradient descent

## Results

The model achieved a training R² of 0.982.

Evaluation metrics include:

- Mean Squared Error (MSE)
- Root Mean Squared Error (RMSE)
- Mean Absolute Error (MAE)
- Coefficient of Determination (R²)

## Technologies

- Python
- NumPy
- Pandas
- Matplotlib

## Getting Started

Install the required dependencies:

```bash
pip install numpy pandas matplotlib
```

Run the model with data_nonlinear.csv in the working
directory:

```bash
python single_variable_linear_regression.py
```

## Limitations

The reported performance is based on training data,
rather than a separate test dataset.
