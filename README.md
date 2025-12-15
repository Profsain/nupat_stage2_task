# NUPAT AI Fellowship – Stage Two Case Study

**Author:** Hussein Mudi  
**Date:** 16th December 2025

---

## 📋 Table of Contents
1.  [Project Overview](#1-project-overview)
2.  [Datasets](#2-datasets)
3.  [Key Analysis & Insights](#3-key-analysis--insights)
    - [Market Dynamics](#market-dynamics)
    - [Volatility Analysis](#volatility-analysis)
    - [User Behavior](#user-behavior)
4.  [Fraud Detection Model](#4-fraud-detection-model)
5.  [Strategic Recommendations](#5-strategic-recommendations)
6.  [Technical Setup & Usage](#6-technical-setup--usage)

---

## 1. Project Overview

This project provides a comprehensive analysis of a trading platform's user activity and market data. The primary goals are to extract actionable business intelligence, understand market and user behavior patterns, and develop a machine learning model to detect suspicious activities. The final output is a set of strategic recommendations aimed at improving user engagement, enhancing security, and driving business growth.

The core objectives addressed in the analysis are:
- Identifying top-traded market pairs and their performance.
- Analyzing market volatility to understand risk and stability.
- Investigating user deposit patterns to determine peak activity times.
- Building and evaluating a fraud detection model based on user behavioral features.

---

## 2. Datasets

The analysis is based on two primary data sources:
- `trades.csv`: Contains records of individual trades, including the trading pair, volume, price, and user ID.
- `user_activitycsv.csv`: Contains records of user activities such as deposits and withdrawals, including the asset, amount, and user ID.

---

## 3. Key Analysis & Insights

The analysis was performed in the `nupat_stage_two_case_study.ipynb` Jupyter Notebook.

### Market Dynamics
- **Top Traded Pair:** `BTTNGN` is the most dominant trading pair by a significant margin, indicating strong demand for Bitcoin among the user base. `PEPENGN` and `USDTNGN` follow as the next most popular pairs.

### Volatility Analysis
- **BTCNGN Volatility:** The 7-day rolling volatility for `BTTNGN` revealed a sharp spike in late December 2024, followed by a period of stabilization, and a subsequent steady increase in volatility from April to July 2025. This suggests shifting market conditions from a short-term shock to growing uncertainty.

### User Behavior
- **Hourly Deposits:** Deposit activity peaks during the daytime, specifically between **12 PM and 4 PM**. Activity is lowest during early morning hours (12 AM - 5 AM).
- **Daily Deposits:** The highest volume of deposits occurs towards the end of the week, with **Friday** showing the most activity, followed by Saturday. Sunday shows the least activity.

---

## 4. Fraud Detection Model

A machine learning model was developed to identify and flag suspicious users.

- **Feature Engineering:** User behavior was quantified by engineering features such as:
  - `deposits` and `withdrawals` count.
  - `total_trade_volume` and `unique_pairs` traded.
  - `withdraw_deposit_ratio`.
  - `active_duration_hours` (time between first and last activity).

- **Fraud Labeling:** A rule-based approach was used to label "suspicious" users. A user is flagged if they exhibit a combination of rapid withdrawal after a first deposit, a high withdrawal-to-deposit ratio, and low trading volume.

- **Model & Performance:** A **Logistic Regression** model was trained on the engineered features. The model achieved a **recall of 94%** for the suspicious class, making it highly effective at identifying potential fraud. This high recall is critical for risk-mitigation systems where minimizing false negatives is the priority.

---

## 5. Business Strategic Recommendations

Based on the analysis, the following strategies are recommended:

1.  **Enhance User Engagement:** Launch targeted marketing campaigns around the most popular trading pair (`BTTNGN`) and offer promotions during peak deposit times (Fridays, 12 PM - 4 PM) to boost activity.
2.  **Proactive Risk Management:** Integrate the trained fraud detection model into the platform to flag suspicious users in real-time, allowing for immediate intervention and risk mitigation.
3.  **Capitalize on Market Insights:** Provide users with educational content and risk management tools (e.g., stop-loss tutorials) during periods of high market volatility to build trust and support informed trading.

---

## 6. Technical Setup & Usage

### Dependencies
To run the analysis, you need Python 3 and the following libraries:
- pandas
- numpy
- matplotlib
- seaborn
- scikit-learn

You can install them using pip:
```bash
pip3 install pandas numpy matplotlib seaborn scikit-learn
```

### How to Run
1.  Clone this repository to your local machine.
2.  Ensure you have all the dependencies installed.
3.  Open and run the Jupyter Notebook `nupat_stage_two_case_study.ipynb` in a compatible environment (like Jupyter Lab or VS Code).