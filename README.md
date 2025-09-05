📊 Student Performance ETL Pipeline
📌 Project Overview

The goal is to build a simple ETL (Extract, Transform, Load) pipeline using Pandas and Scikit-learn on the StudentsPerformance dataset.

🛠️ Technologies Used

Python 

Pandas

Scikit-learn

Google Colab

📂 Dataset

Name: StudentsPerformance.csv

Source: Kaggle (Student Performance in Exams dataset)

Description: Contains student demographic information and exam scores in Math, Reading, and Writing.

🔄 ETL Pipeline Steps

Extract → Load dataset using Pandas

Transform →

Handle missing values (ffill)

Remove duplicate rows

Encode categorical variables (gender, race/ethnicity, lunch, etc.)

Scale numerical features (math, reading, writing scores)

Load → Save the processed dataset as Processed_StudentsPerformance.csv
