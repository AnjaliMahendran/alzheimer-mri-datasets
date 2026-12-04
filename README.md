# Public MRI Dataset Sources for Alzheimer’s Disease Classification

## 1. Overview

This repository documents the publicly available brain magnetic resonance imaging (MRI) datasets used in the study titled **“A Multi-Dataset Benchmark of Hybrid Deep Learning Architectures for Alzheimer’s Disease Classification Using MRI.”**

The study uses six publicly available dataset sources obtained from Kaggle and Hugging Face. These datasets provide MRI images representing different diagnostic categories of Alzheimer's disease (AD), supporting the development, comparison, and evaluation of hybrid deep learning architectures.

The study investigates four-class MRI classification involving Non-Demented, Very Mild Demented, Mild Demented, and Moderate Demented categories. The datasets are also used to construct combined datasets for evaluating model performance across different data sources and distributions.

## 2. Original Dataset Sources

### 2.1 Alzheimer MRI Dataset

**Platform:** Kaggle  
**Contributor:** Ahmed Abdullah  
**Dataset URL:** https://www.kaggle.com/datasets/legendahmed/alzheimermridataset

**Description:**  
This dataset contains 6,400 two-dimensional axial brain MRI images categorized into four classes: Non-Demented, Very Mild Demented, Mild Demented, and Moderate Demented. The images are organized into training and testing subsets. The dataset provides the primary benchmark for evaluating MRI-based Alzheimer's disease classification. Its class distribution is imbalanced, with the Non-Demented category containing the largest number of images.

### 2.2 Augmented Alzheimer MRI Dataset

**Platform:** Kaggle  
**Contributor:** Mohamed Gobara  
**Dataset URL:** https://www.kaggle.com/code/mohamedgobara/augmented-alzheimer-mri-dataset-with-93-5/input

**Description:**  
This resource provides an augmented Alzheimer’s disease MRI dataset containing images belonging to four diagnostic categories: Non-Demented, Very Mild Demented, Mild Demented, and Moderate Demented. The pre-augmented images introduce additional image variability and are used in the study's dataset evaluation experiments.

### 2.3 OASIS Alzheimer Dataset

**Platform:** Kaggle  
**Dataset URL:** https://www.kaggle.com/datasets/mohammedbasuni/oasis-alzheimer-dataset

**Description:**  
This dataset contains 4,070 grayscale brain MRI images organized into four diagnostic categories: Non-Demented, Very Mild Demented, Mild Demented, and Moderate Demented. The dataset exhibits class imbalance, with Mild Demented representing the largest category. It is incorporated into the multi-dataset experiments to investigate model performance across different MRI data sources.

### 2.4 Best Alzheimer MRI Dataset

**Platform:** Kaggle  
**Contributor:** Luke Chugh  
**Dataset URL:** https://www.kaggle.com/datasets/lukechugh/best-alzheimer-mri-dataset-99-accuracy

**Description:**  
This dataset contains 11,519 brain MRI images organized into four categories: No Impairment, Very Mild Impairment, Mild Impairment, and Moderate Impairment. It includes 10,240 training images and 1,279 testing images. Its balanced training distribution provides an additional benchmark for evaluating the classification performance of the proposed hybrid deep learning architectures.

### 2.5 Silpa CS Alzheimer Dataset

**Platform:** Hugging Face  
**Contributor:** Silpa CS  
**Dataset URL:** https://huggingface.co/datasets/SilpaCS/Alzheimer

**Description:**  
This dataset contains 6,400 colored brain MRI images belonging to four diagnostic categories: Non-Demented, Very Mild Demented, Mild Demented, and Moderate Demented. The images provide an additional source of MRI samples for deep learning-based multi-class classification experiments.

### 2.6 Alzheimer MRI Dataset – Hugging Face

**Platform:** Hugging Face  
**Dataset URL:** https://huggingface.co/datasets/Obscure-Entropy/Alzheimer-MRI

**Description:**  
This dataset contains colored brain MRI images corresponding to different stages of Alzheimer's disease. The reported class distribution consists of 5,244 Non-Demented images, 3,670 Very Mild Demented images, 1,475 Mild Demented images, and 107 Moderate Demented images. It provides an additional source of MRI data for dataset curation and combined-dataset experiments.

## 3. Derived and Combined Datasets

In addition to evaluating individual datasets, the study constructs combined datasets to investigate the generalizability and performance of hybrid deep learning architectures across different data distributions.

### 3.1 Combined Alzheimer MRI and OASIS Dataset

The Alzheimer MRI dataset and OASIS dataset were combined because they share four diagnostic categories. The resulting dataset contains 10,470 MRI images, divided into training, validation, and testing subsets:

- Training: 7,328 images
- Validation: 2,094 images
- Testing: 1,048 images

### 3.2 Combined Hugging Face Dataset

The two Hugging Face sources were processed and curated to create a unified dataset. The colored MRI images were converted to grayscale to maintain consistent image representation while retaining anatomical information.

The resulting curated dataset contains 6,400 MRI images, divided into:

- Training: 4,479 images
- Validation: 1,280 images
- Testing: 641 images

## 4. Application in the Study

The publicly available MRI datasets were used to develop and benchmark six hybrid deep learning architectures combining convolutional neural networks (CNNs) and Vision Transformer (ViT) representations.

The experimental evaluation includes:

- Multi-class Alzheimer’s disease classification.
- Individual and combined dataset evaluation.
- Comparison of hybrid deep learning architectures.
- Ablation experiments involving backbone selection, feature-fusion strategies, and transfer-learning configurations.
- Evaluation using weighted accuracy, precision, recall, F1-score, and ROC-AUC.

## 5. Data Availability

All six original dataset sources are publicly accessible through their respective Kaggle and Hugging Face pages linked above. The combined datasets described in this repository were curated from these original sources for the experiments reported in the study.

The original datasets remain the property of their respective contributors and are subject to the licences and usage conditions specified on the source platforms. No newly collected patient MRI data are distributed through this repository.

## 6. Citation and Acknowledgement

Researchers using these datasets should acknowledge and cite the original dataset contributors and follow the applicable licensing and attribution requirements of Kaggle and Hugging Face.

This repository is intended to provide a consolidated reference to the data sources used in the research.

