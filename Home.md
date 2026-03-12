# 📈 Stock Predictor Dashboard — Project Wiki

Welcome to the **Stock Predictor Dashboard Wiki**.

This project is a **data science and financial analytics platform** built with **Python and Streamlit** to analyze stock market data, visualize trends, and explore predictive insights.

The system combines **technical indicators, financial fundamentals, and machine learning concepts** into an interactive dashboard.

---

# 📚 Table of Contents

- Project Overview
- Application Architecture
- Main Application Files
- Data Sources
- Technical Indicators
- Prediction System
- Environment Configuration
- Running the Application
- Known Issues
- Future Improvements

---

# 🧠 Project Overview

The Stock Predictor Dashboard allows users to:

- Analyze historical stock price data
- Visualize technical indicators
- Explore company fundamentals
- Perform trend analysis
- View regression-based predictions
- Interactively explore financial data

The application is built using **Streamlit**, which allows rapid development of **data science dashboards** using Python.

---

# 🏗️ Application Architecture

The system architecture consists of:

User Browser
│
▼
Streamlit Web Interface
│
▼
Data Processing Layer
│
├── Pandas
├── NumPy
├── Scikit-Learn
│
▼
Data Sources
├── Yahoo Finance (yFinance)
└── Alpha Vantage API


---

# 📂 Main Application Files

The project currently contains **three major Python entry files**.

## 1️⃣ `main.py` (Original Version)

This was the **initial prototype of the application**.

It introduced:

- basic Streamlit interface
- stock price visualization
- simple data retrieval using `yfinance`

Purpose:

- Proof of concept
- Initial UI experiments
- Early financial charting

---

## 2️⃣ `main2.py` (Current Main Application)

`main2.py` is the **primary production version of the dashboard**.

This file includes:

- expanded dashboard interface
- technical indicators
- regression predictions
- Alpha Vantage fundamentals
- improved UI organization
- multiple analytics tabs

This is the file used when running the application:


streamlit run main2.py


---

## 3️⃣ `DayTrading.py`

This module focuses specifically on **short-term trading analytics**.

Features may include:

- short timeframe analysis
- momentum indicators
- quick trend visualization
- trading-focused indicators

This file can be used for experimentation with **day trading strategies**.

---

# 📊 Data Sources

The system pulls financial data from two main APIs.

## Yahoo Finance (yFinance)

Used for:

- historical stock prices
- open/high/low/close data
- trading volume

Example:


AAPL
TSLA
MSFT
GOOG


---

## Alpha Vantage API

Used for:

- company fundamentals
- financial statements
- company overview
- earnings information

Documentation:

https://www.alphavantage.co/documentation/

---

# 📉 Technical Indicators

The dashboard can visualize several indicators used in financial analysis.

Examples include:

### Moving Averages
Helps identify long-term and short-term trends.

### Rolling Statistics
Used to evaluate volatility and market behavior.

### Linear Regression
Provides basic predictive trend modeling.

### Trend Visualization
Highlights potential upward or downward market movement.

---

# 🤖 Prediction System

The application includes simple predictive modeling using:


scikit-learn


Current implementation focuses on:

- linear regression trend estimation
- price movement approximation

Important note:

> These predictions are **educational and experimental** and should **not be treated as financial advice**.

---

# 🔐 Environment Configuration

The project supports **two methods for storing API keys**.

## Option 1 — Streamlit Secrets

Create:


.streamlit/secrets.toml


Example:


ALPHAVANTAGE_API_KEY = "your_api_key_here"


---

## Option 2 — Environment Variables

Linux / Mac / Nobara:


export ALPHAVANTAGE_API_KEY="your_api_key_here"


Windows PowerShell:


setx ALPHAVANTAGE_API_KEY "your_api_key_here"


---

# ▶️ Running the Application

Start the Streamlit dashboard:


streamlit run main2.py


The app will be available at:


http://localhost:8501


---

# ⚠️ Known Issues

## TA-Lib Installation (Windows)

Installing **TA-Lib** on Windows can fail due to missing compiled dependencies.

Possible solutions:

- remove `ta-lib` if not required
- use precompiled wheels
- develop on Linux / WSL

---

## API Rate Limits

Alpha Vantage free tier has request limits.

If the limit is exceeded:

- wait before retrying
- cache responses where possible

---

# 🚀 Future Improvements

Potential features planned for the project:

### Machine Learning Enhancements

- LSTM price prediction
- Random Forest models
- model comparison dashboards

### Portfolio Tools

- portfolio tracking
- risk analysis
- diversification metrics

### Market Coverage Expansion

- cryptocurrency markets
- forex trading pairs
- commodities

### Real-Time Data

- websocket streaming
- live market dashboards

---

# 👨‍💻 Author

**Brandon Kanyi**

Fields:

- Data Science
- Financial Analytics
- Python Development
- Machine Learning Applications

---

# 📜 License

MIT License

---

# 📖 Additional Documentation

For more information see:

- README.md
- Source code comments
- Alpha Vantage API documentation
