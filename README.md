# 📈 Stock Price Prediction

A machine learning project that analyzes historical stock market data for **Apple Inc. (`AAPL`)**, calculates technical indicators, and compares multiple regression models to predict stock closing prices. 🚀

👨‍💻 **Submitted By:** Arpit Mahajan & Dakshit Arora

---

## 🎯 Project Overview

This project walks through an end-to-end data science pipeline in Google Colab:
- 📊 **Data Collection:** Pulls over 45 years of historical stock data (**11,530 entries**) using `yfinance`.
- 🧹 **Data Cleaning:** Checks for missing values, drops unnecessary columns (`Dividends`, `Stock Splits`), and applies forward-filling.
- 📉 **Trend Analysis:** Computes 50-Day (`SMA_50`) and 200-Day (`SMA_200`) Simple Moving Averages to detect **Bullish** (Golden Cross) and **Bearish** (Death Cross) trends.
- 🤖 **Machine Learning:** Trains and evaluates **Linear Regression**, **Random Forest Regressor**, and **Support Vector Regression (SVR)** models.
- 🔮 **Future Forecasting:** Projects future stock closing prices and visualizes actual vs. predicted performance.

---

## 🛠️ Tech Stack & Libraries

- 🐍 **Python 3** (Google Colab)
- 📥 **yfinance** – Fetching historical stock market data
- 🐼 **pandas** & **NumPy** – Data manipulation and preprocessing
- 🧠 **scikit-learn** – Model training, scaling, and evaluation metrics
- 📊 **Matplotlib** – Visualizing trends, regression lines, confusion matrices, and model comparisons

---

## 📂 Dataset Details

- **Ticker:** `AAPL` (Apple Inc.)
- **Date Range:** December 12, 1980 – September 14, 2026
- **Total Records:** 11,530 rows (exceeding the 5,000-entry requirement)
- **Cleaned Features:** `Open`, `High`, `Low`, `Close`, `Volume`

---

## ⚙️ Workflow

1. **📥 Data Collection:** Fetched maximum available historical data for `AAPL`.
2. **🧹 Preprocessing:** Verified 0 missing values, dropped `Dividends` and `Stock Splits`, and converted `Date` to ordinal format (`Date_Ordinal`) for regression modeling.
3. **📈 Moving Averages:** Plotted the last 500 trading days alongside `SMA_50` and `SMA_200` to identify market trends.
4. **🧪 Train-Test Split:** Split the dataset into **80% training** and **20% testing** (`random_state=42`).
5. **🔮 Future Prediction:** Used the trained Linear Regression model to forecast the closing price 1 year ahead (`2027-09-14`: **$112.85**).
6. **📊 Evaluation & Classification:** Evaluated models using **MAE**, **MSE**, and **R² Score**, and converted price predictions into Up/Down movement to generate a **Confusion Matrix** and **Directional Accuracy**.

---

## 🏆 Model Comparison Results

| Model | MAE ↓ | R² Score ↑ | Directional Accuracy ↑ |
| :--- | :---: | :---: | :---: |
| **Linear Regression** | 36.78 | 0.4604 | 78.74% |
| **SVR (RBF Kernel)** | 5.74 | 0.9803 | 81.56% |
| **🌲 Random Forest** | **0.36** | **0.9997** | **99.78%** |

### 💡 Conclusion
The **🌲 Random Forest Regressor** is the best-performing model in this comparison, achieving an R² score of **~0.9997** and a directional accuracy of **99.78%**. While **Linear Regression** struggles to capture exponential growth and market volatility, non-linear models like **Random Forest** and **SVR** fit the historical price curve much more effectively.

---

## 🚀 How to Run

1. Open `Project - Stock Price Prediction.ipynb` in **Google Colab** or **Jupyter Notebook**.
2. Install dependencies if running locally:
   ```bash
   pip install yfinance pandas numpy matplotlib scikit-learn
