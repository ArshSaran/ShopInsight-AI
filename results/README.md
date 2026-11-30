
# Experiment Results

This directory contains the experimental results and visualizations from Milestones 1 and 2 of ShopInsight AI, developed for CMPT 310 (Group 13).

We evaluated traditional machine learning, ensemble learning, and neural network approaches to predict whether an online shopping session would result in a purchase.

Model comparison and optimization were performed using the validation set, followed by final evaluation on the held-out test set.

# Milestone 1 — Baseline Implementation

## 1. Results Files

| File | Description |
|---|---|
| `baseline_results.csv` | Performance metrics for the three baseline models |
| `pagevalues_comparison.csv` | Model performance with and without PageValues |
| `class_imbalance_results.csv` | Comparison of original and balanced class weights |
| `threshold_results.csv` | Precision, recall, and F1-score at different decision thresholds |

## 2. Visualizations

| File | Description |
|---|---|
| `class_distribution.png` | Number of purchase and non-purchase sessions |
| `dataset_exploration.png` | Product page visits, browsing duration, PageValues, and visitor-type analysis |
| `baseline_model_comparison.png` | Comparison of baseline model performance |
| `correctly_detected_purchases.png` | Number of actual purchases correctly identified by each model |
| `confusion_matrices.png` | Confusion matrices for all three baseline models |
| `roc_curves.png` | ROC curve comparison |
| `precision_recall_curves.png` | Precision-recall curve comparison |
| `pagevalues_comparison.png` | F1-score comparison with and without PageValues |
| `class_imbalance_comparison.png` | Effect of balanced class weights on model performance |
| `threshold_tuning.png` | Precision, recall, and F1-score across decision thresholds |
| `purchase_probabilities.png` | Example purchase probabilities from the Decision Tree |

## 3. Baseline Model Performance

| Model | Accuracy | Precision | Recall | F1-Score | ROC-AUC |
|---|---:|---:|---:|---:|---:|
| Logistic Regression | 0.8886 | 0.7971 | 0.3846 | 0.5189 | 0.8921 |
| Decision Tree | 0.8979 | 0.7004 | 0.6049 | 0.6492 | 0.9231 |
| KNN | 0.8837 | 0.7325 | 0.4021 | 0.5192 | 0.8067 |

The Decision Tree achieved the highest baseline F1-score and ROC-AUC. It correctly identified 173 of the 286 purchases in the validation set.

## 4. Experiment Findings

### PageValues Experiment

Removing PageValues significantly reduced performance across all three baseline models, demonstrating strong dependence on this feature.

### Class Imbalance Experiment

Balanced class weights improved recall for Logistic Regression and Decision Tree, although precision decreased.

### Decision Threshold Tuning

The highest validation F1-scores among the tested thresholds were:

- Decision Tree: 0.6799 at threshold 0.65
- Logistic Regression: 0.6425 at threshold 0.60

These thresholds were selected using validation data, not the held-out test set.

### Purchase Prediction Demonstration

The Decision Tree was used to generate predicted purchase outcomes and estimated purchase probabilities for example shopping sessions.

---

# Milestone 2 — Advanced Models and Final Evaluation

## 5. Results and Visualizations

The `Milestone2_Results/` folder contains 26 experimental result files, including 13 CSV files and 13 PNG visualizations.

| Experiment | Results and Visualizations |
|---|---|
| Gradient Boosting | Model performance and comparison with baseline models |
| Gradient Boosting Optimization | Hyperparameter search and cross-validation results |
| Threshold Optimization | Precision, recall, F1-score, and confusion matrix comparisons |
| NumPy Neural Network | Custom neural network performance |
| Neural Network Optimization | Hyperparameter configurations and evaluation metrics |
| Scikit-learn Comparison | Comparison between custom and library neural networks |
| Learning Curves | Training and validation loss across epochs |
| L2 Regularization | Effect of regularization on neural network performance |
| PageValues Ablation | Advanced model performance with and without PageValues |
| Temporal Generalization | Model evaluation on later shopping periods |
| Held-Out Test Evaluation | Final model performance and confusion matrix |

## 6. Gradient Boosting Findings

Gradient Boosting achieved a validation F1-score of 0.6603 and ROC-AUC of 0.9323.

Hyperparameter optimization produced an F1-score of 0.6590. Decision threshold optimization provided a greater improvement in purchase detection.

