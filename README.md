Credit Scoring – Probability of Default (PD) Model

Project Overview

This project focuses on predicting the Probability of Default (PD) for loan applicants. The objective is to identify risky borrowers before making lending decisions using a structured credit scoring approach.

This is a binary classification problem:

1 → Default

0 → Non-default

The model outputs both class predictions and probability scores.

1️⃣ Exploratory Data Analysis (EDA) & Preprocessing
Performed deep analysis on dataset structure and Missing Value Handling.

Identified key risk drivers: OutstandingDebt, InterestRate, NumCreditInquiries, and Delayfromduedate.

Conducted distribution analysis to ensure data consistency for statistical modeling.

2️⃣ Weight of Evidence (WoE) & Feature Engineering
To ensure model stability and interpretability, variables were transformed using the Weight of Evidence (WoE) technique.

Binning: Segmented continuous financial variables into discrete risk groups.

Linearization: Transformed features to have a linear relationship with the log-odds of default, optimizing them for Logistic Regression.

Information Value (IV): Calculated IV to select the most predictive features and eliminate noise.

3️⃣ Model Architecture & Training
Train-Test Split: Employed a 70/30 split to validate the model on unseen data.

Algorithm: Implemented Logistic Regression (Scikit-Learn). Logistic Regression is chosen as the industry standard due to its transparency and alignment with regulatory requirements in banking.

4️⃣ Evaluation Metrics
The model was rigorously tested using metrics critical for credit risk:

ROC-AUC: To measure the model's discriminative power between good and bad borrowers.

Recall: Prioritized to ensure that "bad" borrowers are caught, minimizing the bank's exposure to risk.

Confusion Matrix: Analyzed to balance the trade-off between precision and recall.


🛡️ Credit Scoring – Probability of Default (PD) Model
📌 Project Overview
This project focuses on predicting the Probability of Default (PD) for loan applicants. The core objective is to develop a data-driven decision-making tool that identifies high-risk borrowers using a structured credit scoring framework.

🚀 Dual-Stage Deployment & Model Validation
What sets this project apart is the implementation of a two-stage pipeline to bridge the gap between model training and real-world application:

1️⃣ Internal Validation (prod_data_with_woe.xlsx)
Context: This dataset contains pre-transformed Weight of Evidence (WoE) values used during the development phase.

Objective: To validate the model's predictive power and performance metrics (Accuracy, ROC-AUC, Recall) within a "controlled environment."

Result: Confirmed that the Logistic Regression engine meets banking industry stability standards.

2️⃣ Real-World Deployment (test_data_real_values.xlsx)
Context: A completely "blind" dataset containing raw financial values (e.g., actual currency amounts, exact delay days) without any prior transformation.

Objective: To demonstrate the Manual Mapping Algorithm. The model dynamically scans this raw data, identifies the correct risk bins, and assigns WoE scores on the fly.

Outcome: Successfully automated the risk scoring process, outputting a final PD_Percent for new, unseen customers.
