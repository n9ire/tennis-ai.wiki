## How the models work

### Elo preprocessing (core signal)
`scripts/elo.py` computes **pre-match Elo ratings** by processing matches in **strict chronological order**, which is critical to avoid any form of data leakage.

For each match:
- Each player’s **global Elo** is read *before* the match starts
- A **surface-specific Elo** (hard / clay / grass) is also tracked
- Elo ratings are updated **only after** the match result is known

This produces four Elo-related features:
- `player_a_elo`, `player_b_elo`
- `elo_diff`
- `elo_surface_diff`

Elo ratings capture underlying player strength in a way that raw rankings, age, or height simply can’t.  
In practice, adding Elo features improves out-of-sample accuracy by roughly **4–7 percentage points** compared to training without Elo.

---

### Feature engineering
All features are built using **only information available before the match**.

**Numeric difference features**
- `elo_diff`
- `elo_surface_diff`
- `rank_diff`
- `age_diff`
- `height_diff`

Using difference-based features helps reduce scale issues and encourages the model to learn *relative* advantages instead of absolute values.

**Categorical features**
- `surface`
- `round`
- `player_a_hand`
- `player_b_hand`

Categorical features are **one-hot encoded** during training.

Player names and match dates are kept in the dataset for **Elo calculation, joins, and analysis**, but they are **explicitly excluded** from model training.

---

### XGBoost pipeline
The main model is a gradient-boosted decision tree using `xgboost.XGBClassifier`.

Pipeline overview:
- Numeric features are passed through as-is
- Categorical features are one-hot encoded
- The model is trained using **chronological train/test splits** (no random shuffling)

Chronological splitting ensures the model is always tested on **future matches**, which prevents time-based leakage that would otherwise inflate results.

With Elo and engineered features included, the XGBoost model consistently reaches:
- **~70–75% accuracy**
- **~0.75–0.80 ROC AUC**

For tennis match prediction, which is inherently noisy and unpredictable, this is a solid result.

---

### Neural network baselines
Exploratory neural network models live in notebooks under `nns/`.

These are mostly small multi-layer perceptrons (MLPs) trained on the same engineered features. They’re useful as baselines, but they generally **underperform well-tuned XGBoost models** on this dataset due to:
- Relatively limited data per player
- Weaker inductive bias for tabular feature interactions
- Higher sensitivity to noise and feature scaling
