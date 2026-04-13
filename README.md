# Crime Data Analysis and Forecasting: PySpark & Time Series

## Overview
This project provides an end-to-end pipeline for analyzing historical crime data and forecasting violent crime trends. Built specifically to examine the impact of the April 2020 lockdown, the workflow leverages **PySpark** and **Spark SQL** for large-scale data processing and exploratory data analysis (EDA). To predict future crime rates, the project implements and compares three distinct time series forecasting models: **ARIMA**, **SARIMA**, and **LSTM**.

## Tech Stack
* **Data Processing:** PySpark, Spark SQL
* **Cloud Storage:** Azure Storage Blob
* **Modeling & Forecasting:** Statsmodels (ARIMA/SARIMA), TensorFlow/Keras (LSTM)
* **Evaluation Metrics:** Root Mean Squared Error (RMSE)

## Key Components
* **Data Ingestion & Preprocessing:** Extracts raw crime data from Azure Storage. Utilizes PySpark to efficiently clean the dataset, handle missing values, and drop irrelevant columns.
* **Exploratory Data Analysis (EDA):** Leverages Spark SQL to aggregate crime data by type and month, uncovering baseline patterns, seasonal trends, and anomalies.
* **Predictive Modeling:** Trains both statistical (ARIMA, SARIMA) and deep learning (LSTM) models to forecast violent crime rates, with a specific focus on the lockdown period.
* **Model Evaluation:** Benchmarks model performance against one another using RMSE to determine the most accurate forecasting approach.

## Getting Started

### Prerequisites
You will need active access credentials to the Azure Storage account hosting the historical crime dataset.

### Installation
Install the core dependencies required to run the data processing and modeling scripts:
```bash
pip install pyspark azure-storage-blob statsmodels tensorflow
