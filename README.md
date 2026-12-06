# PUSL3123 – AI and Machine Learning Coursework

## CIFAR-10 Image Classification Using Deep Learning

This repository contains the implementation and experimental investigation conducted for the **PUSL3123 – Artificial Intelligence and Machine Learning** coursework.

The project explores how different neural network architectures, optimisation strategies, regularisation techniques, and model complexity affect image classification performance using the CIFAR-10 dataset.

The coursework is implemented using **Python and PyTorch**, with separate Jupyter Notebooks for each exercise.

---

## Project Objectives

The main objectives of this coursework are to:

- Develop and evaluate a Multi-Layer Perceptron (MLP) for image classification.
- Investigate the effectiveness of Convolutional Neural Networks (CNNs) for image classification.
- Examine the effects of dropout and data augmentation on model generalisation.
- Investigate how network width and depth influence classification performance and computational complexity.
- Compare experimental results using training accuracy, validation accuracy, test accuracy, loss values, and model parameters.
- Understand the relationship between model architecture, training behaviour, and generalisation.

---# PUSL3123 – AI and Machine Learning Coursework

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

The experimental configurations are compared to identify a suitable MLP configuration.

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

**The experiments compare:**

- Training accuracy.
- Test accuracy.
- The difference between training and test accuracy.
- Training behaviour and generalisation.

**3. Baseline and Regularisation Comparison**

The `Exercise3_comparison.ipynb` notebook brings together the results of the dropout and data augmentation experiments and compares them against the original CNN V1 baseline model.

This notebook focuses on analysing the impact of different regularisation techniques on model performance and generalisation. It uses the previously generated experimental results rather than training models again.

**Investigation includes:**

- Comparing training and test accuracy across different configurations.
- Analysing the training–test accuracy gap to understand generalisation behaviour.
- Examining changes in test accuracy compared with the baseline model.
- Visualising and interpreting the effects of dropout and data augmentation.
- Drawing an overall conclusion based on the experimental findings.

**How to Run the Comparison Notebook:**

1. Execute `Exercise3_dropout.ipynb` and `Exercise3_augmentation.ipynb` to generate the experimental results.
2. Open `Exercise3_comparison.ipynb`.
3. Select **Restart Kernel → Run All** to view the comparison tables, visualisations and final analysis.

This notebook does not train any models. It uses the previously generated experimental results to provide an overall comparison of the regularisation techniques.

### Exercise 4 – Effect of Model Width and Depth

The final exercise investigates how changes in CNN architecture affect classification performance and computational complexity.

Two architectural properties are investigated:

**1. Model Width**

Different numbers of convolutional kernels are used to examine how increasing the number of feature maps influences model performance.

**2. Model Depth**

Different network depths are evaluated to investigate the effect of adding convolutional layers.

**The investigation considers:**

- Three network width variations.
- Three network depth variations.
- Validation accuracy.
- Training loss.
- Number of trainable parameters.
- Model complexity and potential overfitting.

