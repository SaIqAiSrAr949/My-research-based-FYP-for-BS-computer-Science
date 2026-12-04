# Deep Learning-Based Brain Tumor Detection and Classification Using MRI Images

## Project Overview
This Final Year Project (FYP) focuses on developing a deep learning-based system for automated brain tumor detection and classification using MRI images. The system classifies brain MRI scans into four categories: **Glioma, Meningioma, Pituitary Tumor, and No Tumor**.

The primary objective is to explore and compare different deep learning architectures to support accurate and efficient brain tumor classification and assist radiologists in medical image analysis.

## Deep Learning Models
The project implements and evaluates the following architectures:

- **Custom CNN** – A convolutional neural network developed for MRI image classification.
- **MobileNet** – A lightweight pretrained model for efficient image classification.
- **ResNet50** – A deep residual learning architecture.
- **VGG16** – A pretrained CNN architecture, including an optimized fine-tuned version.

## Dataset
- Source: Kaggle Brain Tumor MRI Dataset
- Image type: Brain MRI scans
- Classes: Glioma, Meningioma, Pituitary Tumor, No Tumor
- Input image size: 224 × 224 pixels

## Methodology
1. Dataset loading and quality assessment.
2. Image preprocessing, resizing, and normalization.
3. Data augmentation to improve model generalization.
4. Model training using custom and pretrained CNN architectures.
5. Fine-tuning of selected pretrained layers.
6. Model evaluation and performance comparison.

## Evaluation Metrics
Model performance is assessed using:
- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix
- ROC-AUC

## Explainable AI
Grad-CAM and heatmap visualizations are used to highlight important image regions influencing model predictions, providing greater interpretability of classification results.

## Technologies Used
- Python
- TensorFlow / Keras
- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- Google Colab

## Project Objective
To investigate deep learning techniques for automated brain tumor classification and develop an interpretable system that can potentially support medical image analysis and clinical decision-support research.

**Note:** This project is developed for academic and research purposes and is not intended to replace professional medical diagnosis.

## Author
Developed as a Final Year Project (BS Computer Science).
