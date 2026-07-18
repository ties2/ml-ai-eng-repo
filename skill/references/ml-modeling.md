# ML Modeling Reference

Contents: algorithm selection · feature engineering · data splitting & leakage
· training discipline · HPO · metrics · imbalance · ensembles · time series ·
NLP/CV/recsys · RL.

## Algorithm selection (tabular first — most industry ML is tabular)

- **Gradient boosting (LightGBM/XGBoost/CatBoost) is the tabular default.**
  LightGBM for speed/scale, CatBoost when categorical-heavy with minimal
  tuning, XGBoost as the battle-tested classic. Deep learning on tabular
  rarely beats tuned GBMs — demand evidence before choosing it.
- **Always train the dumb baseline first** (majority class / mean, then
  logistic/linear regression). It defines "good", catches leakage (suspicious
  perfection), and sometimes ships — interpretable + 3ms latency wins many
  real requirements.
- Small data (<10k rows): linear models + regularization, strong CV
  discipline; every extra parameter is a liability.
- Latency-critical: linear/logistic (µs), small GBM (ms), distilled NN.
- Interpretability required: linear + monotonic GBM + SHAP; "we used SHAP on
  a black box" doesn't always satisfy regulators — ask what the requirement is.

## Feature engineering

Highest-ROI, in rough order: fix data quality → domain ratios/differences
(price per sqm, days since last event) → aggregations over entities
(user 30-day counts/sums — with point-in-time correctness!) → categorical
encoding (one-hot ≤ ~50 cats; target encoding with CV-fitting above; native
categorical support in LightGBM/CatBoost) → datetime decomposition (dow,
hour, seasonality, cyclic sin/cos) → text/image embeddings as features.
Every feature must be computable at serving time with the same code —
train/serve skew starts here.

## Splitting & leakage (the classic silent killer)

- Split **before** any fitted preprocessing; fit scalers/encoders/imputers on
  train only (put them in the Pipeline so this is structural, not
  disciplinary).
- Grouped data → GroupKFold (all rows of a user/session on one side).
  Temporal data → time-based split, never random. Duplicate/near-duplicate
  rows → deduplicate before splitting.
- Leakage smells: a feature that is a proxy for the label (post-outcome
  fields), test metric ≈ 1.0, big train/prod gap. Audit features by asking
  "is this known *at prediction time*?"
- Keep a frozen test set used exactly once per candidate for the promotion
  decision; tune on validation (or CV) only.

## Training discipline

Reproducibility: seed everything, pin versions, log data hash + git SHA +
params + metrics to MLflow/W&B for *every* run (a run that isn't logged
didn't happen). Overfit-one-batch as a NN sanity check. Early stopping on
validation for GBMs/NNs. Track training cost; it's part of the trade-off.

## Hyperparameter optimization

**Optuna** is the default (TPE sampler + pruning of bad trials). Order of
effort: sensible defaults → random/TPE search over the 3–5 params that matter
(GBM: learning_rate, num_leaves/max_depth, min_child_samples, subsample,
lambda) → full sweeps only for flagship models. Budget trials explicitly.
Tune on validation metric, confirm on test once. Distributed sweeps: Ray Tune
when already on Ray; W&B sweeps for convenience.

## Metrics — pick with the stakeholder, before training

- Classification: accuracy misleads under imbalance. Use PR-AUC + precision/
  recall at the operating threshold (chosen by cost of FP vs FN — write that
  cost down); ROC-AUC for ranking quality; calibration (reliability curve,
  Brier) if scores feed decisions as probabilities.
- Regression: RMSE (penalizes large errors), MAE (robust), MAPE only when no
  near-zero targets; quantile loss when asymmetric costs.
- Ranking/recsys: NDCG@k, recall@k, MRR — offline; pair with online CTR/
  conversion via A/B (offline gains routinely fail to transfer; say so).
- Always report per-slice metrics (segment, geography, protected groups) —
  aggregate metrics hide the failures that make headlines.

## Imbalance

First: use PR-based metrics + threshold tuning (often sufficient). Then:
class weights (cheap, safe default) → resampling (SMOTE et al — inside CV
folds only, never before splitting, never on validation/test) → focal loss
for NNs. Extreme rarity (fraud at 0.01%) → anomaly-detection framing may fit
better.

## Ensembles

Averaging/voting of diverse models: cheap, reliable +1–3%. Stacking: more,
with more leakage risk (fit the meta-learner on out-of-fold predictions
only). Production question: is 2–5× inference cost worth the delta? Often
distill the ensemble into one model instead.

## Time series

- Golden rules: time-based splits (rolling-origin backtesting), features from
  the past only (lags, rolling windows with correct closed intervals), beware
  target leakage via globally-computed statistics.
- Baselines to beat: naive last-value, seasonal-naive. Then: GBM on
  lag/rolling/calendar features (wins most business forecasting), classical
  SARIMA/ETS for short single series, global deep models (N-BEATS/TFT-style,
  or Nixtla's libraries) for many related series.
- Forecast intervals, not just points, when decisions depend on uncertainty
  (quantile GBM / conformal prediction).

## NLP / CV / recsys — modeling notes (LLM apps live in llm-engineering.md)

- Text classification/extraction: TF-IDF + linear model is the mandatory
  baseline; fine-tuned small transformer (DeBERTa/DistilBERT-class) when it
  earns its cost; embeddings + GBM is a strong cheap middle.
- Vision: transfer-learn a pretrained backbone (EfficientNet/ConvNeXt/ViT)
  with augmentation; train from scratch essentially never. Detection/
  segmentation: start from Ultralytics YOLO / torchvision / SAM-class models.
- Recsys: candidate generation (collaborative filtering / two-tower
  embeddings + ANN index) → ranking (GBM or NN on rich features) → business
  re-ranking (diversity, freshness, inventory). Cold start: content features
  + popularity priors.

## Reinforcement learning

Reach for RL only when decisions are sequential and feedback is delayed —
bandits (simpler, often enough) for one-step personalization/allocation.
Classic RL: Gymnasium (not the deprecated `gym`) + Stable-Baselines3 (PPO
default, DQN for discrete). Log reward curves; seed and average over runs —
single-run RL results are noise. LLM alignment bridge: preference data + DPO
via TRL (see llm-engineering.md) rather than full PPO-RLHF.
