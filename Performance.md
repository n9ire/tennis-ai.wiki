| Model | Accuracy | ROC AUC |
|------|--------|----------------|
| XGBoost | 70-75% | 80-85% |
| Neural Network (PyTorch) | 57-64%| 70% |

**ROC AUC (Area Under the Receiver Operating Characteristic Curve)** is a common metric for evaluating binary classifiers. It measures how well a model separates the positive and negative classes across all possible decision thresholds. An AUC of 1.0 is perfect, 0.5 is no better than random guessing, and higher values mean better discrimination. In simple terms, it tells you how good the model is at ranking winners above losers.