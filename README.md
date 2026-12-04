# Student Grade Prediction (Week 1)

Predicts final math grade (`G3`, 0–20 scale) on the UCI Student Performance dataset (`student-mat.csv`) using **Linear Regression**, **Ridge Regression** (with `StandardScaler`), and **Decision Tree Regression**.

## Setup & Execution

1. Create and activate a virtual environment:
   ```bash
   python -m venv .venv
   .venv\Scripts\activate

   pip install -r requirements.txt


2. Install dependencies:

pip install -r requirements.txt


3. Place student-mat.csv (semicolon ; separated) in the project root, then run:
python student_grade_prediction.py

Model Evaluation (80/20 Train-Test Split)

Model                        R²                 RMSE

Linear Regression            0.7241          2.3784
Ridge Regression             0.7291          2.3571
Decision Tree (max_depth=4)  0.6961          2.4962
Output
Prints test-set R² and RMSE for each model.

Saves actual_vs_predicted.png comparing actual vs. predicted G3 scores.

R