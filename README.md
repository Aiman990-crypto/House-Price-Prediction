🏠 House Price Prediction
This project predicts house prices based on features such as area (square footage), number of bedrooms, and other property attributes. The model is built using Python and Gradient Boosting Regressor from scikit-learn.

📌 Project Overview
The goal of this project is to:
Load and preprocess the dataset
Handle missing values and scale features
Train a regression model to predict house prices
Evaluate the model using  MAE, and RMSE
Visualize actual vs predicted prices

📂 Dataset
The dataset contains the following columns:
price — Price of the house (target variable)
area — Square footage of the house
bedrooms — Number of bedrooms
bathrooms — Number of bathrooms
stories — Number of floors
parking — Number of parking spaces


Categorical features such as:
mainroad_yes — Whether the house is near the main road
guestroom_yes — Whether there is a guestroom
basement_yes — Whether there is a basement
hotwaterheating_yes — Whether there is hot water heating
airconditioning_yes — Whether there is air conditioning
prefarea_yes — Whether the location is preferred
furnishingstatus_semi-furnished — Semi-furnished status
furnishingstatus_unfurnished — Unfurnished status

🛠 Technologies Used
Python
Pandas — Data handling
NumPy — Numerical operations
Matplotlib & Seaborn — Data visualization
Scikit-learn — Model training and evaluation

🚀 Steps to Run the Project
Clone this repository 

Install the required libraries:
pip install pandas numpy matplotlib seaborn scikit-learn
Place the dataset (Housing.csv) in the same folder.

Open the Jupyter Notebook:
jupyter notebook house_price_prediction.ipynb

Run all cells to:
Preprocess the dataset

Train the model:
View results and evaluation metrics

📊 Model Used
We use GradientBoostingRegressor because it:
Handles non-linear relationships well
Works efficiently with mixed feature types
Provides strong predictive accuracy

📈 Evaluation Metrics:
MAE (Mean Absolute Error) — Average error in prediction
RMSE (Root Mean Squared Error) — Penalizes large prediction errors

📌 Results:
MAE & RMSE indicate high predictive accuracy.

📷 Visualization
Scatter plot of Actual vs Predicted prices to visually inspect performance.

This project is a part of AI/ML  Internship at DevelopersHub Cooperation