# PUSL3123 – AI and Machine Learning Coursework

## CIFAR-10 Image Classification Using Deep Learning

This repository contains the implementation and experimental investigations conducted for the **PUSL3123 – Artificial Intelligence and Machine Learning** coursework.

The project explores how different neural network architectures, optimisation strategies, regularisation techniques, and model complexity affect image classification performance using the CIFAR-10 dataset.

The coursework is implemented using **Python and PyTorch**, with separate Jupyter Notebooks organised according to each assessment exercise.

---

## Project Objectives

The main objectives of this coursework are to:

- Develop and evaluate a Multi-Layer Perceptron (MLP) for image classification.
- Investigate the effectiveness of Convolutional Neural Networks (CNNs) for image classification.
- Examine the effects of dropout and data augmentation on model generalisation.
- Investigate how network width and depth influence classification performance and computational complexity.
- Compare experimental results using training accuracy, validation accuracy, test accuracy, loss values, and model parameters.
- Understand the relationship between model architecture, training behaviour, and generalisation.

---

## Dataset – CIFAR-10

This project uses the **CIFAR-10** image classification dataset, available through the `torchvision.datasets.CIFAR10` library.

The dataset contains:

| Property | Description |
|---|---|
| Total images | 60,000 |
| Training images | 50,000 |
| Test images | 10,000 |
| Image dimensions | 32 × 32 pixels |
| Colour channels | 3 (RGB) |
| Number of classes | 10 |

### CIFAR-10 Classes

1. Airplane
2. Automobile
3. Bird
4. Cat
5. Deer
6. Dog
7. Frog
8. Horse
9. Ship
10. Truck

### Dataset Preparation

The original 50,000 training images are divided into:

- **Training set:** 45,000 images
- **Validation set:** 5,000 images

The original 10,000-image test partition is kept separate from the training and validation datasets and is used for final model evaluation.

This ensures that the final test evaluation measures the model's performance on previously unseen data.

---

## Coursework Exercises

### Exercise 1 – Multi-Layer Perceptron (MLP) Classifier

The first exercise focuses on developing a Multi-Layer Perceptron to classify CIFAR-10 images.

The MLP uses three trainable fully connected layers, with ReLU activation functions between hidden layers and Cross-Entropy Loss for classification.

**Experiments include:**

- Investigating different optimisation algorithms.
- Comparing SGD and Adam optimisers.
- Examining different learning rates.
- Investigating the effect of batch size.
- Analysing training and validation loss.
- Evaluating model accuracy and generalisation.

### Exercise 2 – Convolutional Neural Network (CNN) Classifier

The second exercise replaces the MLP architecture with a Convolutional Neural Network.

CNNs are designed to learn spatial features from images through convolutional operations.

**Investigation includes:**

- Implementing a CNN with three trainable layers.
- Training and evaluating the CNN using the dataset partitions.
- Analysing training and validation performance.
- Comparing CNN performance against the MLP.
- Investigating model parameter counts and feature learning.

### Exercise 3 – Regularisation and Generalisation

This exercise investigates how regularisation techniques influence CNN performance and generalisation.

The CNN developed in Exercise 2 is used as the baseline model.

Two techniques are investigated independently:

**1. Dropout**

Dropout is incorporated into an appropriate part of the CNN to investigate its effect on overfitting and generalisation.

**2. Data Augmentation**

Training images are transformed using suitable image transformations, such as small rotations and translations, to increase training-data variation.

**3. Baseline and Regularisation Comparison**

The `Exercise3_comparison.ipynb` notebook brings together the results of the dropout and data augmentation experiments and compares them against the original CNN V1 baseline model.

This notebook focuses on analysing the impact of different regularisation techniques on model performance and generalisation. It uses the previously generated experimental results rather than training models again.

### Exercise 4 – Effect of Model Width and Depth

The final exercise investigates how changes in CNN architecture affect classification performance and computational complexity.

Two architectural properties are investigated:

**1. Model Width**

Different numbers of convolutional kernels are used to examine how increasing the number of feature maps influences model performance.

**2. Model Depth**

