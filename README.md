# Crypto Price Forecasting Model

This project aims to build a predictive model for forecasting cryptocurrency prices using historical OHLC (Open, High, Low, Close) data. The model leverages time series analysis and machine learning techniques to predict future price movements.

## Project Structure

- `notebook.ipynb`: Jupyter notebook containing data exploration, preprocessing, model training, and evaluation.
- `dataset/dataset.csv`: Historical OHLC data for various cryptocurrencies.

## Features

- Data preprocessing and feature engineering from OHLC data.
- Exploratory data analysis and visualization.
- Model training using regression and/or deep learning approaches.
- Evaluation of model performance on unseen data.

## Getting Started

1. Clone the repository.
2. Install required Python packages (see notebook for details).
3. Open `notebook.ipynb` and follow the steps to run the analysis.

## Data

The dataset includes the following columns:
- `timestamp`
- `mint_address`
- `open`
- `high`
- `low`
- `close`
- Additional volume and market metrics

## Goals

- Build a robust model to forecast future cryptocurrency prices.
- Analyze feature importance and model interpretability.
- Compare different modeling approaches.

## Ignore all files in the dataset folder
*

## But keep this file so the folder is tracked
!.gitignore

## License

MIT License
