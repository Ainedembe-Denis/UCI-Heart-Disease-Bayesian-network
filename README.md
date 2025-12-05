# UCI Heart Disease Dataset - Bayesian Network

## Project Overview

This project builds a Bayesian network to predict heart disease risk using the UCI Heart Disease Dataset. The network uses three key features (age, chest pain type, and blood pressure) to infer the probability of heart disease presence.

**Authors:** Ainedembe Denis  
**Lecturer:** Dr. Sitenda Harriet

## Objective

Build a small Bayesian network using the UCI Heart Disease Dataset to predict/infer heart disease risk based on multiple features (age, chest pain type, blood pressure).

## Dataset

- **Dataset**: UCI Heart Disease Dataset (Cleveland)
- **Source**: [UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/45/heart+disease)
- **Location**: `UCI+heart+disease+dataset/processed.cleveland.data`
- **Documentation**: `UCI+heart+disease+dataset/heart-disease.names`
- **Samples**: 303 instances (after removing missing values)
- **Features**: 14 attributes used (age, sex, cp, trestbps, chol, fbs, restecg, thalach, exang, oldpeak, slope, ca, thal, target)

## Methodology

### Network Structure

```
age_bin → disease
cp → disease
bp_bin → disease
```

### Features Used

1. **Age** - Discretized into 3 bins (young, mid, old)
2. **Chest Pain Type (cp)** - Categorical (1-4: typical angina, atypical angina, non-anginal pain, asymptomatic)
3. **Resting Blood Pressure (trestbps)** - Discretized into 3 bins (low, mid, high)

### Steps

1. Load and preprocess dataset
2. Discretize continuous features
3. Build Bayesian network structure
4. Learn CPDs using Maximum Likelihood Estimation
5. Visualize network graph
6. Perform inference to predict disease probability

## Results

The model predicts disease probability for different patient scenarios:
- **High-Risk**: Old age, cp_4, High BP → ~85% probability
- **Low-Risk**: Young age, cp_1, Low BP → Lower probability
- **Moderate-Risk**: Mid age, cp_2, Mid BP → Moderate probability

Network graph is saved as `bayes_net_heart_disease.png`.

## Files

- `Bayesian-Network-UCI-Heart-Disease.ipynb`: Main notebook
- `UCI+heart+disease+dataset/`: Dataset directory
- `bayes-net-heart-disease.png`: Network visualization (generated)

## Requirements

- Python 3.x
- NumPy < 2.0
- pgmpy == 0.1.21
- pandas, networkx, matplotlib

## Installation

```bash
pip install 'numpy<2.0' pgmpy==0.1.21 pandas networkx matplotlib
```

**Note**: pgmpy 0.1.21 requires NumPy < 2.0. The notebook includes a compatibility fix.

## Usage

1. Open `Bayesian-Network-UCI-Heart-Disease.ipynb` in Jupyter/VS Code
2. Run all cells sequentially
3. View network graph and inference results

## Key Concepts

- Bayesian Networks
- Conditional Probability Distributions (CPDs)
- Maximum Likelihood Estimation
- Variable Elimination for inference
- Feature discretization

## References

- [UCI Heart Disease Dataset](https://archive.ics.uci.edu/dataset/45/heart+disease)
- [pgmpy Library](https://github.com/pgmpy/pgmpy)

## Citation

```
Janosi, A., Steinbrunn, W., Pfisterer, M., & Detrano, R. (1989). 
Heart Disease [Dataset]. UCI Machine Learning Repository. 
https://doi.org/10.24432/C52P4X
```
