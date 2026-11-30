
<div align="center">
  <img src="assets/logo.png" alt="ShopInsight AI Logo" width="180">

  # ShopInsight AI

  ### E-Commerce Purchase Intelligence & Decision-Support System

  **CMPT 310 – Artificial Intelligence | Group 13**

  **Milestones 1 & 2 — Implementation, Optimization and Final Evaluation**
</div>

**Team Members:** Arshdeep Kaur Saran, Marco Loi, Roman Preet Kaur, Tanush Dhoopar

---

## About the Project

ShopInsight AI is a machine learning system designed to predict whether an online shopping session will result in a purchase and estimate its purchase probability.

By analyzing browsing behaviour and session information, we investigate purchasing patterns and compare different artificial intelligence approaches to support e-commerce decision-making.

Our project explores traditional machine learning, ensemble learning, neural networks, hyperparameter optimization, class imbalance handling, and decision threshold selection.

## Dataset

We use the **[Online Shoppers Purchasing Intention Dataset](https://archive.ics.uci.edu/dataset/468/online+shoppers+purchasing+intention+dataset)** from the UCI Machine Learning Repository.

| Dataset Details | Value |
|---|---|
| Original sessions | 12,330 |
| Sessions after cleaning | 12,205 |
| Original input features | 17 |
| Processed features | 73 |
| Training sessions | 8,543 |
| Validation sessions | 1,831 |
| Test sessions | 1,831 |
| Target variable | Revenue |
| Prediction task | Binary classification |

The dataset includes browsing duration, page visits, visitor type, traffic information, and other session-related features. Approximately 15% of sessions result in a purchase, making class imbalance an important consideration.

## System Workflow

```mermaid
flowchart TD
    A[Online Shopping Session Data] --> B[Data Cleaning and Exploration]
    B --> C[Train, Validation and Test Split]
    C --> D[Feature Preprocessing]
    D --> E[Model Training]
    E --> F[Validation and Optimization]
    F --> G[Final Model Selection]
    G --> H[Held-Out Test Evaluation]
    H --> I[Purchase Prediction and Probability]
```

Preprocessing is fitted using training data, while model selection and optimization are performed using validation data. The held-out test set is used for final evaluation.

## Milestone 1 — Baseline Implementation

During Milestone 1, we established our initial machine learning pipeline and completed the following:

- **Data Exploration:** Examined data quality, feature distributions, purchasing patterns, and class imbalance.
- **Preprocessing:** Removed duplicates, encoded categorical features, standardized numerical features, and created stratified training, validation, and test sets.
- **Baseline Models:** Implemented Logistic Regression, Decision Tree, and K-Nearest Neighbors (KNN).
- **Model Evaluation:** Compared accuracy, precision, recall, F1-score, ROC-AUC, and average precision.
- **Feature Ablation:** Investigated the effect of removing PageValues.
- **Class Imbalance:** Examined balanced class weights and decision threshold optimization.
- **Prediction Demonstration:** Generated purchase predictions and estimated probabilities for sample shopping sessions.

The Decision Tree achieved the strongest baseline performance. Threshold optimization further improved its validation F1-score to **0.6799**.

## Milestone 2 — Advanced Models and Optimization

In Milestone 2, we extended our original implementation while retaining the same dataset and evaluation framework.

### 1. Gradient Boosting

- Implemented Gradient Boosting as an ensemble learning approach.
- Conducted hyperparameter optimization and cross-validation.
- Compared its performance with the original baseline models.
- Investigated decision threshold optimization.

Gradient Boosting achieved a baseline validation F1-score of **0.6603** and ROC-AUC of **0.9323**.

Reducing its decision threshold from 0.50 to 0.35 improved purchase recall from **60.84% to 70.98%** and increased its F1-score to **0.6744**, identifying 29 additional purchasing sessions.

### 2. Neural Network from Scratch

We implemented a feedforward neural network using NumPy without relying on a neural network training framework.

The implementation includes:

- Forward propagation
- ReLU and sigmoid activation functions
- Binary cross-entropy loss
- Backpropagation
- Mini-batch stochastic gradient descent
- Hyperparameter optimization
- Training and validation loss analysis

The optimized neural network improved its validation F1-score from **0.6226 to 0.6438**, slightly outperforming the scikit-learn neural network, which achieved 0.6381.

### 3. Additional Experiments

We conducted further experiments to investigate model behaviour and limitations:

| Experiment | Key Finding |
|---|---|
| L2 Regularization | Regularization did not improve the best neural network validation F1-score. |
| PageValues Ablation | Removing PageValues substantially reduced model performance. |
| Temporal Generalization | Performance decreased when evaluating models across different shopping periods. |
| Threshold Optimization | Adjusting classification thresholds improved purchase detection and the precision–recall balance. |

These experiments demonstrate that feature availability, model complexity, class imbalance, and temporal generalization are important factors in purchase prediction.

## Overall Model Performance

The following results were obtained using the validation dataset across both milestones.

| Model | Validation F1-Score | Milestone |
|---|---:|---|
| Logistic Regression | 0.5189 | 1 |
| Decision Tree | 0.6492 | 1 |
| K-Nearest Neighbors | 0.5192 | 1 |
| **Threshold-Tuned Decision Tree** | **0.6799** | **1** |
| Gradient Boosting | 0.6603 | 2 |
| Optimized Gradient Boosting | 0.6590 | 2 |
| Threshold-Tuned Gradient Boosting | 0.6744 | 2 |
| Neural Network from Scratch | 0.6226 | 2 |
| Optimized NumPy Neural Network | 0.6438 | 2 |
| Scikit-learn Neural Network | 0.6381 | 2 |

The threshold-tuned Decision Tree achieved the highest validation F1-score among the compared configurations, followed by threshold-tuned Gradient Boosting.

Our results demonstrate that increasing model complexity does not necessarily guarantee better classification performance.

## Final Model and Held-Out Test Evaluation

Based on validation F1-score, we selected the Decision Tree with a decision threshold of **0.65** as our final model.

The selected model was evaluated on 1,831 held-out test sessions without further threshold optimization.

| Evaluation Metric | Held-Out Test Result |
|---|---:|
| Accuracy | 89.30% |
| Precision | 64.15% |
| Recall | 71.33% |
| F1-Score | 0.6755 |
| ROC-AUC | 0.9041 |
| Average Precision | 0.6497 |

The validation F1-score of 0.6799 and test F1-score of 0.6755 indicate consistent performance across the validation and held-out test splits.

## Key Findings and Limitations

- **Class Imbalance:** Accuracy alone is insufficient for evaluating purchase prediction because purchasing sessions represent a minority of the dataset.
- **Feature Dependence:** PageValues contributes substantially to model performance, but its availability at prediction time requires careful consideration.
- **Model Complexity:** More complex models do not necessarily outperform simpler models.
- **Threshold Selection:** Decision thresholds significantly influence precision, recall, and purchase detection.
- **Temporal Generalization:** Reduced performance across shopping periods highlights the importance of evaluating models under changing data distributions.
- **Responsible Use:** Model predictions represent estimated purchase probabilities rather than guaranteed purchasing outcomes.

## Project Notebooks

### Milestone 1 — Baseline Implementation

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ArshSaran/ShopInsight-AI/blob/main/notebooks/ShopInsight_Milestone1.ipynb)

