
# Ames Housing Sale Price Prediction

**Author:** Samuel Ferro  
**University:** Suffolk University  
**Course:** ISOM 835  
**Semester:** Fall 2026  

## Project Overview

The purpose of this project is to develop a predictive model that provides real estate agents with an additional resource when determining an appropriate listing price for a residential property.

Using the Ames Housing dataset, I evaluated multiple predictive models to determine whether machine learning could provide more accurate sale price estimates than using the average sale price of properties within the same neighborhood.

## Project Objectives

- Develop a model to predict residential property sale prices.
- Compare the performance of multiple predictive models.
- Reduce the risk of data leakage.
- Evaluate the accuracy and uncertainty of individual predictions.
- Identify property characteristics that influence predicted sale prices.
- Establish a business decision rule using prediction intervals.
- Evaluate the potential financial benefit of implementing the model.

## Dataset

The Ames Housing dataset contains 1,460 residential properties with 81 columns, including the target variable, SalePrice.

The dataset contains information relating to property characteristics such as:

- Neighborhood
- Overall quality
- Year built
- Above-ground living area
- Basement size
- Garage characteristics

The data was separated chronologically into 1,221 training properties and 239 testing properties to better represent how the model would be used in practice.

## Tools and Technologies

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- SHAP
- MAPIE
- GitHub

## Model Performance

Three models were evaluated using the same testing dataset.

| Model | Mean Absolute Error | Predictions Within 5% |
|---|---:|---:|
| Neighborhood Baseline | $35,563.05 | 17.57% |
| Linear Regression | $16,904.90 | 35.56% |
| Tuned Gradient Boosting | $15,317.33 | 41.00% |

The tuned gradient boosting model resulted in a reduction in mean absolute error of 56.93% compared to the neighborhood baseline.

## Model Uncertainty

I used a separately trained gradient boosting model with MAPIE to establish prediction intervals and evaluate the uncertainty associated with predicted sale prices.

| Metric | Result |
|---|---:|
| Target Coverage | 90.00% |
| Actual Coverage | 92.05% |
| Average Prediction Interval Width | $76,912.95 |

## Business Decision and Financial Value

I established a decision rule that recommends additional research when the width of a property's prediction interval exceeds 50% of its predicted sale price.

Based on the testing results, 112 properties would require additional review, while the remaining 127 properties would require standard review.

Assuming a real estate agency reviews 100 properties annually, the estimated financial results are as follows:

| Financial Metric | Estimated Value |
|---|---:|
| Current Additional Research Costs | $10,000.00 |
| Proposed Additional Research Costs | $4,686.19 |
| Gross Labor Value | $5,313.81 |
| Annual Model Costs | $2,000.00 |
| Net Annual Benefit | $3,313.81 |
| Estimated Cost Reduction | 33.14% |

These financial results are based on hypothetical assumptions and represent the potential value of time that could be allocated to other activities rather than guaranteed cash savings.

## Model Explainability

I used SHAP to evaluate how individual property characteristics contributed to the predicted sale prices of three properties.

### Sale Price Distribution

![Sale Price Distribution](visualizations/sale_price_distribution.png)

### High-Price Property Prediction

![High-Price Property](visualizations/shap_high_price.png)

### Low-Price Property Prediction

![Low-Price Property](visualizations/shap_low_price.png)

### Worst Individual Prediction

![Worst Prediction](visualizations/shap_worst_prediction.png)

## Limitations

The model demonstrated larger dollar errors when predicting the sale prices of larger properties, higher-quality properties, and properties within certain neighborhoods.

Additionally, the model was developed using historical data from Ames, Iowa, and may not perform as well in other housing markets or under different economic conditions.

The prediction interval decision rule is also more likely to identify lower-priced properties as requiring additional review due to the relatively constant dollar width of the prediction intervals.

## Business Recommendation

Based on the results of this project, I would recommend implementing the model on a trial basis before fully incorporating it into the existing processes of a real estate agency.

The model should serve as an additional resource rather than replace the judgment of a real estate agent.

## Project Deliverables

- [Final Project Notebook](Ferro_notebook.ipynb)
- [Executive Memo](Ferro_memo.pdf)
- [Project Visualizations](visualizations/)

## Run the Project

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/sferro272/Ames-Housing-Sale-Price-Prediction/blob/main/Ferro_notebook.ipynb)

1. Open the final notebook using Google Colab.
2. Follow the dataset loading instructions in the notebook.
3. Select Runtime.
4. Select Run all.
5. Review the model results, visualizations, and written analysis.

## AI Disclosure

ChatGPT was used to assist with developing and troubleshooting Python code, interpreting results, and organizing written explanations.
