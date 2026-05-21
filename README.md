# Predictive Maintenance with CNN-LSTM (Backblaze Dataset)

This repository contains a deep learning pipeline for predictive maintenance of hard drives using the Backblaze SMART dataset. 

## Project Pipeline
1. **Data Preprocessing:** Cleans constant columns, handles temporal discontinuities, and structures sequential data using sliding windows.
2. **Modeling:** Implements a hybrid CNN-LSTM architecture (Conv1D + LSTM) to capture both local feature patterns and temporal degradation trends.

## Setup
1. Clone this repository.
2. Install dependencies: `pip install -r requirements.txt`
3. Download the Backblaze dataset and place the CSV files in `./data/raw/`.
4. Run the notebook to preprocess the data and train the model.