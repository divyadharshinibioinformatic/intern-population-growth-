# Population growth models

Exponential and logistic models of bacterial growth in Python.

## Contents
- `population_growth.ipynb`: models, 24 h simulation for three growth rates, doubling time, curve fitting and explanations
- `check_your_fit_simulated.csv`: simulated practice data supplied by VirtualWorks

## How to run
Open the notebook in Google Colab, upload the CSV in the Files panel, then choose Runtime > Restart session and run all.
Requires NumPy, SciPy, Matplotlib and pandas.

## Results
- Simulated doubling times agree with ln(2)/r.
- Fitting the logistic model to simulated noisy data gives r and K close to the true values; N0 is less precise.

All noisy data are simulated, not experimental.
