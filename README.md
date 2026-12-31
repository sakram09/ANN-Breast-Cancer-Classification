# Comparative Implementation of Artificial Neural Networks for Breast Cancer Classification

## Project Overview
This project implements and compares four Artificial Neural Network (ANN) configurations for binary breast cancer classification using PyTorch.

The aim is to understand how different network architectures, activation functions, and optimization algorithms affect classification performance.

## Dataset
- **Dataset:** Breast Cancer Wisconsin Diagnostic Dataset
- **Source:** Scikit-learn
- **Samples:** 569
- **Features:** 30 numerical features
- **Classes:** Malignant and Benign

## ANN Models Implemented

| Model | Architecture | Activation | Optimizer |
|---|---|---|---|
| ANN 1 | 30 → 32 → 1 | Sigmoid | SGD |
| ANN 2 | 30 → 64 → 32 → 1 | ReLU | Adam |
| ANN 3 | 30 → 64 → 32 → 1 | Tanh | RMSprop |
| ANN 4 | 30 → 128 → 64 → 1 | LeakyReLU | SGD with Momentum |

## Performance Comparison

| Model | Accuracy | Precision | Recall | F1 Score | ROC-AUC |
|---|---:|---:|---:|---:|---:|
| ANN 1 | 95.35% | 93.75% | 93.75% | 0.9375 | 0.9931 |
| ANN 2 | **96.51%** | 93.94% | **96.88%** | **0.9538** | 0.9907 |
| ANN 3 | 95.35% | 93.75% | 93.75% | 0.9375 | 0.9913 |
| ANN 4 | 95.35% | 93.75% | 93.75% | 0.9375 | **0.9954** |

**Best overall threshold-based performance:** ANN 2 (Deep Adam).

**Highest ROC-AUC:** ANN 4 (LeakyReLU with SGD Momentum).

## Technologies Used
- Python
- PyTorch
- NumPy
- Pandas
- Scikit-learn
- Matplotlib
- Seaborn

## Project Structure
```text
ANN-Breast-Cancer-Classification/
│
├── ANN_Breast_Cancer_Classification.ipynb
├── ANN_Breast_Cancer_Classification_Report.docx
├── README.md
├── requirements.txt
├── results/
│   └── ANN_Performance_Comparison.csv
└── models/
    ├── ANN_1_Simple_SGD.pth
    ├── ANN_2_Deep_Adam.pth
    ├── ANN_3_Tanh_RMSprop.pth
    └── ANN_4_LeakyReLU_Momentum.pth
```

## How to Run
1. Clone or download this repository.
2. Install the required Python libraries.
3. Open the Jupyter Notebook.
4. Run the cells sequentially.

## Limitations
This is an educational machine learning project using a single held-out test set. The results do not establish clinical validity or suitability for medical diagnosis.

## Author
**Saira Akram**

