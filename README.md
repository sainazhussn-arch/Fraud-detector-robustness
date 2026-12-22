# Adversarial Robustness of a Fraud Detector

## Question
How easily can small input changes hide fraud from a neural network, and does adversarial training help?

## Data
Credit Card Fraud Detection (ULB, Kaggle): 284,807 transactions, 492 frauds. Stratified 80/20 split. Time column dropped.

## Method
- Neural network with one hidden layer (32 units) in PyTorch, with a TensorFlow version as a baseline check.
- Attack: 10-step PGD on fraud cases (L-infinity limit eps, in standard deviations).
- Defence: adversarial training on frauds with eps = 0.5.
- Results averaged over 5 random seeds.

## Results (%, mean ± std)
| Metric | Original | Robust |
|---|---|---|
| Precision | 82.9 ± 1.3 | 80.7 ± 2.0 |
| Recall, no attack | 74.9 ± 3.2 | 81.0 ± 1.2 |
| Recall, eps 0.1 | 67.8 ± 5.3 | 79.6 ± 1.2 |
| Recall, eps 0.25 | 57.6 ± 5.7 | 76.9 ± 0.9 |
| Recall, eps 0.5 | 39.8 ± 8.7 | 63.9 ± 1.5 |
| Recall, eps 1.0 | 19.4 ± 14.3 | 50.4 ± 2.3 |

## Graph
![Recall under attack](robustness.png)

## Limitations
- Features are anonymised, so the attacks may not be realistic.
- One train/test split with only 98 test frauds.
- Adversarial training also adds weight to the fraud class; I did not separate this effect.
- Only one attack type and a fixed 0.5 threshold.
