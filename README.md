# 🚨 Risk Alert Classifier

## Machine Learning Project | Customer Risk Prediction

A Machine Learning based application that predicts whether a customer is **Safe or Risky** based on their financial activity, credit information, payment history, and account behavior.

This project uses classification algorithms to identify potentially risky customers and provides an interactive web application built using Streamlit.

## 🔗 Project Links

- **Live Streamlit App:** [Risk Alert Classifier](https://risk-alert-classifier-spwhzaegflu36ulcgsszca.streamlit.app/)
- **GitHub Repository:** [Risk Alert Classifier](https://github.com/ahmedbhesania1/supervised-learning-project-3)
- **Project Explanation Video:** [Watch Video](https://drive.google.com/file/d/12s_BmbOk643os0i5aI201YXMEDwQwF7z/view?usp=sharing)

## 📌 Project Overview

Financial institutions need to identify customers who may have a higher risk of financial problems.

This project analyzes customer-related information and predicts their risk status using Machine Learning classification models.

The application allows users to enter customer details and receive a prediction along with the estimated risk probability.

### 🎯 Project Objectives

- Predict customer risk status using Machine Learning.
- Perform data preprocessing and handle missing values.
- Understand and handle imbalanced datasets.
- Train and compare different classification models.
- Evaluate models using appropriate performance metrics.
- Reduce False Negative predictions to identify risky customers more effectively.
- Deploy the final application using Streamlit.

## 📂 Dataset Information

The project uses a customer risk classification dataset containing approximately 4,600 records.

### Dataset Features

| Feature | Description |
|---|---|
| Customer ID | Unique customer identifier |
| Age | Customer age |
| Gender | Customer gender |
| Region | Customer location |
| Employment Type | Customer employment category |
| Annual Income | Yearly income in INR |
| Credit Score | Customer credit score |
| Credit Utilization Ratio | Percentage of available credit being used |
| Missed Payments | Number of missed payments in the last 12 months |
| Average Late Payment Days | Average number of days payments are delayed |
| Monthly Transaction Count | Number of monthly transactions |
| Monthly Spend | Monthly customer spending |
| Cash Advance Count | Cash advances in the last 6 months |
| Complaints | Customer complaints in the last 6 months |
| Failed Login Attempts | Failed login attempts in the last 3 months |
| Account Tenure | Duration of customer account |
| Last Transaction Date | Date of last customer transaction |
| Debt Balance | Current outstanding debt |
| Risk Status | Target variable: Safe or Risky |

### Target Variable

- `0` → Safe Customer
- `1` → Risky Customer

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Streamlit
- Machine Learning
- Data Preprocessing
- Classification Algorithms

## ⚙️ Project Workflow

1. Data Collection
2. Exploratory Data Analysis (EDA)
3. Data Preprocessing
4. Handling Missing Values
5. Train-Test Split
6. Handling Class Imbalance
7. Model Training
8. Hyperparameter Tuning
9. Model Evaluation
10. ROC Curve and AUC Analysis
11. Final Model Selection
12. Streamlit Web Application Development
13. Cloud Deployment

## 🤖 Machine Learning Models

The project explores multiple classification techniques:

- Logistic Regression
- Decision Tree Classifier
- Random Forest Classifier

The models are evaluated and compared to identify the most suitable model for customer risk prediction.

## 📊 Model Evaluation Metrics

The following metrics are used to evaluate model performance:

- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix
- ROC Curve
- AUC-ROC

**Special Focus:** False Negative (Type-II Error) reduction.

A False Negative occurs when an actually risky customer is incorrectly predicted as safe. Reducing this error is important for risk identification.

## 🌐 Streamlit Application

The project includes an interactive web application where users can:

- View the dataset and model evaluation results.
- Explore model performance.
- Adjust the risk prediction threshold.
- Enter customer details.
- Get a Safe or Risky prediction.
- View the predicted risk probability.

### 🚀 Live Application

[Click Here to Open Risk Alert Classifier](https://risk-alert-classifier-spwhzaegflu36ulcgsszca.streamlit.app/)

## 💻 How to Run Locally

### 1. Clone the Repository

```bash
git clone https://github.com/
```

### 2. Navigate to the Project Folder

```bash
cd risk-alert-classifier
```

### 3. Create a Virtual Environment

```bash
python -m venv venv
```

### 4. Activate the Virtual Environment

Windows PowerShell:

```powershell
.\venv\Scripts\Activate.ps1
```

### 5. Install Required Libraries

```bash
python -m pip install -r requirements.txt
```

### 6. Run the Streamlit Application

```bash
python -m streamlit run app.py
```

The application will open in your browser at:

`http://localhost:8501`

## 📁 Project Structure

```text
Risk-Alert-Classifier/
│
├── app.py
├── requirements.txt
├── README.md
├── Risk_Alert_Classifier_Dataset_4600.csv
│
└── Other Project Files
```

## 🔮 Future Improvements

- Improve model performance through additional tuning.
- Add more advanced customer risk analysis.
- Integrate real-time customer data.
- Improve dashboard visualization and reporting.
- Implement automated risk monitoring.
- Add explainable Machine Learning features.

## 👨‍💻 Author

**Ahmed Bhesania**

Aspiring Data Analyst | Machine Learning Learner

Skills: Python, SQL, Excel, Power BI, Statistics, Machine Learning

## 📌 Disclaimer

This project is developed for educational and learning purposes. Predictions are based on the dataset and trained model and should not be considered a substitute for professional financial risk assessment.

---

⭐ If you find this project interesting, feel free to explore the repository and try the live application.