| Metric | Original Threshold | Optimized Threshold |
|---|---:|---:|
| Decision Threshold | 0.50 | 0.35 |
| Recall | 60.84% | 70.98% |
| F1-Score | 0.6603 | 0.6744 |

Threshold optimization identified 29 additional purchasing sessions at the cost of 46 additional false positives.

## 7. Neural Network Findings

A feedforward neural network was implemented from scratch using NumPy, including forward propagation, ReLU and sigmoid activation functions, binary cross-entropy loss, backpropagation, and mini-batch stochastic gradient descent.

| Model | Validation F1-Score |
|---|---:|
| Original NumPy Neural Network | 0.6226 |
| Optimized NumPy Neural Network | 0.6438 |
| Scikit-learn Neural Network | 0.6381 |

The optimized NumPy neural network achieved an accuracy of 89.79% and ROC-AUC of 0.9209, slightly outperforming the scikit-learn implementation in validation F1-score.

## 8. Additional Experiments

### L2 Regularization

L2 regularization did not improve the neural network's best validation F1-score. The configuration without regularization achieved the highest F1-score of 0.6438 among the tested regularization settings.

### Advanced PageValues Ablation

| Model | With PageValues | Without PageValues |
|---|---:|---:|
| Gradient Boosting | 0.6603 | 0.1235 |
| Optimized NumPy Neural Network | 0.6438 | 0.0651 |

Removing PageValues substantially reduced validation F1-scores, highlighting strong feature dependence and the importance of verifying feature availability at prediction time.

### Temporal Generalization

| Model | Later-Month F1-Score with PageValues |
|---|---:|
| Decision Tree | 0.5066 |
| Gradient Boosting | 0.5105 |

The reduced performance highlights the challenges of generalizing across different shopping periods and changing data distributions.

---

# Overall Project Results

## 9. Model Performance Across Both Milestones

| Model | Validation F1-Score | Milestone |
|---|---:|---:|
| Logistic Regression | 0.5189 | 1 |
| Decision Tree | 0.6492 | 1 |
| KNN | 0.5192 | 1 |
| **Threshold-Tuned Decision Tree** | **0.6799** | **1** |
| Gradient Boosting | 0.6603 | 2 |
| Optimized Gradient Boosting | 0.6590 | 2 |
| Threshold-Tuned Gradient Boosting | 0.6744 | 2 |
| Original NumPy Neural Network | 0.6226 | 2 |
| Optimized NumPy Neural Network | 0.6438 | 2 |
| Scikit-learn Neural Network | 0.6381 | 2 |

The threshold-tuned Decision Tree achieved the highest validation F1-score among the compared configurations, followed by threshold-tuned Gradient Boosting.

These results demonstrate that increasing model complexity does not necessarily improve classification performance.

## 10. Final Held-Out Test Evaluation

The Decision Tree with a decision threshold of 0.65 was selected based on validation F1-score and evaluated on 1,831 held-out test sessions without further threshold optimization.

| Evaluation Metric | Test Result |
|---|---:|
| Accuracy | 89.30% |
| Precision | 64.15% |
| Recall | 71.33% |
| F1-Score | 0.6755 |
| ROC-AUC | 0.9041 |
| Average Precision | 0.6497 |

The validation F1-score of 0.6799 and held-out test F1-score of 0.6755 demonstrate consistent performance across the two dataset splits.

## 11. Key Findings and Limitations

- Accuracy alone is insufficient for evaluating imbalanced purchase prediction.
- Decision threshold optimization improves purchase detection by adjusting the precision-recall trade-off.
- PageValues contributes substantially to model performance, but its availability at prediction time remains an important consideration.
- More complex models do not necessarily outperform simpler models.
- Temporal evaluation reveals limitations in generalization across shopping periods.
- Purchase probabilities represent model estimates rather than guaranteed purchasing outcomes.

## 12. Reproducibility

The complete preprocessing pipeline, model implementations, training procedures, experimental evaluations, and result generation code are available in:

`notebooks/ShopInsight_Milestone2.ipynb`

The final notebook contains the cumulative implementation across both milestones. All experiments can be reproduced by running the notebook cells in order using Google Colab.

## 13. Conclusion

Across both milestones, we developed and evaluated a complete machine learning pipeline for e-commerce purchase prediction.

The selected Decision Tree achieved a held-out test F1-score of 0.6755 and an accuracy of 89.30%. Our experiments highlight the importance of feature selection, class imbalance handling, threshold optimization, model comparison, and reliable evaluation.

