# Predictive Maintenance: Aircraft Engine Failure Prediction

This repository contains the code and resources for an end-to-end machine learning project focused on predicting the Remaining Useful Life (RUL) of aircraft turbofan engines.

## Problem Statement

Unscheduled maintenance and component failures in aircraft engines are major operational and financial challenges in the aviation industry. The goal of this project is to build a predictive maintenance model that can accurately estimate the RUL of an engine based on its sensor data, allowing for proactive maintenance scheduling to improve safety and reduce costs.

## Dataset

The project utilizes the Turbofan Engine Degradation Simulation Data Set provided by NASA. This dataset contains multivariate time-series data from simulated turbofan engines under various operational conditions.

## Methodology

1. **Exploratory Data Analysis (EDA):** Visualized sensor data to identify trends and patterns related to engine degradation.
2. **Feature Engineering:** Calculated the RUL for each cycle in the training data to serve as the target variable.
3. **Data Preprocessing:** Performed feature selection to remove low-variance and uninformative sensors, and applied StandardScaler to normalize the data.
4. **Model Training:** Trained a `RandomForestRegressor` model to learn the relationship between sensor readings and RUL.
5. **Hyperparameter Tuning:** Used `GridSearchCV` to systematically find the optimal hyperparameters for the model, improving its predictive performance.
6. **Model Evaluation:** The final, tuned model was evaluated on the unseen test set to measure its real-world performance.

## Results

The fine-tuned model achieved a **Final Root Mean Squared Error (RMSE) of 24.96** on the official test set. The analysis showed that the model is particularly accurate when predicting imminent failures (low RUL values), which is the most critical scenario for predictive maintenance.

## How to Run

1. Clone this repository.
2. The main workflow is contained in the Jupyter Notebook located in the `/notebooks` directory.
3. The trained model and scaler are saved as `.joblib` files in the main directory.

## Technologies Used

* Python
* Pandas
* Scikit-learn
* Matplotlib / Seaborn
* Jupyter Notebook
* Git
