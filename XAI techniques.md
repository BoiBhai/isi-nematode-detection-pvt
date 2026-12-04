# XAI Techniques

## Global Model Behavior

Understand which features drive predictions across the dataset and how they affect outcomes:

- Permutation Importance: Shuffle one feature at a time on validation/test data and measure how much performance drops.
- SHAP (SHapley Additive exPlanations): Compute feature attributions across predictions (global summaries or performance-focused global importance like SAGE).
$ \phi_{i} \left(v\right) = \underset{S \subseteq N \backslash \left\{i\right\}}{\sum} \frac{\left| S\right| ! \left(\left| N\right| - \left| S\right| - 1\right) !}{\left| N\right| !} \left(v \left(S \cup \left\{i\right\}\right) - v \left(S\right)\right)$
- SAGE: 
- Partial Dependence Plots (PDPs): Plot how predictions change as a feature varies while holding other features constant (or per individual sample via ICE).
- ICE Curves
- Intrinsic / Surrogate Models: Inspect weights or rules in linear models or decision trees, or fit a simple surrogate model to approximate complex predictions.

## Inspect Local Predictions

**Why a specific prediction was made for an individual row or input:**

- Local SHAP values: See how each feature pushes a single prediction up or down from the baseline average.
- LIME: Perturb inputs around a single instance and fit a local interpretable model for quick sanity checks.
- Counterfactuals / Saliency: Check what minimal input changes flip an outcome, or inspect gradients/attention for neural models.

## Sanity Checks & Reliability Tests

Don't take explanations at face value—test whether they hold up:

- Random noise column: Add a random feature; if it ranks high in importance, the model or explanation method may be picking up noise/overfitting.
- Label shuffling: Train or evaluate on shuffled labels; explanations should break down rather than show strong structured signals.
- Proxy / feature ablation: Drop suspected proxy or leaked features and check whether performance and top attributions shift as expected.
- Stability & fidelity metrics: Track consistency across samples/runs (such as rank consistency or importance stability) and how faithfully surrogate or local explanations match model behavior.
- Domain review: Have domain experts verify whether top drivers make practical sense.
