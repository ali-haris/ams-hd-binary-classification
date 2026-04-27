# AMS-HD Binary Classification

A lightweight binary classification project for detecting **Acute Mountain Sickness (AMS)** using physiological and contextual features. The implementation is inspired by the AMS-HD framework: **"AMS-HD: Hyperdimensional Computing for Real-Time and Energy-Efficient Acute Mountain Sickness Detection"**.

Paper link: [AMS-HD on arXiv](https://arxiv.org/abs/2602.08916)

## Project Overview

This repository implements a binary AMS detection pipeline using **Hyperdimensional Computing (HDC)**. The task is to classify each sample as:

- **No AMS**: AMS Total Score < 2
- **AMS**: AMS Total Score ≥ 2

The implementation focuses on a compact and interpretable HDC pipeline suitable for low-resource biomedical classification experiments.

## Dataset

The dataset used is:

Dataset DOI: [10.6086/D1XM45](https://doi.org/10.6086/D1XM45)

Dataset Kaggle Version: [Link](https://www.kaggle.com/datasets/devharis/acute-mountain-sickness-ams)

Main features used in this implementation:

| Feature | Description |
|---|---|
| `SpO2 (%)` | Blood oxygen saturation |
| `Event Name` | Sea level / altitude event information |
| `Time` | Measurement time/stage |
| `Subject ID` | Participant identifier |
| `CO (%)` | Carbon monoxide percentage |
| `HR (bpm)` | Heart rate in beats per minute |
| `AMS Total Score` | Target score used to create binary labels |

## Methodology

The implemented workflow includes:

1. Dataset loading and column cleaning
2. Binary target creation from AMS Total Score
3. Categorical feature encoding
4. Mean imputation for missing values
5. Z-score normalization
6. Hyperdimensional encoding of input samples
7. Class hypervector generation through accumulation/bundling
8. Similarity-based classification using cosine similarity
9. Comparison with an SVM baseline

## HDC Variants Tested

Three hypervector generation strategies were tested:

| Variant | Description |
|---|---|
| **AMS-HD pseudo-random** | Uses randomly generated bipolar hypervectors |
| **AMS-HD Sobol** | Uses Sobol quasi-random hypervectors for more uniform distribution |
| **AMS-HD Hadamard** | Uses structured Hadamard hypervectors with strong orthogonality |

Each variant was evaluated across multiple hypervector dimensions:

```text
D = 128, 256, 512, 1000, 2000, 10000
```

## Best Result

The best result was achieved by the **AMS-HD pseudo-random** configuration with **D = 1000**.

| Model | Accuracy | Macro Precision | Macro Recall | Macro F1 | AMS Recall |
|---|---:|---:|---:|---:|---:|
| AMS-HD pseudo-random, D=1000 | 0.8182 | 0.8167 | 0.8167 | 0.8167 | 0.8000 |
| SVM baseline | 0.6364 | 0.6458 | 0.6167 | 0.6071 | 0.4000 |

## Classification Report: Best AMS-HD Model

```text
Best AMS-HD Binary: pseudo, D=1000
Accuracy : 0.8182
Precision: 0.8167
Recall   : 0.8167
F1-score : 0.8167

              precision    recall  f1-score   support

      No AMS       0.83      0.83      0.83         6
         AMS       0.80      0.80      0.80         5

    accuracy                           0.82        11
   macro avg       0.82      0.82      0.82        11
weighted avg       0.82      0.82      0.82        11
```



### Confusion Matrix

![Best AMS-HD Confusion Matrix](img/confusion_matrix_AMS-HD.png)


### Similarity Scores

![Similarity Scores](img/Similarity%20Scores%20for%20Best%20AMS-HD%20Model.png)

### Actual vs Predicted value

![Binary AMS Classification Accuracy](img/Actual%20vs%20Predicted%20-%20AMS-HD%20pseudo.png)



## How to Run

1. Upload the dataset to Kaggle or place it in the `data/` folder.
2. Open the notebook.
3. Run all cells in order.
4. Review the final results table, accuracy plot, recall plot, and confusion matrix.


## Notes

- The dataset is small, so results can vary with different train/test splits.
- The reported energy value is a software-based estimate using inference time and assumed device power. It is not a hardware-measured FPGA/mobile energy value.
- This repository focuses on the binary AMS detection task. Multiclass severity prediction can be added later.

## Future Work

Potential extensions include:

- Cross-validation for more stable evaluation
- Threshold tuning to improve AMS recall
- Subject-independent validation
- Adding baseline-delta physiological features
- Deploying the HDC model on edge/mobile hardware
