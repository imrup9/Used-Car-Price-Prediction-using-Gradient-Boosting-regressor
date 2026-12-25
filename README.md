# Used Car Price Prediction using Gradient Boosting Regressor

This project provides a complete, end-to-end machine learning pipeline for predicting used car prices using a **Gradient Boosting Regressor**. 

The entire process, from data loading to model inference, is implemented in [car_price_prediction.ipynb](car_price_prediction.ipynb), making it easy to run and experiment with.

## Project Structure

- `data/`: Contains the dataset (`cardekho_imputated.csv`).
- `car_price_prediction.ipynb`: The primary Jupyter notebook containing:
  1. Data Loading & Inspection
  2. Data Cleaning & Preprocessing (OneHotEncoding & ColumnTransformer)
  3. Model Training (Gradient Boosting Regressor)
  4. Model Evaluation (MAE & R² Score)
  5. In-Memory Prediction Function & Sample Inference

## Dataset Features

- **brand**: Manufacturer of the car
- **model**: Model name
- **vehicle_age**: Age of the vehicle in years
- **km_driven**: Total kilometers driven
- **seller_type**: Type of seller (Individual/Dealer/Trustmark Dealer)
- **fuel_type**: Fuel type (Petrol/Diesel/CNG/LPG/Electric)
- **transmission_type**: Transmission type (Manual/Automatic)
- **mileage**: Fuel efficiency (km/l or km/kg)
- **engine**: Engine displacement in CC
- **max_power**: Maximum power in bhp
- **seats**: Number of seating capacity
- **selling_price**: Target variable (Price of the used car)

## How to Run

1. Open [car_price_prediction.ipynb](car_price_prediction.ipynb) in Jupyter Notebook, JupyterLab, or VS Code.
2. Ensure you have the required libraries installed (`pandas`, `numpy`, `matplotlib`, `seaborn`, `scikit-learn`).
3. Run all cells sequentially (`Kernel -> Restart & Run All`).
4. Use the built-in `predict_car_price(sample_data)` function at the end of the notebook to predict prices for new car configurations.
