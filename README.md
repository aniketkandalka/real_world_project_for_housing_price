# Real World Housing Price Prediction 

##  Project Overview

This project is a Machine Learning-based Housing Price Prediction system that predicts the median house value using various housing-related features.

The project uses the **California Housing Dataset** and a **Random Forest Regressor** algorithm to predict house prices based on geographical location, population, income, number of rooms, and other attributes.

## 🎯 Project Objectives

- Understand a real-world Machine Learning workflow.
- Perform data preprocessing and cleaning.
- Handle missing values.
- Convert categorical data into numerical format.
- Train a Random Forest Regression model.
- Predict housing prices using new input data.
- Save and reuse the trained model using Joblib.

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- Joblib
- Git and GitHub

## 📂 Project Structure

```text
real_world_project_for_housing_price/
│
├── housing.csv          # Original housing dataset
├── input.csv            # Test input data
├── output.csv           # Predicted housing prices
├── main.py              # Main Python program
├── model.pkl            # Saved trained model (generated locally)
├── pipeline.pkl         # Saved preprocessing pipeline (generated locally)
├── .gitignore           # Files ignored by Git
└── README.md            # Project documentation
```

## ⚙️ Machine Learning Workflow

1. **Data Loading:** Load the California Housing dataset using Pandas.
2. **Data Splitting:** Split the dataset into training and testing sets using StratifiedShuffleSplit.
3. **Data Preprocessing:**
   - SimpleImputer – Handles missing numerical values using median.
   - StandardScaler – Standardizes numerical features.
   - OneHotEncoder – Converts categorical features into numerical format.
4. **Pipeline Creation:** Use Pipeline and ColumnTransformer to automate preprocessing.
5. **Model Training:** Train the model using Random Forest Regressor.
6. **Model Saving:** Save the trained model and preprocessing pipeline using Joblib.
7. **Prediction:** Load the saved model and predict house prices for new input data.
8. **Output:** Save the predicted results into output.csv.

## 🤖 Machine Learning Algorithm

**Random Forest Regression**

Random Forest is an ensemble learning algorithm that combines multiple decision trees to make predictions.

It is used here to predict continuous numerical values, such as house prices.

## ▶️ How to Run This Project

### 1. Clone the Repository

```bash
git clone https://github.com/aniketkandalka/real_world_project_for_housing_price.git
```

### 2. Navigate to the Project Folder

```bash
cd real_world_project_for_housing_price
```

### 3. Install Required Libraries

```bash
pip install pandas numpy scikit-learn joblib
```

### 4. Run the Python Program

```bash
python main.py
```

**Note:** On the first execution, the program trains the model and creates model.pkl and pipeline.pkl. On subsequent executions, it loads the saved files and performs predictions.

If the generated model files are unavailable, the program needs to train the model again using housing.csv.

## 📊 Output

The program generates an `output.csv` file containing:

- Original housing input features.
- Predicted `median_house_value` for each record.

## 🚀 Future Improvements

- Build a web application using Flask.
- Create an interactive user interface.
- Improve prediction accuracy through hyperparameter tuning.
- Deploy the model online.

## 👨‍💻 Author

**Aniket Kandalkar**

Electronics and Telecommunication Engineering Student

GitHub: [aniketkandalka](https://github.com/aniketkandalka)

---

⭐ If you find this project useful, feel free to explore and contribute!
