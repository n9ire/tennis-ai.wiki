## Why XGBoost Works Well

**Structured Data Performance**  
Tennis data is mostly tabular: rankings, surfaces, form indicators, and head-to-head stats. XGBoost is built for exactly this kind of data.

**Non-Linear Feature Interactions**  
XGBoost naturally learns interactions like surface-specific strength, ranking gaps adjusted by form, and subtle matchup effects without a ton of manual work.

**Robustness on Limited or Noisy Data**  
Sports data is messy. XGBoost handles missing values and noise well and performs reliably on small to medium datasets.

**Interpretability**  
Feature importance scores and tree structures make it easier to understand *why* the model is making certain predictions.