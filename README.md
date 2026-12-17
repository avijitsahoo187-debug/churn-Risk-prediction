# Customer Churn Risk Prediction
### Machine Learning Project (PBL)

## Academic Information

- **University:** Brainware University
- **Course:** BCA (MAWT)
- **Student Name:** Avijit Sahoo
- **Student Code:** BWU/BCM/24/012
- **Subject:** Machine Learning
- **Project Type:**  (PBL)Project-Based Learning 
- **Project Topic:** Churn Risk Prediction

---

## 1. Project Overview

The Customer Churn Risk Prediction project uses Machine Learning to predict whether a customer is likely to leave or discontinue a company's services.

Customer churn can affect business revenue, customer satisfaction, and long-term business growth. This project analyzes different customer-related factors, such as customer tenure, contract type, monthly charges, total charges, payment method, internet service, and subscribed services.

A Random Forest Classification model is trained using these factors to estimate the probability of customer churn.

The project also provides an interactive prediction simulator where users can enter customer details and receive a customer churn risk prediction.

## 2. Project Objectives

- Predict whether a customer is likely to leave a service.
- Analyze factors that may influence customer churn.
- Apply data cleaning and preprocessing techniques.
- Train a Random Forest classification model.
- Evaluate model performance using classification metrics.
- Identify customers with a higher probability of leaving.
- Build an interactive interface for testing new customer scenarios.

## 3. Technologies Used

| Technology | Purpose |
|---|---|
| Python | Main programming language |
| Pandas | Data manipulation |
| NumPy | Numerical operations |
| Scikit-learn | Machine Learning and preprocessing |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| KaggleHub | Dataset downloading |
| IPyWidgets | Interactive prediction interface |
| Jupyter Notebook | Development environment |

## 4. Dataset Information

**Dataset:** Telco Customer Churn Dataset

**Source:** [Kaggle – Telco Customer Churn](https://www.kaggle.com/datasets/blastchar/telco-customer-churn)

The project uses customer information, service subscriptions, account details, and historical churn status to train the machine learning model.

### Dataset Features

| Feature | Description |
|---|---|
| customerID | Unique customer identification number |
| gender | Customer gender |
| SeniorCitizen | Indicates whether the customer is a senior citizen |
| Partner | Whether the customer has a partner |
| Dependents | Whether the customer has dependents |
| tenure | Number of months the customer has stayed |
| PhoneService | Whether phone service is subscribed |
| MultipleLines | Whether multiple phone lines are subscribed |
| InternetService | Type of internet service |
| OnlineSecurity | Whether online security is subscribed |
| OnlineBackup | Whether online backup is subscribed |
| DeviceProtection | Whether device protection is subscribed |
| TechSupport | Whether technical support is subscribed |
| StreamingTV | Whether streaming TV is subscribed |
| StreamingMovies | Whether streaming movies are subscribed |
| Contract | Customer contract type |
| PaperlessBilling | Whether paperless billing is enabled |
| PaymentMethod | Customer payment method |
| MonthlyCharges | Monthly amount charged to the customer |
| TotalCharges | Total amount charged to the customer |
| Churn | Indicates whether the customer has left the service |

The `customerID` column is removed during preprocessing because it is not required for prediction.

## 5. Data Preprocessing

The following preprocessing steps are performed:

1. Duplicate records are removed.
2. The unnecessary customerID column is dropped.
3. The target variable is converted into binary classification:
   - `0` = No Churn
   - `1` = Churn
4. Numerical and categorical features are identified separately.
5. The dataset is divided into training and testing sets using an 80:20 ratio.
6. Missing numerical values are handled using median imputation.
7. Missing categorical values are handled using most-frequent imputation.
8. Numerical features are standardized using StandardScaler.
9. Categorical features are converted into numerical form using OneHotEncoder.

## 6. Machine Learning Algorithm

### Random Forest Classifier

This project uses the Random Forest Classification algorithm.

Random Forest is an ensemble learning algorithm that combines predictions from multiple decision trees to produce a final prediction.

It helps identify complex relationships between customer characteristics and their likelihood of leaving a service.

**Model Configuration:**

- Number of Estimators: 200
- Maximum Tree Depth: 12
- Class Weight: Balanced
- Random State: 42

The model is trained using the preprocessed training dataset and evaluated on unseen testing data.

## 7. Model Evaluation

The model's performance is evaluated using the following metrics:

- **Precision:** Measures how many predicted churn customers actually leave the service.
- **Recall:** Measures how many actual churn customers are correctly identified.
- **F1-Score:** Provides a balance between precision and recall.
- **ROC-AUC:** Measures the model's ability to distinguish between churn and non-churn customers.
- **PR-AUC:** Evaluates precision and recall performance.

A classification report and confusion matrix are also generated to understand prediction performance.

## 8. Interactive Customer Churn Risk Prediction

The project includes an interactive simulator built using IPyWidgets.

Users can select or enter:

- Customer Gender
- Senior Citizen Status
- Partner and Dependents Information
- Customer Tenure
- Phone Service
- Internet Service
- Online Security
- Online Backup
- Device Protection
- Technical Support
- Contract Type
- Payment Method
- Monthly Charges
- Total Charges
- Churn Alert Cutoff

After clicking **Predict Churn Risk**, the trained model calculates the probability of customer churn.

The result displays:

- Predicted churn probability.
- Selected alert threshold.
- High Churn Risk or Low Churn Risk status.
- Predicted customer churn status.

This makes it possible to test different customer scenarios without manually running the prediction code.

## 9. Project Workflow

1. Download or load the customer churn dataset.
2. Load and inspect the dataset.
3. Clean and preprocess the data.
4. Separate input features and target variable.
5. Split the dataset into training and testing sets.
6. Apply numerical and categorical preprocessing.
7. Train the Random Forest classifier.
8. Evaluate the model using performance metrics.
9. Generate a confusion matrix.
10. Use the interactive simulator to predict customer churn risk.

## 10. How to Run the Project

### Step 1: Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### Step 2: Open the Project

Open the project folder and launch the Jupyter Notebook.

### Step 3: Install Dependencies

```bash
pip install kagglehub pandas numpy scikit-learn matplotlib seaborn ipywidgets
```

### Step 4: Run the Notebook

Execute the notebook cells in order.

The notebook will load the customer churn dataset, train the model, evaluate its performance, and display the interactive prediction simulator.

## 11. Repository Structure

```text
Customer-Churn-Risk-Prediction/
│
├── churn_risk_prediction.ipynb
│
└── README.md
```

## 12. Conclusion

This project demonstrates how Machine Learning can be used to analyze customer information and predict potential customer churn.

By applying data preprocessing, Random Forest classification, and model evaluation techniques, the system estimates the probability of a customer leaving a service based on their account information, subscription details, and service usage patterns.

The interactive simulator makes the project easier to demonstrate and allows users to experiment with different customer conditions.

This approach can help businesses identify customers who may be at risk of leaving and take appropriate customer retention measures.

---

**Developed by:** Avijit Sahoo  
**Student Code:** BWU/BCM/24/012  
**Course:** BCA (MAWT)  
**University:** Brainware University  
**Project:** Machine Learning PBL

