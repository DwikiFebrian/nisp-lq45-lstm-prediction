# nisp-lq45-lstm-prediction  
📈 **Stock Price Prediction: NISP vs LQ45 Analysis with LSTM**

![R](https://img.shields.io/badge/R-4.0%2B-blue)
![Keras](https://img.shields.io/badge/Keras-TensorFlow-orange)
![Tidyverse](https://img.shields.io/badge/Tidyverse-Data%20Analysis-green)

A comprehensive R script for predicting **NISP stock prices** using both univariate and multivariate LSTM models with **LQ45 index** as a feature.

---

## 📋 Overview

This single R script performs:
- **Data loading and preprocessing** of stock price data  
- **Univariate LSTM** prediction using NISP's historical data  
- **Multivariate LSTM** prediction incorporating LQ45 index  
- **Beta coefficient analysis** between NISP and LQ45  
- **Performance evaluation** and visualization  

---

## 🎯 Key Features

- **Dual Model Approach**: Compare univariate vs multivariate LSTM performance  
- **Time Series Analysis**: 173 monthly data points (2010–2024)  
- **Beta Calculation**: Measure stock sensitivity to market index  
- **Comprehensive Visualization**: Actual vs Predicted plots  

---

## 📊 Dataset Structure

The dataset contains:
- `Tanggal`: Date (monthly)  
- `Terakhir`, `Pembukaan`, `Tertinggi`, `Terendah`: Stock prices  
- `Vol.`: Trading volume  
- `Perubahan PWON`, `Perubahan NISP`, `Perubahan LQ45X`: Percentage changes  
- **Data period:** February 2010 – June 2024  

---

## 🚀 Quick Start

### Prerequisites
```r
install.packages(c("tidyverse", "keras", "readr"))
```

### Run the Script
```r
source("nisp_lq45_analysis.R")
```

---

## 📈 Model Performance

### Univariate LSTM (NISP only)
- **MSE:** 56.75  
- **RMSE:** 7.53  
- **MAE:** 5.38  

### Multivariate LSTM (NISP + LQ45)
- **MSE:** 0.79  
- **RMSE:** 0.89  
- **MAE:** 0.54  

### Beta Analysis
- **Covariance:** 0.161  
- **Beta Coefficient:** 0.161  
- **Interpretation:** NISP has moderate positive correlation with LQ45  

---

## 🔧 Code Structure

The script follows this workflow:

1. **Data Loading & Cleaning**  
   - Read CSV data  
   - Handle missing values and formatting  
   - Convert percentage strings to numeric  

2. **Feature Engineering**  
   - Create lag features for time series  
   - Normalize data using scaling  
   - Prepare sequences for LSTM input  

3. **Univariate LSTM Model**  
   - Single feature (NISP historical data)  
   - 50 LSTM units, 4 timesteps lookback  
   - Adam optimizer, MSE loss  

4. **Multivariate LSTM Model**  
   - Multiple features (NISP + LQ45 historical data)  
   - 64 LSTM units, 3 timesteps lookback  
   - Enhanced feature set  

5. **Beta Coefficient Calculation**  
   - Covariance and variance analysis  
   - Risk measurement relative to market  

6. **Visualization & Evaluation**  
   - Prediction vs actual plots  
   - Performance metrics calculation  
   - Model comparison  

---

## 📁 Outputs Generated

**Console Output:** Performance metrics (MSE, RMSE, MAE, Beta)  

**Plots:**  
- Actual vs Predicted comparison charts  
- Scatter plot with regression line for beta analysis  

**Processed Data:** Cleaned datasets with engineered features  

---

## 🎪 Key Functions

### Data Preparation
```r
# Create lag sequences for time series
create_lag_features <- function(data, timesteps) {
  map_dfc(1:timesteps, ~lag(data, .x)) %>%
    set_names(paste0("lag", 1:timesteps)) %>%
    bind_cols(value = data) %>%
    drop_na()
}
```

### LSTM Model Building
```r
build_lstm_model <- function(units, input_shape) {
  keras_model_sequential() %>%
    layer_lstm(units = units, input_shape = input_shape) %>%
    layer_dense(units = 1)
}
```

---

## 💡 Insights

- **Multivariate Superiority:** Incorporating LQ45 data significantly improves prediction accuracy  
- **Market Correlation:** Beta of 0.161 indicates NISP moves with the market but less volatile  
- **Time Patterns:** 3–4 month historical data provides optimal predictive power  
- **LSTM Effectiveness:** Recurrent networks successfully capture stock price temporal dependencies  

---

## ⚠️ Important Notes

- **Data Frequency:** Monthly data may not capture short-term volatility  
- **Market Conditions:** Model trained on historical data may not predict black swan events  
- **Stationarity:** Consider differencing or transformation for non-stationary series  

---

## 🔮 Future Enhancements

Potential improvements for the script:
- Add hyperparameter tuning with grid search  
- Incorporate additional technical indicators  
- Implement walk-forward validation  
- Add volatility clustering (GARCH) features  
- Extend to multivariate with more stocks  

---

## 📄 License

**MIT License** – feel free to use for educational and research purposes.

---

## ❗ Disclaimer

This analysis is for **educational purposes only**.  
Not intended for investment advice. Always conduct your own research before making investment decisions.
