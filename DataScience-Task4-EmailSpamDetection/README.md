# Email Spam Detection Using Machine Learning

## Project Overview
This project uses Natural Language Processing (NLP) and Machine Learning to classify SMS messages as Spam or Ham (Normal).

## Dataset
- Dataset: SMS Spam Collection
- Total messages after cleaning: 5,169
- Ham messages: 4,516
- Spam messages: 653

## Technologies Used
- Python Programming
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- NLP (TF-IDF)

## Project Workflow
1. Loaded and explored the dataset.
2. Removed unnecessary columns and duplicate messages.
3. Cleaned text messages.
4. Converted categories into numerical values.
5. Split data into training and testing sets.
6. Applied TF-IDF vectorization.
7. Trained Naive Bayes and Logistic Regression models.
8. Evaluated model performance.
9. Tested custom SMS messages.

## Model Performance

| Model | Accuracy |
|---|---:|
| Naive Bayes | 96.71% |
| Logistic Regression | 95.07% |

Naive Bayes performed better on this test dataset.

## Project Files
- Email_Spam_Detection.ipynb – Complete source code and analysis.
- spam.csv – Dataset.
- model_comparison.png – Model accuracy comparison.
- confusion_matrix.png – Confusion matrix visualization.

## Conclusion
The project successfully demonstrates how machine learning and NLP can identify spam messages. Naive Bayes achieved 96.71% accuracy and performed better than Logistic Regression on the test dataset.
