# Multi-Output Time Series Forecasting using LSTM/GRU (PyTorch)

## 📌 Project Overview
This project implements LSTM and GRU models for time-series forecasting using the NIFTY-50 stock dataset (ONGC). The objective is to predict future stock values based on past observations.

---

## 📊 Dataset
- Source: Kaggle NIFTY-50 Stock Market Dataset  
- Stock Used: ONGC  
- Time Range: 2000 – 2021  
- Data Type: Time-series  

### Features Used
- Prev Close  
- Open  
- High  
- Low  
- Last  
- Close  

(Note: Large-scale features like Volume and Turnover were removed to avoid instability during scaling.)

---

## ⚙️ Machine Learning Pipeline
- Data Cleaning  
  - Removed duplicates  
  - Handled missing values using median  
  - Converted Date column to datetime  
- Feature Selection  
- Normalization using MinMaxScaler  
- Train-Test Split (80:20)  
- Sequence Creation (time-series chunks)

---

## 🔬 Experiments

### Case A (5 → 5)
- Input: Last 5 days  
- Output: Next 5 days  
- Multi-output prediction  

### Case B (10 → 5)
- Input: Last 10 days  
- Output: Next 5 days  
- Provides better temporal context  

---

## 🤖 Models Used

### LSTM Model
- 2 LSTM layers  
- Hidden size: 128  
- Dropout: 0.2  
- Fully connected output layer  

### GRU Model (Optional)
- Used for comparison  
- Faster training with similar performance  

---

## 📈 Evaluation Metrics
- MSE (Mean Squared Error)  
- RMSE (Root Mean Squared Error)  
- MAE (Mean Absolute Error)  

---

## 📉 Results
- Case B (10 → 5) performed better than Case A  
- Model captures overall trend of stock prices  
- Multi-step prediction introduces some noise  
- Errors remain within acceptable range  

---

## 📊 Visualization
- Date-wise plot of predicted vs actual values  
- Shows how well the model tracks stock trends  

---

## 🧠 Key Insights
- Multi-output forecasting leads to error accumulation  
- Feature scaling must be handled carefully  
- Removing large-scale features improves stability  
- LSTM performs well for time-series data  

---

## ✅ Conclusion
The LSTM model successfully captures time-series patterns in stock data. Case B (10 → 5) provides better prediction accuracy due to longer input context. While some deviation exists due to market volatility, the model gives a reasonable approximation of future stock values.

---

## 📁 Project Structure
MS22_Assignment/
│── code.ipynb
│── final_code_with_datewise.ipynb
│── ONGC.csv
│── README.md
