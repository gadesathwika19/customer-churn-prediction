# Customer Churn Prediction

##  Project Overview

This project builds a machine learning model to predict whether a customer will churn.  
Customer churn prediction helps businesses identify customers who are likely to leave and take preventive actions to retain them.

---

##  Business Objective

The main goal is to identify potential churners so that the company can:

- Offer retention discounts
- Improve customer engagement
- Reduce revenue loss
- Increase long-term customer value

Since losing customers directly impacts revenue, recall for churn is considered more important than overall accuracy.

---

##  Dataset

- Public dataset from Kaggle (Telco Customer Churn dataset)
- Contains customer demographics, services subscribed, tenure, billing details, and churn status
- Target variable: `Churn` (Yes/No)

---

##  Project Workflow

###  Business Understanding
Understanding why churn prediction is important for business decision-making.

###  Data Cleaning
- Handled missing values
- Converted data types
- Removed unnecessary columns (e.g., customerID)

###  Exploratory Data Analysis (EDA)
- Analyzed churn distribution
- Observed higher churn for:
  - Month-to-month contracts
  - Customers with low tenure

###  Feature Engineering
- Converted categorical variables into numerical format using one-hot encoding
- Split dataset into training and testing sets (80/20)

###  Model Training

The following models were trained and evaluated:

- Logistic Regression
- Decision Tree
- Random Forest

###  Model Evaluation Metrics

- Accuracy
- Precision
- Recall
- Confusion Matrix
- ROC-AUC Score

Due to class imbalance, ROC-AUC and Recall were prioritized over Accuracy.

###  Model Comparison

ROC curves were plotted to compare model performance.

Random Forest achieved the best overall performance.

###  Threshold Tuning

To improve churn detection:

- Default threshold (0.5) was reduced
- Recall increased
- Precision decreased (precision–recall tradeoff)

This approach better aligns with business needs, as identifying churners is more critical than avoiding false alarms.

---

##  Key Insights

- Customers with month-to-month contracts have significantly higher churn rates.
- Customers with shorter tenure are more likely to churn.
- Contract type and tenure are strong predictors of churn.
- Random Forest performed best among tested models.

---

##  Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

---

##  Future Improvements

- Hyperparameter tuning using GridSearchCV
- Cross-validation
- Deploying model using Flask or FastAPI
- Testing on larger real-world datasets
- Cost-sensitive learning for churn optimization

---

##  What I Learned

- Handling imbalanced datasets
- Comparing multiple models using ROC-AUC
- Understanding precision–recall tradeoff
- Performing threshold tuning to align with business objectives
- Building a structured end-to-end ML workflow
