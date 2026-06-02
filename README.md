# Mobile Price Range Prediction

## 1. Problem Statement
Bob has started his own mobile company. He doesn't know how to estimate the price of the mobiles his company creates. He needs a model to predict a phone's price range based on its features.

## 2. Goal
Build a machine learning model to classify mobile phones into one of four price ranges (Low, Medium, High, Very High).

## 3. Dataset
*   **Source:** [Link to the Kaggle Dataset]
*   **Features:** Includes battery_power, ram, internal_memory, wifi, bluetooth, camera resolution, etc.
*   **Target:** price_range (0, 1, 2, 3)

## 4. Key Steps & Skills Demonstrated
*   **Data Cleaning:** (e.g., Handled missing values)
*   **EDA:** Used `matplotlib` and `seaborn` for visualizing feature relationships.
*   **Feature Engineering:** (e.g., Scaled features using StandardScaler)
*   **Modeling:** Trained and compared `Random Forest`, `XGBoost`, and `Logistic Regression` models.
*   **Evaluation:** Used `accuracy`, `precision`, and `recall` to find the best model.

## 5. Results
*   The XGBoost model achieved the highest accuracy of **92%** on the test set.
*   Key features driving price were found to be **RAM** and **Battery Power**.

## 6. How to Run This Project
1.  Clone the repository.
2.  Install the required libraries: `pip install -r requirements.txt`
3.  Run the Jupyter notebook: `Mobile_Price_Classification.ipynb`
