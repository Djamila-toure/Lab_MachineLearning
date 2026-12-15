# Machine Learning labs

Two course labs on data representation and unsupervised learning, done as notebooks
(scikit-learn, sentence-transformers). They can be opened in Google Colab or run locally.

| Notebook | Topic | Data |
|----------|-------|------|
| [`01_feature_selection_vs_pca.ipynb`](01_feature_selection_vs_pca.ipynb) | Feature selection vs PCA for a classification task | Breast Cancer (scikit-learn) |
| [`02_transformer_topic_modeling.ipynb`](02_transformer_topic_modeling.ipynb) | Unsupervised topic modeling with transformer embeddings | 20 Newsgroups, 4 categories |

## Lab 1 – Feature selection vs PCA

Compares data representations for a binary classification problem.

- **Baseline:** Logistic Regression on standardised original features
- **Feature selection:** Mutual Information (filter) and Recursive Feature Elimination (wrapper)
- **Dimensionality reduction:** PCA
- **Protocol:** stratified k-fold cross-validation; accuracy, F1-score and mean training time

Findings: the baseline is already strong; feature selection keeps interpretability with little loss;
PCA gives a good trade-off at around 10 components.

## Lab 2 – Transformer-based topic modeling

Discovers topics in unlabelled text.

1. Encode documents with a pretrained sentence transformer (`all-MiniLM-L6-v2`)
2. Reduce dimensionality with PCA (also used for 2D visualisation)
3. Cluster with KMeans and DBSCAN, and compare them
4. Label each cluster with TF-IDF keywords

Findings: KMeans on PCA-reduced embeddings was the most stable and interpretable option;
DBSCAN was sensitive to its hyperparameters but useful to identify noise. The extracted keywords matched the
four themes of the subset (space, computer graphics, baseball, Middle East politics).

## Run it

```bash
pip install -r requirements.txt
jupyter notebook
```

These labs were done as part of a course; the task statements come from the course material.

## Author

Djamila Touré
