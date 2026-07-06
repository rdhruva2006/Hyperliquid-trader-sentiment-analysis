# \# Hyperliquid Trader Performance vs Bitcoin Fear \& Greed Index

# 

# \## Overview

# 

# This project analyzes the relationship between \*\*Hyperliquid trader performance\*\* and the \*\*Bitcoin Fear \& Greed Index\*\*.

# 

# The objective is to determine whether trader performance changes under different market sentiment conditions and identify behavioral patterns that could contribute to smarter trading strategies.

# 

# This project was completed as part of the \*\*Primetrade.ai Data Science Assignment\*\*.

# 

# \---

# 

# \# Objective

# 

# The primary goals of this project are to:

# 

# \- Analyze trader performance under different market sentiment conditions.

# \- Compare profitability across Fear, Neutral, Greed, Extreme Fear, and Extreme Greed.

# \- Measure trading metrics such as:

# &#x20; - Total Profit/Loss

# &#x20; - Average Profit/Loss

# &#x20; - Win Rate

# &#x20; - Average Trade Size

# &#x20; - Trading Direction (Long vs Short)

# \- Identify hidden behavioral patterns that could improve trading strategies.

# 

# \---

# 

# \# Datasets

# 

# \## 1. Hyperliquid Historical Trades

# 

# Contains historical executed trades including:

# 

# \- Account

# \- Coin

# \- Execution Price

# \- Direction

# \- Closed PnL

# \- Trade Size (USD)

# \- Fees

# \- Timestamp

# 

# \---

# 

# \## 2. Bitcoin Fear \& Greed Index

# 

# Contains daily Bitcoin market sentiment:

# 

# \- Date

# \- Sentiment Classification

# \- Fear \& Greed Score

# 

# \---

# 

# \# Methodology

# 

# The analysis followed a standard data science workflow.

# 

# \### Step 1 — Data Loading

# 

# Both datasets were loaded using Pandas.

# 

# \---

# 

# \### Step 2 — Data Exploration

# 

# Performed:

# 

# \- Dataset inspection

# \- Missing value analysis

# \- Column verification

# 

# \---

# 

# \### Step 3 — Data Cleaning

# 

# \- Converted trade timestamps to datetime format

# \- Created a common date column

# \- Converted sentiment dates into datetime

# 

# \---

# 

# \### Step 4 — Data Integration

# 

# Merged both datasets using the \*\*date\*\* column so every trade was assigned the market sentiment of the day it occurred.

# 

# Only \*\*6 trades\*\* had missing sentiment labels after merging, which were excluded from sentiment-based analysis.

# 

# \---

# 

# \### Step 5 — Performance Metrics

# 

# Calculated:

# 

# \- Total Trades

# \- Total Closed PnL

# \- Average Closed PnL

# \- Median Closed PnL

# \- Maximum Profit

# \- Maximum Loss

# \- Average Trade Size

# \- Total Trading Fees

# \- Win Rate

# 

# \---

# 

# \### Step 6 — Sentiment Analysis

# 

# Performance metrics were grouped by:

# 

# \- Extreme Fear

# \- Fear

# \- Neutral

# \- Greed

# \- Extreme Greed

# 

# The following metrics were compared:

# 

# \- Total Trades

# \- Total PnL

# \- Average PnL

# \- Win Rate

# \- Average Trade Size

# \- Total Fees

# 

# \---

# 

# \### Step 7 — Trading Behavior Analysis

# 

# Analyzed trading direction by simplifying trades into:

# 

# \- Long

# \- Short

# 

# Then compared Long vs Short behavior across different market sentiment categories.

# 

# \---

# 

# \### Step 8 — Per-Trader Validation

# 

# Performed a per-account comparison between Fear and Greed to verify that the observed trends were not driven by only a few high-volume traders.

# 

# \---

# 

# \# Visualizations

# 

# The notebook includes:

# 

# \- Average PnL by Market Sentiment

# \- Win Rate by Market Sentiment

# \- Total Profit by Market Sentiment

# \- Number of Trades by Market Sentiment

# \- Long vs Short Distribution by Market Sentiment

# 

# \---

# 

# \# Key Findings

# 

# \- Extreme Greed produced the highest average profit per trade.

# \- Fear also showed strong profitability compared to Neutral market conditions.

# \- Trading activity increased during Fear periods.

# \- Win rate varied across different market sentiment categories.

# \- Trading direction changed depending on market sentiment, indicating a behavioral bias.

# \- The per-trader validation confirmed that the observed patterns were not solely driven by a small number of accounts.

# 

# \---

# 

# \# Limitations

# 

# \- The Fear \& Greed Index is available only at the daily level and does not capture intraday sentiment changes.

# \- Closed PnL is assigned to the date the trade was closed rather than opened.

# \- Market sentiment alone does not explain all variations in trading performance.

# 

# \---

# 

# \# Technologies Used

# 

# \- Python

# \- Pandas

# \- NumPy

# \- Matplotlib

# \- Seaborn

# \- Jupyter Notebook

# 

# \---

# 

# \# Repository Structure

# 

# ```

# Sentiment/

# │

# ├── data/

# │   ├── historical\_data.csv

# │   └── fear\_greed\_index.csv

# │

# ├── notebooks/

# │   └── analysis.ipynb

# │

# ├── outputs/

# │

# ├── README.md

# ├── requirements.txt

# └── .gitignore

# ```

# 

# \---

# 

# \# How to Run

# 

# Clone the repository:

# 

# ```bash

# git clone <repository-url>

# ```

# 

# Create a virtual environment:

# 

# ```bash

# python -m venv venv

# ```

# 

# Activate it.

# 

# Windows:

# 

# ```bash

# venv\\Scripts\\activate

# ```

# 

# Install dependencies:

# 

# ```bash

# pip install -r requirements.txt

# ```

# 

# Run the notebook:

# 

# ```bash

# jupyter notebook

# ```

# 

# Open:

# 

# ```

# notebooks/analysis.ipynb

# ```

# 

# \---

# 

# \# Author

# 

# \*\*Dhruva R\*\*

# 

# B.Tech Computer Science Engineering

# 

# Dayananda Sagar University

# 

# Primetrade.ai Data Science Assignment

