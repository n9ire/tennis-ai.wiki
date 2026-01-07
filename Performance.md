| Model | Accuracy | ROC AUC |
|------|--------|----------------|
| XGBoost V1-V3 | 70-75% | 80-85% |
| [XGBoost V4 (Latest Model)](https://github.com/n9ire/tennis-ai/blob/main/xgboost-models/xgboost-v4.ipynb) | 93.43% | 98.42% |
| Neural Network (PyTorch) | 57-64%| 70% |

✅ Accuracy: 0.9343
📈 ROC AUC: 0.9842

**ROC AUC (Area Under the Receiver Operating Characteristic Curve)** is a common metric for evaluating binary classifiers. It measures how well a model separates the positive and negative classes across all possible decision thresholds. An AUC of 1.0 is perfect, 0.5 is no better than random guessing, and higher values mean better discrimination. In simple terms, it tells you how good the model is at ranking winners above losers.