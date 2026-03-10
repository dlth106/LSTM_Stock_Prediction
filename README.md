## Stock Price Prediction using LSTM Neural Networks

The goal of this project is to build a deep learning model based on Long Short-Term Memory (LSTM-RNN_recurrent neural networks) model using Tensorflow/Keras to analyse and forecast Microsoft stock prices. The data used includes daily closing prices of the stock from February 8, 2013, to February 7, 2018.

### Project Overview

Stock price forecasting is an important task in financial analytics and investment decision-making. This project aims to build a **deep learning model using Long Short-Term Memory (LSTM) neural networks** to analyze historical stock data and forecast future stock prices.

The dataset contains daily stock information for Microsoft (MSFT), including opening price, closing price, highest price, lowest price, and trading volume. By learning patterns from historical time-series data, the model attempts to predict future price movements.


## Problem Statement

Financial markets generate large volumes of time-series data every day. Understanding these patterns can help investors and analysts make better trading decisions.

The objective of this project is to develop a **deep learning model capable of predicting future stock prices based on historical data**.


## Dataset

The dataset contains daily stock market data for **Microsoft (MSFT)** from **February 8, 2013 to February 7, 2018**.

### Dataset Features

| Feature | Description |
|------|------|
| index | Row index of the dataset |
| date | Trading date |
| open | Opening stock price |
| high | Highest price of the day |
| low | Lowest price of the day |
| close | Closing stock price |
| volume | Number of shares traded |
| Name | Stock ticker symbol (MSFT) |


## Time Series Analysis

The stock price data is treated as **time-series data**, where each observation depends on previous time steps.

Data preprocessing steps include:

- Sorting data by date
- Selecting relevant features
- Normalizing the data using scaling techniques
- Creating time sequences for model training

These steps help the LSTM model learn temporal patterns in the data.

---

## LSTM Model

**Long Short-Term Memory (LSTM)** is a type of Recurrent Neural Network (RNN) designed to capture long-term dependencies in sequential data.

Unlike traditional neural networks, LSTM can remember important information from previous time steps and use it to make predictions.

This makes LSTM particularly suitable for **time series forecasting**, such as stock price prediction.


## Results

The LSTM model successfully captures temporal patterns in Microsoft stock price movements and generates reasonable forecasts for future prices.

The predicted values closely follow the trend of the actual stock prices, demonstrating the ability of LSTM networks to model complex financial time-series data.

This shows that deep learning approaches such as LSTM can be useful tools for analyzing and forecasting stock market trends.




