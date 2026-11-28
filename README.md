# Ai-data-science
# Predicting Red Wine Quality from Chemical Properties

## Summary
This project uses machine learning in Python to predict whether a red wine is "good" (quality score of 6 or higher) or "not good" (5 or lower) using only its chemical measurements, such as acidity, sulphates, and alcohol.

## Dataset
Red Wine Quality dataset from the UCI Machine Learning Repository (Cortez et al., 2009): 1,599 wines, 11 chemical features, and a quality score from 0 to 10. After removing 240 duplicate rows, 1,359 wines were used. See `DATA_DOCUMENTATION.md` for details.

## Methods
1. Cleaned the data (checked for missing values, removed duplicates, checked outliers)
2. Explored the data with graphs
3. Split the data into 80% training and 20% testing
4. Trained and compared three models: Logistic Regression, Decision Tree, and Random Forest

## Results
The Random Forest performed best with about 75% accuracy, compared to a baseline of about 53% (always guessing the most common group). Alcohol and sulphates were the most important features.

## How to Run
1. Open `notebooks/analysis.ipynb` in Google Colab.
2. Upload `data.csv` to Colab using the folder icon on the left.
3. Choose Runtime > Run all.

## Files
- `PROJECT_IDEA.md`: project idea
- `DATA_DOCUMENTATION.md`: dataset documentation
- `data.csv`: dataset
- `notebooks/analysis.ipynb`: full analysis
