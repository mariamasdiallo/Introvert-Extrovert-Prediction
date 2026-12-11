# Introvert-Extrovert Prediction
This project uses a decision tree classifier to predict whether an individual is an introvert or extrovert based on behavioral characteristics using data from https://www.kaggle.com/competitions/playground-series-s5e7/overview


## Overview

The decision tree classifier achieved a testing accuracy of 97.27% and a validation accuracy of 96.69%, outperforming the majority-class validation baseline of 73.95%. The goal of this project was to predict whether an individual is an introvert or extrovert based on their behavioral and social characteristics. After exploring and preprocessing the data, I trained a decision tree classifier and limited its maximum depth to 3 to reduce overfitting. I received a Kaggle public score of 97.49%, and a private score of 96.62%.

## Data Description

The dataset was obtained from the Predict the Introverts from the Extroverts Kaggle competition and is provided in CSV format. The labeled dataset contains 18,524 observations, while the unlabeled Kaggle test dataset contains 6,175 observations.

The dataset contains seven predictive features:

- Numerical: Time_spent_Alone, Social_event_attendance, Going_outside, Friends_circle_size, and Post_frequency.
- Categorical: Stage_fear and Drained_after_socializing.

The target variable is Personality, which contains two classes: Introvert and Extrovert. The dataset contains 13,699 extroverts (73.95%) and 4,825 introverts (26.05%), indicating a class imbalance. The labeled dataset was divided into 70% training (12,966 observations), 15% validation (2,779 observations), and 15% testing (2,779 observations). Stratified sampling was used to preserve the class distribution across all three subsets.

## Preprocessing and Clean-up

Missing numerical values were replaced with the median, while missing categorical values were replaced with the mode. These values were calculated using only the training subset to prevent data leakage.

I examined whether missing categorical values were related to personality type using the original training subset. 
Introverts had higher missing-value rates for Stage_fear (15.37% compared
to 8.47%) and Drained_after_socializing (13.89% compared to
3.33%). Although this suggests a relationship between
missingness and personality type, I retained mode imputation
for simplicity.

The ID column was excluded from the model because it serves only as an identifier. No duplicate records or unexpected categorical values were found.

Using the IQR method, 1,653 potential outliers were identified in Time_spent_Alone. These observations were retained because the values were realistic and contained useful information for predicting personality. Further investigation showed that 93.54% of the potential outliers in the training subset were introverts.

The categorical features were one-hot encoded, and the target variable was encoded as 0 for Extrovert and 1 for Introvert. Standardization was explored, but unscaled features were used for the final decision tree because decision trees are not sensitive to feature scaling.

## Data Visualization

### Time Spent Alone

![Time Spent Alone by Personality](time_spent_alone.png)

Introverts generally spend more time alone than extroverts. The separation between the two distributions suggests that time spent alone is a useful predictor of personality.

### Drained After Socializing

![Drained After Socializing by Personality](drained_after_socializing.png)

Approximately 92.46% of introverts reported feeling drained after socializing, compared to only 1.78% of extroverts. This significant difference suggests that the feature is useful for predicting personality. It was also selected as the root feature in the final decision tree.

## Problem Formulation

This project is a supervised binary classification problem because the goal is to predict one of two personality classes using labeled data. The model uses seven behavioral and social features as inputs and predicts whether an individual is an introvert (1) or an extrovert (0). A decision tree classifier was selected because it can capture nonlinear relationships, does not require feature scaling, and provides interpretable decision rules. Accuracy was used as the primary evaluation metric to align with the Kaggle competition, while precision, recall, and F1-score were also examined due to the class imbalance.

## Model Training

Initially, I trained a decision tree classifier without restricting its maximum depth. The model achieved a training accuracy of 99.40% but a validation accuracy of 93.81%, indicating overfitting. To reduce overfitting, I experimented with maximum depths of 3, 5, 10, and 15. A maximum depth of 3 was selected because it achieved the highest validation accuracy of 96.69% while reducing overfitting. I also experimented with balanced class weights to address the class imbalance. However, the model without class weighting performed better and was selected as the final model.

## Model Performance

The final decision tree achieved a validation accuracy of 96.69%, outperforming both the majority-class baseline of 73.95% and the feature-based baseline of 92.44%.

The feature-based baseline used Time_spent_Alone to predict
personality. Individuals who spent four or more hours alone
were classified as introverts, while those who spent fewer
than four hours alone or had missing values were classified
as extroverts. This rule achieved a validation accuracy of 92.44%.

When evaluated on the held-out testing subset, the model achieved an accuracy of 97.27%, correctly classifying 2,703 out of 2,779 observations.

The model achieved an F1-score of 0.98 for extroverts and 0.95 for introverts, demonstrating strong performance across both personality classes despite the class imbalance.

| Evaluation | Accuracy |
|---|---:|
| Majority-Class Baseline | 73.95% |
| Feature-Based Baseline | 92.44% |
| Final Model (Validation) | 96.69% |
| Final Model (Testing) | 97.27% |
| Kaggle Public Score | 97.49% |
| Kaggle Private Score | 96.62% |

### Final Decision Tree

![Final Decision Tree](decision_tree.png)

The final decision tree was retrained using all 18,524 labeled observations for the Kaggle submission. The tree has a maximum depth of 3 and eight leaf nodes. Feeling drained after socializing was selected as the root feature, demonstrating its importance in predicting personality.

### Confusion Matrix

![Decision Tree Confusion Matrix](confusion_matrix.png)

The model correctly classified 2,024 extroverts and 679 introverts, with only 76 misclassifications out of 2,779 observations.

## Conclusion

The decision tree classifier successfully distinguished between introverts and extroverts based on behavioral and social characteristics. Limiting the maximum depth to 3 reduced overfitting and resulted in a testing accuracy of 97.27%. Overall, the results demonstrate that a simple decision tree can effectively classify personality within this dataset.

## Future Work

- Compare the decision tree with other classification models, such as Random Forest and Logistic Regression.
- Investigate whether additional behavioral features could improve classification performance.
- Explore methods to improve the recall of the minority class.

## Reproducing the Results

1. Clone or download this GitHub repository.
2. Download the dataset from the Kaggle competition linked below.
3. Extract the dataset into a folder named `playground-series-s5e7` within the project directory.
4. Install the required Python libraries: pandas, numpy, matplotlib, and scikit-learn.
5. Open `Introvert_Extrovert_Prediction.ipynb` in Jupyter Notebook.
6. Run all cells from top to bottom to reproduce the analysis, model evaluation, visualizations, and submission file.

## Repository Contents

- `README.md` - Project documentation.
- `Introvert_Extrovert_Prediction.ipynb` - Complete data analysis, preprocessing, model training, and evaluation.
- `time_spent_alone.png` - Numerical feature visualization.
- `drained_after_socializing.png` - Categorical feature visualization.
- `confusion_matrix.png` - Final model evaluation.
- `decision_tree.png` - Visualization of the final decision tree.
- `.gitignore` - Prevents dataset files from being uploaded to GitHub.

## References

- [Kaggle: Predict the Introverts from the Extroverts](https://www.kaggle.com/competitions/playground-series-s5e7)
- [Scikit-learn Documentation](https://scikit-learn.org/stable/)
- [DATA 3402 Course Materials](https://github.com/UTA-DataScience/DATA3402.Fall.2026)
- Walter Reade and Elizabeth Park (2025). Predict the Introverts from the Extroverts. Kaggle.