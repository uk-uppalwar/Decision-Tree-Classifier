# Decision-Tree-Classifier
Predicting heart disease using a Decision Tree Classifier in Python, with EDA, train-test split, confusion matrix and accuracy comparison between a default tree and a tuned tree (max_depth=5).
# Decision Tree Classifier: Heart Disease Prediction

This project predicts whether a person has heart disease (`target` = 1) or not (`target` = 0) using a **Decision Tree Classifier**, based on medical details like age, chest pain type, cholesterol and blood pressure.

## Project Files

- `dtc_2_12_26.py` : the full code with notes explaining each concept
- `heart.csv` : the dataset

## Dataset Columns

| Column | Meaning |
|---|---|
| age | Age of the patient |
| sex | Gender of the patient |
| cp | Chest pain type |
| trestbps | Resting blood pressure |
| chol | Cholesterol level |
| fbs | Fasting blood sugar |
| restecg | Resting ECG results |
| thalach | Maximum heart rate achieved |
| exang | Exercise-induced angina |
| oldpeak | Stress effect on the heart during exercise |
| slope | Slope of the ST segment |
| ca | Number of major blood vessels |
| thal | Stress-related blood disorder test result |
| target | 0 = no disease, 1 = heart disease |

## Steps Followed

1. Loaded the dataset and checked its structure
2. Checked null values and removed duplicate rows
3. Plotted the target distribution and checked outliers with box plots
4. Split the data into 80% training and 20% testing
5. Trained a Decision Tree Classifier (default settings)
6. Evaluated it using accuracy and a confusion matrix
7. Trained a second tree with `criterion='gini'` and `max_depth=5` and compared the accuracy

## Concepts Covered

- Root node, internal node and branch
- Gini impurity and entropy / information gain
- Confusion matrix (TP, TN, FP, FN)

## Tools Used

Python, Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn

## How to Run

1. Download or clone this repository
2. Install the libraries: `pip install pandas numpy matplotlib seaborn scikit-learn`
3. Keep `heart.csv` in the same folder as the code
4. Run `python dtc_2_12_26.py`

## Author

uk-uppalwar
