# Predict to Invest - Startup Profitability Prediction

## Project Overview

This project implements a **Multiple Linear Regression (MLR)** pipeline to predict startup profitability based on spending patterns across R&D, Administration, and Marketing departments. The model helps venture capital firms make data-driven investment decisions by identifying which startups are most likely to generate high profits.

![ML Pipeline](https://img.shields.io/badge/ML-Pipeline-blue)
![Python](https://img.shields.io/badge/Python-3.x-green)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-Linear%20Regression-orange)

## Dataset

The project uses a dataset of **50 startups** with the following features:

| Feature | Type | Description |
|---------|------|-------------|
| **R&D Spend** | Float | Money invested in Research & Development |
| **Administration** | Float | Administrative expenses |
| **Marketing Spend** | Float | Marketing and advertising budget |
| **State** | Categorical | Location (Pakistan, California, Istanbul) |
| **Profit** | Float | **Target Variable** - startup profit to predict |

## Key Results

- **R² Score**: 0.8987 (89.87% accuracy)
- **RMSE**: $9,055.96
- **MAE**: $6,961.48

### Feature Importance

The model reveals which factors most impact startup profitability:

1. **R&D Spend** (coef: 0.81) - Strongest positive predictor
2. **State_Istanbul** (coef: 938.79) - Significant location advantage
3. **State_Pakistan** (coef: 6.99) - Minimal location impact
4. **Marketing Spend** (coef: 0.03) - Moderate positive impact
5. **Administration** (coef: -0.07) - Slight negative impact

## Project Structure

```
ai-project-2/
├── 02_MLR_Project.ipynb      # Main Jupyter notebook with complete pipeline
├── 50_startups_dataset.csv   # Dataset file
├── README.md                 # This file
└── main.py                   # (Optional) Python script version
```

## Pipeline Overview

The project follows a complete **industry-standard ML pipeline**:

1. **Import Libraries** - pandas, numpy, matplotlib, seaborn, sklearn
2. **Load & Inspect** - Data exploration and validation
3. **EDA** - Correlation heatmaps, pairplots, distribution analysis
4. **Preprocessing** - One-hot encoding for categorical variables
5. **Train/Test Split** - 80/20 split with random_state=42
6. **Model Training** - LinearRegression from scikit-learn
7. **Predictions** - Generate predictions on test set
8. **Evaluation** - R², MAE, MSE, RMSE metrics
9. **Visualization** - Actual vs Predicted, residual analysis
10. **Feature Importance** - Coefficient analysis
11. **Conclusion** - Business insights and recommendations

## Getting Started

### Prerequisites

- Python 3.x
- Jupyter Notebook
- Required libraries (see requirements below)

### Installation

1. Clone or download the repository
2. Install required dependencies:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```

3. Launch Jupyter Notebook:

```bash
jupyter notebook
```

4. Open `02_MLR_Project.ipynb` and run all cells

### Running the Notebook

Execute cells sequentially (Shift + Enter) to:
- Load and explore the dataset
- Perform exploratory data analysis
- Train the regression model
- Evaluate performance with multiple metrics
- Visualize results
- Generate business insights

## Key Insights

### Business Recommendations

1. **Prioritize R&D Investment**: Every dollar spent on R&D correlates with ~$0.81 increase in profit
   - R&D is the most reliable predictor of startup success
   - Investment firms should heavily weight R&D spending in decision criteria

2. **Location Matters**: Istanbul-based startups show significant profit advantages
   - Consider geographic factors in investment decisions
   - Cultural/economic environment impacts profitability

3. **Marketing Efficiency**: Moderate positive impact, but less critical than R&D
   - Balance marketing spend with R&D investment
   - Over-marketing without R&D innovation may not yield optimal returns

4. **Administrative Efficiency**: Slight negative correlation suggests operational overhead costs
   - Optimize administrative processes
   - Focus resources on revenue-generating activities

### Model Limitations

- **Small Dataset**: Only 50 startups; model may not generalize well
- **Linearity Assumption**: MLR assumes linear relationships; real-world patterns may be non-linear
- **Missing Features**: No data on industry, founder experience, or market conditions
- **Outliers**: Not explicitly handled; could skew results

### Future Improvements

1. **Increase Sample Size**: Collect data on 500+ startups for better generalization
2. **Feature Engineering**: Create polynomial features to capture non-linear relationships
3. **Regularization**: Apply Ridge/Lasso regression to prevent overfitting
4. **Additional Features**: Include industry, team experience, market size, etc.
5. **Cross-Validation**: Implement k-fold CV for more robust evaluation

## Evaluation Metrics

The model is evaluated using multiple regression metrics:

- **R² Score**: Proportion of variance explained by the model (89.87%)
- **MAE (Mean Absolute Error)**: Average absolute difference between predicted and actual values
- **MSE (Mean Squared Error)**: Average squared error (penalizes large errors more)
- **RMSE (Root MSE)**: Square root of MSE, in original profit units

## Files

- **02_MLR_Project.ipynb**: Complete Jupyter notebook with all analysis and visualizations
- **50_startups_dataset.csv**: Source dataset (50 startup records)
- **README.md**: This documentation file

## Course Information

- **Course**: AI (ML | DL) Foundation Course
- **Institution**: Corvit / NAVTTC / SAI
- **Topic**: Multiple Linear Regression for Business Intelligence

## Author

Data Science Student
Date: 2026

## License

This project is for educational purposes.

---

**Note**: This model achieved 89.87% accuracy (R² = 0.8987), making it highly effective for predicting startup profitability based on spending patterns and location.