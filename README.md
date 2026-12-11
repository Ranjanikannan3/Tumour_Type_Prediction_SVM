# Tumour Type Prediction Using Linear SVM

## Project overview
This project demonstrates a machine-learning classification workflow that predicts a tumour category from gene-expression measurements.

The reference use case has **many gene features and relatively few patient samples** (thousands of gene levels and approximately 100 patients). For this high-dimensional, small-sample setting, the project uses a **Linear Support Vector Machine (LinearSVC)**.

> **Important:** The included CSV is entirely synthetic demonstration data. It does not contain real patient information, has no clinical validity, and must not be used for diagnosis, screening, treatment, or any medical decision.

## Dataset

File: `tumour_gene_expression.csv`

- 100 synthetic patient records.
- 1,000 gene-expression feature columns (`gene_0001` to `gene_1000`).
- `patient_id`: synthetic patient identifier.
- `tumour_type`: target class (`Type_A`, `Type_B`, or `Type_C`).

Each row represents one synthetic patient. Gene columns are numeric expression-like measurements.

## Algorithm used: Linear Support Vector Machine (LinearSVC)

A Support Vector Machine finds a decision boundary that separates classes while maximizing the margin between the closest training examples and the boundary. A linear SVM uses a linear decision boundary.

### Why LinearSVC for this use case?
- The dataset has many features (genes) but relatively few samples.
- A linear model is generally a practical starting point in high-dimensional settings.
- It is comparatively efficient to train with many input columns.
- The learned model is simpler than a non-linear kernel model.

The notebook standardizes gene-expression columns using `StandardScaler` and trains `LinearSVC` in a scikit-learn `Pipeline`.

## Trade-offs: pros and cons

### Pros
1. **Works well with high-dimensional data:** Linear SVMs can handle many gene features.
2. **Efficient:** LinearSVC is often faster and more scalable than kernel SVMs for large feature counts.
3. **Regularization:** The margin and regularization parameter `C` help control model complexity.
4. **Less prone to overfitting than a highly flexible model in some settings:** A linear boundary can be a sensible baseline when the number of samples is small.

### Cons
1. **Linear boundary assumption:** It may not capture complex, non-linear relationships between genes and tumour classes.
2. **Sensitive to feature scaling:** Gene-expression features should be standardized.
3. **Small dataset limitation:** With only about 100 samples, measured performance can vary substantially depending on the train/test split.
4. **Not a clinical model:** Synthetic data and a simple experiment cannot establish medical usefulness.

## Alternative algorithm: RBF-kernel SVM

If an **RBF-kernel SVM** (`SVC(kernel="rbf")`) were used instead:
- It could learn non-linear decision boundaries and potentially capture more complex patterns.
- It may improve predictions if the true class boundaries are non-linear.
- It can also overfit a small dataset if `C` and `gamma` are not tuned carefully.
- Training can be more computationally expensive as the number of samples grows.
- The resulting decision function is less directly interpretable than a linear model.

**How the output may change:** The predicted tumour label for some patients may differ, and precision, recall, F1-score, and the confusion matrix may change. RBF is not guaranteed to perform better; compare both models using stratified cross-validation on suitable, representative data. In this small synthetic demonstration, results are only for learning.

## Evaluation metrics
The notebook reports:
- **Accuracy:** Overall proportion of correct predictions.
- **Precision:** Of the patients predicted as a class, how many belong to that class.
- **Recall (sensitivity):** Of the patients actually in a class, how many the model identifies.
- **F1-score:** Harmonic mean of precision and recall.
- **Confusion matrix:** Shows correct and incorrect class predictions.

For a medical research setting, class-specific recall/sensitivity is important, but metrics must be assessed on independent, representative data and interpreted by qualified clinical researchers.

## Run the project

Install dependencies:

```bash
pip install pandas numpy matplotlib scikit-learn jupyter
```

Keep the notebook and CSV in the same folder, then open `Tumour_Type_Prediction_SVM.ipynb` in Jupyter Notebook or VS Code and run the cells from top to bottom.

## Project files
- `README.md` — project explanation, algorithm choice, trade-offs, and alternative.
- `tumour_gene_expression.csv` — synthetic gene-expression dataset.
- `Tumour_Type_Prediction_SVM.ipynb` — complete preprocessing, training, prediction, and evaluation code.
