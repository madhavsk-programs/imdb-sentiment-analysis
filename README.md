# IMDB Sentiment Classification

## Dataset
- IMDB Movie Reviews dataset (50,000 reviews).
- Two classes: **positive** and **negative**.

## Preprocessing
- Removed HTML tags and converted text to lowercase.
- Used **TF-IDF Vectorizer** with:
  - Max features = 10,000
  - n-grams = unigrams + bigrams
  - Removed English stopwords

## Models
We trained and compared two models:
1. **Logistic Regression**  
2. **Random Forest**  

(Optionally add SVM if you tried it)

## Evaluation Metrics
We used the following metrics:
- Accuracy
- Precision
- Recall
- F1-score

## Results (example)
| Model              | Accuracy | Precision | Recall | F1  |
|--------------------|----------|-----------|--------|-----|
| Logistic Regression| 0.89     | 0.89      | 0.89   | 0.89|
| Random Forest      | 0.85     | 0.86      | 0.85   | 0.85|

- Confusion matrices are included in the notebook.  
- Train vs Test accuracy plot shows that Logistic Regression generalizes better.  

## Files in this Repository
- `notebook.ipynb` – Jupyter Notebook with full code  
- `logistic_tfidf.joblib` – saved Logistic Regression model  
- `rf_tfidf.joblib` – saved Random Forest model  
- `model_metrics.csv` – metrics comparison  
- `README.md` – this file  

## How to Run
1. Install requirements:
   ```bash
   pip install pandas scikit-learn matplotlib
