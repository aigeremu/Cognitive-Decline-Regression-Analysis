# Cognitive-Decline-Regression-Analysis
Regression analysis of factors associated with cognitive decline in older adults.

# Regression Analysis of Cognitive Decline in Older Adults

## Project Overview

This individual project investigates health factors associated with high rates of cognitive decline among older adults using logistic regression.

**Course:** SDS 307 — Modern Regression Analysis  
**Author:** Aigeremu Jiaerken  
**Year:** 2026

## Research Question

What factors are associated with cognitive decline among older adults?

## Dataset

- Source: CDC Alzheimer's Disease and Healthy Aging Data
- Original records: 284,142
- Final cleaned dataset: 1,982 population-group records
- Number of features: 7
- Training set: 1,387 records
- Test set: 595 records

Each row represents a population group rather than an individual person.

[Original CDC Dataset](https://data.cdc.gov/d/hfr9-rurv)

## Features

- Depression
- Mental Distress
- Obesity
- Physical Inactivity
- Poor Health
- Smoking
- Age Group

## Target Variable

A binary target was created using the median cognitive decline rate of 11.3%.

- Class 0: Cognitive decline rate ≤ 11.3%
- Class 1: Cognitive decline rate > 11.3%

## Methodology

1. Data Collection
2. Data Cleaning and Reshaping
3. Binary Target Construction
4. Train-Test Split and Feature Scaling
5. Simple Logistic Regression
6. Full Logistic Regression
7. Model Evaluation
8. L2 Regularization

## Key Results

| Metric | Result |
|---|---:|
| Baseline Accuracy | 52.9% |
| Full Model Accuracy | 71.26% |
| Precision | 71.4% |
| Recall | 65.0% |
| Poor Health Odds Ratio | 1.9979 |
| Mental Distress Odds Ratio | 1.0665 |

Poor Health showed the strongest association in the simple logistic regression model.

## Regularization

| C | Test Accuracy |
|---:|---:|
| 0.01 | 70.25% |
| 1 | 71.26% |
| 100 | 70.92% |

C = 1 was selected in the report because it provided the highest observed accuracy and moderate coefficient sizes.

## Limitations

- The data represent population groups, not individual patients.
- Statistical associations do not establish causation.
- Missing records were removed during preprocessing.
- Regularization parameters were compared on the test set, so independent validation would strengthen the evaluation.

## My Contribution

This was an individual project. I completed the data collection, preprocessing, statistical modeling, model evaluation, visualization, and research report independently.

## Project Files

- Python Code
- Research Report (PDF)
- Presentation

## Skills & Tools

Python | pandas | NumPy | scikit-learn | Matplotlib | Logistic Regression | Data Cleaning | Regularization | Model Evaluation
