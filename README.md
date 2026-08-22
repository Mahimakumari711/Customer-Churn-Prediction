# Customer Churn Prediction

A Machine Learning project that predicts whether a customer is likely to churn based on customer demographics, account information, and service usage patterns. The goal is to help businesses identify at-risk customers and improve customer retention strategies.

#Onur Baltaci<br>
#datascience #datascienceproject #machinelearningproject #dataanalysis #exploratorydataanalysis 

## 🌐 Live Demo
👉 https://customer-churn-prediction-vvtwfdjkqzud8xnpvmbb7u.streamlit.app/

<img width="478" height="504" alt="Image" src="https://github.com/user-attachments/assets/7d156a83-c681-43c3-8cdc-efcc5f095087" />


## 📌 Project Overview

Customer churn is one of the most important challenges for subscription-based businesses. This project uses historical customer data to train a classification model that predicts customer churn.

The workflow includes:

- Data Cleaning and Preprocessing
- Exploratory Data Analysis (EDA)
- Feature Engineering
- Data Scaling and Encoding
- Model Training and Evaluation
- Churn Prediction

## 📂 Project Structure

```
Customer-Churn-Prediction/
│
├── notebook.ipynb          # Data analysis and model training
├── app.py                  # Prediction application
├── model.pkl               # Trained ML model
├── scaler.pkl              # Saved scaler
├── requirements.txt        # Dependencies
├── dataset.csv             # Dataset
└── README.md
```

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Pickle
- Streamlit 

## 📊 Dataset Features

The dataset contains customer-related information such as:

- Gender
- Senior Citizen Status
- Partner
- Dependents
- Tenure
- Phone Service
- Internet Service
- Contract Type
- Monthly Charges
- Total Charges

**Target Variable:**
- Churn (Yes/No)

## ⚙️ Machine Learning Workflow

### 1. Data Preprocessing
- Handling missing values
- Encoding categorical variables
- Feature scaling using StandardScaler

### 2. Exploratory Data Analysis
- Customer distribution analysis
- Churn rate visualization
- Correlation analysis

### 3. Model Building
- Train-test split
- Model training using classification algorithms
- Performance evaluation using accuracy and classification metrics

### 4. Prediction
- Accept customer inputs
- Apply preprocessing and scaling
- Predict churn probability

## 💡 Usage

1. Enter customer details.
2. Click the prediction button.
3. The model will predict whether the customer is likely to churn.

## 📷 Sample Output

```
Prediction: Yes 
```

or

```
Prediction: No 
```

## 🔮 Future Improvements

- Model deployment on streamlit platforms
- Real-time churn monitoring dashboard

## 📜 License

This project is open-source and used for education purpose.
