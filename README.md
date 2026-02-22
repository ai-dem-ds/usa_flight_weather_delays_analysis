# Flight Weather Delays Analysis

## Project Overview

This Project analyzes the impact of weather conditions on flight delays. 
The objective is to understand how significant weather-related delays are compared to other operational delay types.

The analysis focuses on:

- Proportion of delayed flights (>15 minutes)
- Official Delay Classifications
- Weather delay share within significant delays
- Operational interpretation of delay causes

---

## Key Insights

- ~17% of flights are delayed more than 15 minutes
- Only ~1% of all flights are officially classified as weather delays.
- Within significantly delayed flights:
    - Carrier and Late Aircraft issues dominate.
    - Weather accounts for ~5-6% of delays.

This suggests that operational factors play a much larger role than public perception suggests.

---

## Research Question

If a flight is significantly delayed (>15 minutes):

- What is usually the primary reason?
- How large is the weather impact compared to operational causes?

---

## Dataset

The Dataset contains:

- Flight origin and destination
- Departure and arrival delays
- Official delay categories:
    - Weather
    - Carrier
    - NAS
    - Security
    - Late Aircraft

---

## Methods Used

- Data Filtering and masking
- Boolean condition analysis
- Grouping by month
- Proportion calculations
- Operational interpretation

---

## Tools

- Python
- pandas
- Matplotlib
- Jupyter Notebook

---

## Future Work

- Seasonal weather-delay interaction
- Monthly delay patterns
- Weather severity analysis
- Predictive modeling