Results are presented using appropriate tables and visualisations.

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
```

### Notebook Overview

| Directory | Notebook | Description |
|---|---|---|
| Ex1_MLP | Excercise1-MLP.ipynb | MLP implementation and optimisation experiments |
| Ex2_CNN | Exercise-2-CNN.ipynb | CNN implementation and evaluation |
| Ex3_Regularisation | Exercise3_dropout.ipynb | Dropout experiments |
| Ex3_Regularisation | Exercise3_augmentation.ipynb | Data augmentation experiments |
| Ex3_Regularisation | Exercise3_comparison.ipynb | Comparison of baseline, dropout and augmentation |
| Ex4_Model_Complexity | depth.ipynb | Investigation of model depth |
| Ex4_Model_Complexity | width.ipynb | Investigation of model width |

---

## Installation and Setup

### 1. Clone the Repository

```bash
git clone <YOUR_REPOSITORY_URL>
```

### 2. Navigate to the Project Directory

```bash
cd PUSL3123-AI-ML-Coursework
```

### 3. Create a Virtual Environment

```bash
python -m venv .venv
```

### 4. Activate the Virtual Environment

**Windows:**

```bash
.venv\Scripts\activate
```

**Linux / macOS:**

```bash
source .venv/bin/activate
```

### 5. Install Dependencies

```bash
pip install -r requirements.txt
```

### 6. Launch Jupyter Notebook

```bash
jupyter notebook
```

Open the required exercise notebook and execute the cells in order.

---

## Experimental Methodology

The experiments follow a structured approach to ensure meaningful comparisons.

1. Prepare the CIFAR-10 dataset and establish training and validation partitions.
2. Implement the required neural network architecture.
3. Configure the loss function, optimiser, learning rate, batch size, and number of epochs.
4. Train the model using the training dataset.
5. Evaluate performance using the validation dataset.
6. Record training and validation metrics.
7. Compare experimental configurations using tables and visualisations.
8. Select the appropriate model configuration based on validation performance.
9. Perform final evaluation using the CIFAR-10 test dataset.

Where possible, training conditions and dataset partitions are kept consistent across experiments.

---

## Evaluation Metrics

The following metrics are used to analyse model performance:

| Metric | Purpose |
|---|---|
| Training Accuracy | Measures performance on training data |
| Validation Accuracy | Measures performance on validation data |
| Test Accuracy | Measures performance on unseen test data |
| Training Loss | Measures training prediction error |
| Validation Loss | Measures validation prediction error |
| Test Loss | Measures prediction error on test data |
| Trainable Parameters | Measures model parameter complexity |

Training and validation loss curves are used to investigate learning behaviour and potential overfitting.

---

## Reproducibility

To support reproducibility:

- Random seeds are configured where appropriate.
- The same training and validation partitions are maintained across experiments.
- Model configurations and hyperparameters are documented.
- Experimental results are recorded in the relevant notebooks.
- The original test dataset remains separate until final evaluation.

Note that hardware, software versions, and stochastic training operations may cause small variations in experimental results.

---

## How to Navigate the Notebooks

The notebooks are organised according to the coursework assessment structure.

1. **Exercise 1 – MLP:** Implementation, training and evaluation of the MLP classifier, including optimiser and batch-size experiments.
2. **Exercise 2 – CNN:** Implementation and evaluation of the CNN classifier.
3. **Exercise 3 – Regularisation:** Independent dropout and data augmentation experiments, followed by a comparison of their results.
4. **Exercise 4 – Model Complexity:** Experiments investigating the effects of network width and depth on classification performance and model complexity.

Each notebook contains the implementation, experimental procedures, evaluation metrics and relevant visualisations for its respective investigation.

---

## Contributors

This project was completed as part of the PUSL3123 AI and Machine Learning coursework.

**Group Members:**

- Add group member names and student IDs here.

Individual contributions are documented in the experimental report.

---

## Academic Information

**Module:** PUSL3123 – Artificial Intelligence and Machine Learning

**Assessment:** Assessment 1 – Set Exercises

**Dataset:** CIFAR-10

**Framework:** PyTorch

**Submission:** Experimental Report (PDF) and Source Code (Jupyter Notebooks)

---

## Acknowledgements

- CIFAR-10 dataset and its original creators.
- PyTorch and Torchvision documentation.
- Course materials and academic guidance provided during the AI and Machine Learning module.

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

- Training set: 45,000 images
- Validation set: 5,000 images

The original 10,000-image test partition is kept separate and is not used during training, hyperparameter tuning, or model selection.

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

The experimental configurations are compared to identify a suitable MLP configuration.

### Exercise 2 – Convolutional Neural Network (CNN) Classifier

The second exercise replaces the MLP architecture with a Convolutional Neural Network.

CNNs are designed to learn spatial features from images through convolutional operations.

**Investigation includes:**

- Implementing a CNN with three trainable layers.
- Training and evaluating the CNN using the same dataset partitions.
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

Training images are transformed using suitable image transformations, such as small rotations or translations, to increase training-data variation.

The experiments compare:

- Training accuracy.
- Test accuracy.
- The difference between training and test accuracy.
- Training behaviour and generalisation.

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

Results are presented using appropriate tables and visualisations.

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

The repository is organised into separate directories for each coursework exercise.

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
```

*The directory and notebook names above represent the intended organisation. Adjust them to match the actual files in the repository.*

---

## Installation and Setup

### 1. Clone the Repository

```bash
git clone <YOUR_REPOSITORY_URL>
```

### 2. Navigate to the Project Directory

```bash
cd PUSL3123-AI-ML-Coursework
```

### 3. Create a Virtual Environment

```bash
python -m venv .venv
```

### 4. Activate the Virtual Environment

**Windows:**

```bash
.venv\Scripts\activate
```

**Linux / macOS:**

```bash
source .venv/bin/activate
```

### 5. Install Dependencies

```bash
pip install -r requirements.txt
```

### 6. Launch Jupyter Notebook

```bash
jupyter notebook
```

Open the required exercise notebook and execute the cells in order.

---

## Experimental Methodology

The experiments follow a structured approach to ensure meaningful comparisons.

1. Prepare the CIFAR-10 dataset and establish training and validation partitions.
2. Implement the required neural network architecture.
3. Configure the loss function, optimiser, learning rate, batch size, and number of epochs.
4. Train the model using the training dataset.
5. Evaluate performance using the validation dataset.
6. Record training and validation metrics.
7. Compare experimental configurations using tables and visualisations.
8. Select the appropriate model configuration based on validation performance.
9. Perform final evaluation using the untouched CIFAR-10 test dataset.

Where possible, training conditions and dataset partitions are kept consistent across experiments.

---

## Evaluation Metrics

The following metrics are used to analyse model performance:

| Metric | Purpose |
|---|---|
| Training Accuracy | Measures performance on training data |
| Validation Accuracy | Measures performance on validation data |
| Test Accuracy | Measures performance on unseen test data |
| Training Loss | Measures training prediction error |
| Validation Loss | Measures validation prediction error |
| Test Loss | Measures prediction error on test data |
| Trainable Parameters | Measures model parameter complexity |

Training and validation loss curves are used to investigate learning behaviour and potential overfitting.

---

## Reproducibility

To support reproducibility:

- Random seeds are configured where appropriate.
- The same training and validation partitions are maintained across experiments.
- Model configurations and hyperparameters are documented.
- Experimental results are recorded in the relevant notebooks.
- The original test dataset remains separate until final evaluation.

Note that hardware, software versions, and stochastic training operations may cause small variations in experimental results.

---


## Academic Information

**Module:** PUSL3123 – Artificial Intelligence and Machine Learning

**Assessment:** Assessment 1 – Set Exercises

**Dataset:** CIFAR-10

**Framework:** PyTorch

**Submission:** Experimental Report (PDF) and Source Code (Jupyter Notebooks)

---

## Acknowledgements

- CIFAR-10 dataset and its original creators.
- PyTorch and Torchvision documentation.
- Course materials and academic guidance provided during the AI and Machine Learning module.