[View Milestone 1 Notebook](notebooks/ShopInsight_Milestone1.ipynb)

### Milestone 2 — Advanced Models and Final Evaluation

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ArshSaran/ShopInsight-AI/blob/main/notebooks/ShopInsight_Milestone2.ipynb)

[View Milestone 2 Notebook](notebooks/ShopInsight_Milestone2.ipynb)

The Milestone 2 notebook contains the cumulative implementation across both milestones, including the original baseline models, advanced experiments, final model evaluation, and project conclusions.

## Project Reports and Results

| Resource | Description |
|---|---|
| [Project Reports](reports/) | Project proposal and milestone reports |
| [Milestone 1 Results](results/) | Baseline evaluation, feature ablation, class imbalance, and threshold experiments |
| [Milestone 2 Results](results/Milestone2_Results/) | Advanced model comparisons, optimization results, additional experiments, and held-out test evaluation |
| [Notebooks](notebooks/) | Complete implementation and experimental outputs |

## Project Structure

```text
ShopInsight-AI/
├── assets/
│   └── logo.png
├── data/
├── notebooks/
│   ├── ShopInsight_Milestone1.ipynb
│   └── ShopInsight_Milestone2.ipynb
├── results/
│   ├── Milestone 1 result files
│   └── Milestone2_Results/
├── reports/
├── src/
└── README.md
```

## Tools & Technologies

**Python** · **Google Colab** · **NumPy** · **pandas** · **scikit-learn** · **Matplotlib** · **Seaborn** · **GitHub**

## Reproducibility

To reproduce our experiments:

1. Open the Milestone 2 notebook using the Google Colab link.
2. Run all notebook cells in order.
3. Review the model evaluation tables and visualizations.
4. Generate and export the experiment results using the provided code.

The notebook includes dataset retrieval, preprocessing, model training, optimization, evaluation, and result generation.

## Conclusion

Across both milestones, we developed a purchase prediction pipeline and systematically compared traditional machine learning, ensemble learning, and neural network approaches.

Our selected Decision Tree achieved a held-out test F1-score of **0.6755**, demonstrating consistent performance on unseen shopping sessions from the held-out split.

The project highlights the importance of feature quality, class imbalance handling, model selection, threshold optimization, and reliable evaluation when applying artificial intelligence to e-commerce purchase prediction.

## References

- Sakar, C., & Kastro, Y. (2018). Online Shoppers Purchasing Intention Dataset. UCI Machine Learning Repository. [https://doi.org/10.24432/C5F88Q](https://doi.org/10.24432/C5F88Q)
- [Scikit-learn Documentation](https://scikit-learn.org/stable/)
- [NumPy Documentation](https://numpy.org/doc/)

---

<div align="center">

**ShopInsight AI — CMPT 310 | Group 13**

Simon Fraser University

</div>