Different network depths are evaluated to investigate the effect of adding convolutional layers.

The investigation considers:

- Three network width variations.
- Three network depth variations.
- Validation accuracy.
- Training loss.
- Number of trainable parameters.
- Model complexity and potential overfitting.

---

## Technologies and Tools

| Technology | Purpose |
|---|---|
| Python | Main programming language |
| PyTorch | Neural network implementation and training |
| Torchvision | CIFAR-10 dataset and image transformations |
| NumPy | Numerical operations |
| Pandas | Experimental result organisation |
| Matplotlib | Training curves and result visualisations |
| Jupyter Notebook | Experiment implementation and documentation |
| Git and GitHub | Version control and collaboration |

---

## Repository Structure

The repository is organised into four main directories, with separate Jupyter Notebooks for each coursework exercise.

```text
PUSL3123-AI-ML-Coursework/
│
├── Ex1_MLP/
│   └── Excercise1-MLP.ipynb
│
├── Ex2_CNN/
│   └── Exercise-2-CNN.ipynb
│
├── Ex3_Regularisation/
│   ├── Exercise3_augmentation.ipynb
│   ├── Exercise3_comparison.ipynb
│   └── Exercise3_dropout.ipynb
│
├── Ex4_Model_Complexity/
│   ├── depth.ipynb
│   └── width.ipynb
│
├── .gitignore
├── README.md
└── requirements.txt
---
## Getting Started

### Requirements

- Python 3.12
- The packages listed in `requirements.txt` (PyTorch 2.15.0, torchvision 0.29.2, NumPy, pandas, Matplotlib, scikit-learn, Jupyter)

### Installation

```bash
git clone https://github.com/nmedussuriya/PUSL3123-AI-ML-Coursework.git
cd PUSL3123-AI-ML-Coursework

python -m venv .venv
# Windows
.venv\Scripts\activate
# macOS / Linux
source .venv/bin/activate

pip install -r requirements.txt

```
The CIFAR-10 dataset is downloaded automatically by `torchvision` the first time each notebook is run.

---

## Reproducing the Results

Open each notebook in Jupyter or VS Code, select the environment created above, and run **Restart Kernel → Run All**. Run the notebooks in this order:

| Order | Notebook | Approx. CPU time |
|---|---|---|
| 1 | `Ex1_MLP/Excercise1-MLP.ipynb` | ~30 min |
| 2 | `Ex2_CNN/Exercise-2-CNN.ipynb` | ~40 min |
| 3 | `Ex3_Regularisation/Exercise3_dropout.ipynb` | ~1 hour |
| 4 | `Ex3_Regularisation/Exercise3_augmentation.ipynb` | ~25 min |
| 5 | `Ex3_Regularisation/Exercise3_comparison.ipynb` | a few seconds (no training) |
| 6 | `Ex4_Model_Complexity/width.ipynb` | ~1 hour |
| 7 | `Ex4_Model_Complexity/depth.ipynb` | ~1 hour |

All experiments use the same settings unless stated otherwise: a 45,000 / 5,000 training/validation split with seed 42, batch size 128, 15 epochs, and the checkpoint with the lowest validation loss. The official test set is used only for final evaluation.

### Notes

- Results were produced on CPU with PyTorch 2.15.0. Small differences may occur on other hardware or library versions.
- Model checkpoints (`.pth`) and the dataset are not stored in the repository (see `.gitignore`). They are created when the notebooks are run.
- `Exercise3_comparison.ipynb` does not train any models. It uses the results recorded in the dropout and augmentation notebooks.

---

## Summary of Key Results

| Model | Test accuracy (%) | Trainable parameters |
|---|---|---|
| MLP Version 5 | 52.17 | 402,250 |
| CNN V1 (baseline) | 64.14 | 60,362 |
| CNN + Dropout p = 0.3 | 64.58 | 60,362 |
| CNN + Data augmentation | 61.79 | 60,362 |

| Exercise 4 model | Validation accuracy (%) | Trainable parameters |
|---|---|---|
| Width: Large (64–128) | 68.64 | 157,578 |
| Depth: Medium (3 layers) | 64.86 | 113,738 |
