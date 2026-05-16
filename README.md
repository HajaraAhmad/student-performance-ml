# 🎓 Student Pass/Fail Prediction using Machine Learning

A binary classification model that predicts whether a student will **Pass or Fail**
based on academic and behavioural data.

## 📊 Dataset
- **Records:** 10 students
- **Features used:** Attendance Rate, Study Hours Per Week, Previous Grade
- **Target:** Pass (Final Grade ≥ 80) / Fail (Final Grade < 80)

## 🛠️ Technologies Used
| Tool | Purpose |
|------|---------|
| Python | Core language |
| pandas | Data loading & preprocessing |
| scikit-learn | Model training & evaluation |
| matplotlib | Visualisation |
| Google Colab | Development environment |

## ⚙️ Steps Performed
1. Loaded and explored the dataset
2. Checked for missing values
3. Created Pass/Fail target column from Final Grade
4. Applied StandardScaler for feature normalisation
5. Split data — 70% training / 30% testing
6. Trained Logistic Regression model
7. Predicted and evaluated on test set
8. Visualised predicted vs actual results

## ✅ Model Accuracy
**100%** on the test set using Logistic Regression.

## 📁 Files
- `ML_Task.ipynb` — Main notebook with full code and outputs
- `ML_Task_Report.pdf` — Project report

## 👩‍💻 Author
Hajara Ashroff — InspiHER{Tech} V4.0 · MLArena
