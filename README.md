# BloodMNIST: CNN-Based Blood Cell Classification

## Overview

This project explores deep learning approaches for the classification of blood cell images using the **BloodMNIST** dataset.

The objective is to compare convolutional neural networks (CNNs), transfer learning strategies and feature representations for an eight-class medical image classification task.

Beyond predictive performance, the project investigates how neural networks learn visual representations and which image regions contribute to their predictions.

## Dataset

BloodMNIST is part of the [MedMNIST](https://medmnist.com/) collection.

It contains RGB microscopic images belonging to eight blood cell categories:

- Basophil
- Eosinophil
- Erythroblast
- Immature granulocyte
- Lymphocyte
- Monocyte
- Neutrophil
- Platelet

The experiments use images at 64 × 64 resolution for the main CNN comparisons.

## Methods

### 1. Custom CNN baseline
- Implementation of a convolutional neural network from scratch.
- Batch normalization and data augmentation.
- Evaluation using accuracy and balanced accuracy.

### 2. Transfer learning
Comparison of pretrained ImageNet architectures:
- AlexNet
- ResNet-18

Three strategies are investigated:
- Frozen feature extraction.
- Partial fine-tuning.
- Full fine-tuning.

### 3. Training set size analysis
Evaluation of model performance with different proportions of training data (1%, 5%, 10%, 25% and 100%).

### 4. Representation analysis
Linear probes are used to investigate how different network layers encode:
- Low-level information (image brightness).
- Coarse semantic information (cell lineage).
- Fine-grained semantic information (cell type).

### 5. Model interpretability
- Saliency maps.
- Class Activation Maps (CAM).
- Random network sanity checks.
- Analysis of misclassified samples.

### 6. External model comparison
Evaluation of a pretrained Vision Transformer (ViT) from Hugging Face as an additional reference.

## Main Results

| Model | Balanced Accuracy |
|---|---:|
| Custom CNN (BloodNet) | 98.4% |
| AlexNet (full fine-tuning) | 96.4% |
| ResNet-18 (full fine-tuning) | **98.7%** |

An important finding is that transfer learning becomes particularly valuable when training data are limited.

With only 5% of the training dataset, ResNet-18 with full fine-tuning achieves 95.6% balanced accuracy, compared with 88.3% for the custom CNN.

## Technologies

- Python
- PyTorch
- Torchvision
- NumPy
- Matplotlib
- MedMNIST
- Hugging Face Transformers

## Repository Structure

```text
bloodmnist-cnn-classification/
│
├── bloodmnist_cnn_classification.ipynb
├── README.md
└── requirements.txt
```

## Running the Project

Clone the repository:

```bash
git clone https://github.com/YOUR_USERNAME/bloodmnist-cnn-classification.git
cd bloodmnist-cnn-classification
```

Install the dependencies:

```bash
pip install -r requirements.txt
```

Open the notebook:

```bash
jupyter notebook bloodmnist_cnn_classification.ipynb
```

The dataset is downloaded automatically through MedMNIST.

---

*Academic project — Deep Learning, AgroParisTech.*
