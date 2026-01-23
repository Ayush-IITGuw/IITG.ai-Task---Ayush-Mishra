

# **Beyond the Box 2025 — IITG.AI Recruitment**  

### Ayush Mishra



This repository contains my solutions to IITG.AI Recruitment Hackathon 2025 — Beyond the Box, hosted on Kaggle.  

The task involves building a Machine Learning model that predicts the Occupation of citizens of Atlantis using demographic \& lifestyle attributes.



#### 🚀 Competition Overview



The challenge (hosted on Kaggle) involved:



\- Understanding and exploring the dataset  

\- Preprocessing mixed-type tabular data  

\- Training a machine learning classifier  

\- Generating predictions for the hidden test set  

\- Submitting a final `predictions.csv` to Kaggle



>**Evaluation Metric -->** Macro F1‑Score  





#### 📂 Repository Structure

IITG.ai-Task---Ayush-Mishra/
│
├── README.md
├── Task 1.ipynb
├── Task 2.ipynb
├── atlantis_citizens_final.csv
├── predictions.csv
└── test_atlantis_hidden.csv









#### 📊 Task 1 — Exploratory Data Analysis (EDA)



In Task 1.ipynb, I performed:



\- Data cleaning (missing values, duplicates)  

\- Feature-type identification  

\- Target distribution study  

\- Understanding correlations and key influencing factors  

\- Forming hypotheses for model development



#### 🤖 Task 2 — Modeling Pipeline



In Task 2.ipynb, the following steps were implemented:



1\. Preprocessing

\- Handling missing values  

\- Encoding categorical features (One-Hot)  

\- Scaling numerical features  





2\. Model Training

I experimented with classical ML models such as:

\- Logistic Regression  

\- Random Forest  

\- XGBoost 





3\. Model Evaluation

\- Evaluation based on Macro F1‑Score

\- I did Hyperparameter tuning with the help of GridSearchCV to improve score.





4\. Final Submission

\- Best-performing model trained on full dataset  

\- Predictions generated for `test_atlantis_hidden.csv`  

\- Saved output as `predictions.csv` 

