**AI‑Powered Resume Screening & Candidate Evaluation**

This repository presents a machine‑learning‑driven system for automating resume screening and predicting hiring decisions. Using structured resume data and an XGBoost classifier, the project demonstrates how AI can support recruiters by identifying strong candidates efficiently and consistently.

“Automate resume screening using AI and ML techniques.”

**Project Overview**

Modern recruitment pipelines receive thousands of resumes, making manual screening slow and inconsistent. This project builds an AI‑powered model that predicts Hire vs Reject decisions based on candidate attributes.

Goals
Automate resume evaluation

Analyze candidate features such as skills, education, and certifications

Build a predictive model using XGBoost

Identify key factors influencing hiring decisions

Dataset
1,000 resumes

Features include:

Name, Skills, Experience, Education

Certifications, Job Role, Salary Expectation

Projects Count, AI Score

Target: Recruiter Decision (Hire/Reject)

**Data Preprocessing**

To prepare the dataset for modeling:

Filled missing certification fields

Split and one‑hot encoded multi‑valued skills

Cleaned column names and removed duplicates

Encoded categorical variables for model compatibility

**Feature Engineering**
Encoded Education, Job Role, and Certifications based on historical hire rates

Removed weak predictors such as Salary Expectation

Final dataset contained 24 optimized features

**Exploratory Data Analysis (EDA)**

Education Trends
Hiring likelihood: PhD > B.Tech > MBA

Job Role Insights
Most frequently hired roles:

Software Engineer

AI Researcher

Data Scientist

Certification Impact
Google ML Certification significantly boosts hiring probability

Deep Learning Specialization also valuable

“None” certification correlates with lowest hiring rate

**Model Building**

Algorithm
XGBoost Classifier

Data Split
60% Training

40% Testing

Evaluation Metrics
Precision

Recall

F1‑Score

Accuracy

**Model Results**

Metric	Score
Accuracy	100%
Precision	1.00
Recall	1.00
F1‑Score	1.00
The model achieved perfect performance on the dataset, indicating strong feature separability — though it also suggests the need for a larger, more diverse dataset to validate generalization.

**Key Insights**

Experience Matters: More years of experience increase hiring probability

Project Count: Strong correlation with positive hiring decisions

Certifications: Major boost to selection likelihood

Bias Risk: Heavy reliance on AI Score may introduce unintended bias

**Conclusion & Recommendations**

Successes
Built a complete AI‑driven resume screening pipeline

Achieved perfect classification metrics on the dataset

Future Improvements
Expand dataset size and diversity

Integrate NLP‑based resume parsing

Conduct fairness and bias audits

Explore ensemble and deep learning models
