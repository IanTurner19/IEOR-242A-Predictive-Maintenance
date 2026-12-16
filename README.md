# Industrial Equipment Failure Prediction and Preventive Maintenance

## Project Overview

This project was developed for IEOR 242A: Machine Learning and
Data Analytics at the University of California, Berkeley, Fall 2026.

Our objective is to improve industrial equipment maintenance
scheduling by predicting machine failures and incorporating
these predictions into an economic decision framework. The
project aims to reduce equipment failures, minimize maintenance
costs, and allocate limited maintenance resources efficiently.

## Team Members

- Ian Turner
- Pranav Ajay Virmalwar
- Yashi Xu
- Xinyue Fang
- Panqi Wang

## Dataset

We use the Microsoft Azure Predictive Maintenance dataset,
a synthetic benchmark representing industrial operations across
100 machines throughout 2015.

The dataset consists of five files:

| File | Description | Records |
|---|---|---:|
| PdM_telemetry.csv.zip | Hourly sensor measurements | 876,100 |
| PdM_errors.csv | Operational errors | 3,919 |
| PdM_maint.csv | Component replacement history | 3,286 |
| PdM_failures.csv | Component failure records | 761 |
| PdM_machines.csv | Machine characteristics | 100 |

The telemetry dataset should remain compressed because the
predictive modeling notebook reads the ZIP file directly.

## Project Methodology

### Exploratory Data Analysis and Feature Engineering

We examine data quality, sensor distributions, operational
errors, maintenance history, and equipment failure patterns.
The five datasets are integrated into a machine-hour modeling
dataset containing 871,300 observations and 23 predictors
before categorical encoding.

The prediction target is whether a machine experiences a
failure within the next 24 hours.

### Predictive Modeling

We compare the following predictive models:

- Historical failure-rate baseline
- Logistic regression
- CART decision tree
- Random forest
- Histogram gradient boosting
- Multilayer perceptron neural network

We use chronological training, validation, and testing splits,
expanding-window cross-validation, and average precision as
the primary model evaluation metric.

Our selected model is sigmoid-calibrated histogram gradient
boosting.

### Decision Analysis

Predicted failure probabilities are incorporated into an
economic decision framework that accounts for preventive
maintenance costs, failure costs, maintenance effectiveness,
and daily maintenance capacity.

We compare historical maintenance, fixed-interval maintenance,
and machine-learning-informed maintenance strategies.
Sensitivity analyses evaluate the robustness of our results
under alternative economic and operational assumptions.

### Interactive Prototype

An interactive Jupyter notebook dashboard allows users to
modify economic and operational assumptions, compare
maintenance strategies, and examine recommended maintenance
decisions.

## Key Results

| Metric | Result |
|---|---:|
| Held-out test average precision | 0.9942 |
| Validation Brier score reduction | 53.6% |
| Eligible test failure occasions detected | 111/111 |
| Median advance warning | 23 hours |
| Simulated maintenance cost savings | 67.0% |
| Expected failure reduction | 77.1% |

Economic results are based on the project's baseline
assumptions and historical simulation. They do not represent
observed real-world savings.

## Installation

Python 3.11 is recommended.

Clone the repository:

```bash
git clone https://github.com/IanTurner19/IEOR-242A-Predictive-Maintenance.git
cd IEOR-242A-Predictive-Maintenance
```

Install the required Python dependencies:

```bash
pip install -r requirements.txt
```

Launch Jupyter Notebook:

```bash
jupyter notebook
```

## Reproducing the Results

1. Ensure all five dataset files are located in the repository
   root directory.

2. Open `Project_code_v2.ipynb` and execute the notebook cells
   sequentially to reproduce the exploratory analysis, feature
   engineering, predictive modeling, evaluation, and prediction
   exports.

3. Run the decision analysis notebook using the exported
   model predictions.

4. Open and execute the maintenance dashboard notebook to
   launch the interactive prototype.

The notebooks can also be run in Google Colab, provided the
required datasets and dependencies are available.

## Limitations

- The dataset is synthetic and may not represent the complexity
  of real industrial operations.
- Maintenance costs and intervention effectiveness are modeled
  assumptions.
- Decision analysis results are based on historical simulation,
  rather than observed maintenance interventions.
- Further validation using real industrial data is necessary
  before deployment.

## AI Usage Disclosure

ChatGPT, OpenAI Codex, and Google Gemini were used to assist
with analytical guidance, code development, debugging,
documentation, and presentation design. The team is responsible
for verifying and understanding the submitted work.
