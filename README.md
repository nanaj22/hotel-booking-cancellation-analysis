# Hotel Booking Cancellation Analysis

## Project Overview

This project analyses 119,390 booking records from a city hotel
and a resort hotel in Portugal to identify cancellation patterns,
customer booking behaviour and factors associated with booking
cancellations.

The analysis applies exploratory data analysis (EDA),
classification and clustering techniques.

## My Contribution

As the project leader, I was responsible for:

- Project coordination
- Data cleaning and preprocessing
- Exploratory data analysis (EDA)
- Data visualisation and interpretation

## Tools & Technologies

- Python
- Pandas and NumPy
- Matplotlib
- Scikit-learn
- Google Colab

## Methodology

1. Data cleaning and preprocessing
2. Exploratory data analysis
3. Feature engineering
4. Classification model comparison
5. Model evaluation and threshold optimisation
6. K-Means clustering

## Key Findings

- The overall cancellation rate was 37.04%.
- City Hotel recorded a higher cancellation rate (41.73%)
  compared to Resort Hotel (27.76%).
- Bookings made more than 180 days in advance recorded
  a cancellation rate of 57.01%.
- Bookings made within seven days of arrival recorded
  a cancellation rate of 9.63%.

### Cancellation Rate by Lead Time

![Cancellation Rate by Lead Time](lead.png)

## Model Performance

The Histogram Gradient Boosting classifier was evaluated
using 7,245 booking records from April to June 2017.

| Metric | Default Threshold | Optimised Threshold |
|--------|------------------|---------------------|
| Threshold | 0.50 | 0.28 |
| Accuracy | 74.96% | 72.84% |
| Precision | 63.69% | 52.67% |
| Recall | 35.90% | 81.49% |
| F1-Score | 45.92% | 63.98% |
| ROC-AUC | 0.817 | 0.817 |

## Dataset

[Hotel Booking Demand – Kaggle](https://www.kaggle.com/datasets/jessemostipak/hotel-booking-demand)

## Project Files

| File | Description |
|------|-------------|
| [hotel-cancellations.ipynb](hotel-cancellations.ipynb) | Python notebook and analysis results |
| [requirements.txt](requirements.txt) | Required Python libraries |
| [lead.png](lead.png) | Lead time visualisation |

---
