# CSE 416: Introduction to Machine Learning — Assignments
**Institution:** University of Washington  
**Term:** Summer 2021

Seven assignments progressing from linear regression through neural network concepts, each applying a core ML technique to a real-world dataset in Python/Jupyter. Each assignment is a Git submodule pointing to its own private repository containing the notebook and data.

---

## Assignments

| # | Assignment | Dataset | Key Technique |
|---|-----------|---------|---------------|
| 1 | [House Prices](<(1) House Prices>) | King County home sales | `LinearRegression`, basic vs. advanced features, RMSE |
| 2 | [Ridge and LASSO](<(2) Ridge and LASSO>) | King County homes (1% subsample) | Feature engineering, `Ridge`/`Lasso`, `StandardScaler`, λ sweep |
| 3 | [Sentiment Analysis with Logistic Regression](<(3) Sentiment Analysis with Logistic Regression>) | Amazon food reviews | `CountVectorizer`, `LogisticRegression`, confusion matrix, L2 regularization |
| 4 | [Loan Safety with Decision Trees](<(4) Loan Safety with Decision Trees>) | LendingClub loan data | `DecisionTreeClassifier`, `GridSearchCV`, custom `RandomForest416` |
| 5 | [Education Data](<(5) Education Data>) | edX student enrollment (Kaggle) | Preprocessing pipeline, `RandomForestClassifier`, Kaggle submission |
| 6 | [k-means with Text Data](<(6) k-means with Text Data>) | Wikipedia people articles | From-scratch k-means, k-means++, TF-IDF, heterogeneity metric |
| 7 | [Recommendation with Text Data](<(7) Recommendation with Text Data>) | COVID-19 tweets (Apr 30, 2020) | NMF topic modeling, `TfidfVectorizer`, topic inspection |

---

## Repository Structure

Each assignment folder is a Git submodule. The outer repo (this one) is public and contains only READMEs; the `src/` directory inside each assignment is a private submodule holding the notebook and dataset.

```
Assignments/
├── (1) House Prices/                          → private submodule
├── (2) Ridge and LASSO/                       → private submodule
├── (3) Sentiment Analysis with Logistic Regression/ → private submodule
├── (4) Loan Safety with Decision Trees/       → private submodule
├── (5) Education Data/                        → private submodule
├── (6) k-means with Text Data/               → private submodule
└── (7) Recommendation with Text Data/        → private submodule
```
