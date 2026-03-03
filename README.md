# Clinical AI Decision Support Prototype  
### Cost-Sensitive Arrhythmia Screening with PCA + Neural Networks

---

## Objective

Design a lightweight arrhythmia detection system exploring dimensionality–performance tradeoffs for wearable and clinical triage deployment scenarios.

This project evaluates:

- Dimensionality reduction using PCA
- Neural network classification of ECG beats
- Threshold-based decision tradeoffs
- Cost-sensitive deployment simulation

---

## Dataset

MIT-BIH Arrhythmia Dataset  
(Source: Kaggle – Heartbeat Classification Dataset)

This repository includes a small sampled dataset for demonstration purposes.  
Full dataset can be downloaded from Kaggle.

---

## Key Insights

### Dimensionality Reduction
ECG signals lie in a lower-dimensional manifold.  
PCA compression preserves predictive performance while reducing model complexity.

### Error Analysis Beyond Accuracy
We evaluate:
- Sensitivity
- Specificity
- Precision
- Confusion matrix
- Precision–Recall curves

### Threshold Discussion
Lower threshold → higher sensitivity, more false positives  
Higher threshold → fewer false positives, increased risk of missed detections  

Optimal decision policy depends on deployment context.

### Cost-Sensitive Modeling
We simulate weighted costs for false negatives and false positives to approximate real-world operational risk.

---

## Limitations

- Uses pre-segmented beats rather than continuous ECG
- Not a heart attack prediction model
- No demographic bias evaluation
- Not clinically validated

This is a research and product exploration prototype.

---

## Skills Demonstrated

- PCA implementation from scratch
- Neural network modeling (PyTorch)
- Error analysis and threshold tuning
- Cost-sensitive evaluation
- AI product tradeoff reasoning
