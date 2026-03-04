# AIGC 5500 — Midterm Project: Deep Learning Optimizers

## Project Overview

Comparison of Adam, RMSprop, and AdamW optimizers on a feedforward fully connected neural network using the KMNIST dataset.

---

## Requirements

- Python 3.8+
- PyTorch
- scikit-learn
- matplotlib
- numpy

Install all dependencies:

```bash
pip install torch torchvision scikit-learn matplotlib numpy
```

---

## Dataset Setup

The KMNIST dataset is **not included** in this repository. Download the 4 `.npz` files manually from:

```
https://www.kaggle.com/datasets/anokas/kuzushiji
```

Place the files in the following folder structure:

```
project/
├── data/
│   └── kmnist/
│       ├── kmnist-train-imgs.npz
│       ├── kmnist-train-labels.npz
│       ├── kmnist-test-imgs.npz
│       └── kmnist-test-labels.npz
├── AIGC5500_Optimizers.ipynb
├── README.md
└── AIGC5500_MidtermProject_Report.docx
```

---

## How to Run

1. Clone or unzip the project folder
2. Place the dataset files as described above
3. Open `AIGC5500_Optimizers.ipynb` in Jupyter Notebook or JupyterLab
4. Run all cells in order (Cell 1 through Cell 9)

```bash
jupyter notebook AIGC5500_Optimizers.ipynb
```

> Note: The grid search cell (Cell 5) may take 30-60 minutes on CPU.

---

## Output Files Generated

| File | Description |
|------|-------------|
| `results.json` | Final metrics for all 3 optimizers |
| `results_curves.png` | Accuracy and loss curves per epoch |
| `results_comparison.png` | Bar chart comparing final metrics |

---

## Results Summary

| Optimizer | Train Acc | Test Acc | Train Loss | Test Loss | Time (s) |
|-----------|-----------|----------|------------|-----------|----------|
| Adam      | 0.9898    | 0.8953   | 0.0325     | 0.5388    | 75.59    |
| RMSprop   | 0.9890    | 0.8935   | 0.0364     | 0.4980    | 44.96    |
| AdamW     | 0.9883    | 0.8997   | 0.0375     | 0.4609    | 84.72    |

**Best optimizer:** AdamW (highest test accuracy and lowest test loss)

---

## Author

- **Name:** Franklin
- **Course:** AIGC 5500 — Advanced Deep Learning
- **Contribution:** Sole contributor — all sections
