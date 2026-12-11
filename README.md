# Natural Scene Classification

## Project Overview

A comparative study of machine learning and deep learning models for natural and urban scene classification.

This project was developed as part of the Data Modeling (DS3122) course at Umm Al-Qura University, College of Computing, Department of Data Science.

The objective was to evaluate five classification models under a consistent evaluation framework and identify the most effective approach for image classification.

## Dataset

The project uses the Intel Image Classification dataset from Kaggle.

- Total labeled images: 17,034
- Image format: RGB
- Number of classes: 6
- Relatively balanced class distribution
- No corrupted images detected

### Scene Categories

- Buildings
- Forest
- Glacier
- Mountain
- Sea
- Street

Dataset source: [Intel Image Classification](https://www.kaggle.com/datasets/puneet6060/intel-image-classification)

## My Contribution

As the Data Lead, I was responsible for preparing and validating the dataset before model development.

My contributions included:

- Exploratory data analysis and class distribution visualization.
- Dataset quality assessment and corrupted image detection.
- Stratified dataset splitting with a fixed random seed.
- Image resizing, normalization, and label encoding.
- Data augmentation pipeline preparation.
- Final data validation and verification of dataset separation.
- Preparing consistent datasets for model training and evaluation.
- Documenting the data preparation methodology.

## Data Preparation

### Dataset Splitting

| Dataset | Number of Images |
|---|---:|
| Training | 11,227 |
| Validation | 2,807 |
| Testing | 3,000 |
| Total | 17,034 |

The original training dataset was divided using a stratified 80:20 split with random seed 42. The original test set was preserved for final evaluation.

### Image Preprocessing

- Base image dimensions: 64 x 64 x 3
- Bilinear interpolation
- Pixel normalization to [0, 1]
- Float32 data type
- Integer label encoding from 0 to 5

### Data Augmentation

The augmentation pipeline was designed to increase training data diversity and reduce overfitting.

- Random horizontal flipping
- Random rotation up to 15 degrees in either direction
- Random cropping
- Training-only augmentation

### Data Verification

- Verified image dimensions and pixel ranges.
- Validated class labels and dataset sizes.
- Checked for overlapping image paths between dataset splits.
- Preserved the test set for final evaluation.

## Models Evaluated

### Deep Learning

- Multilayer Perceptron (MLP)
- Convolutional Neural Network (CNN)
- MobileNetV2 with Transfer Learning

### Classical Machine Learning

- Support Vector Machine (SVM)
- Random Forest (RF)

The classical models used Histogram of Oriented Gradients (HOG) for feature extraction.

## Model Performance

| Model | Test Accuracy | Macro F1-score |
|---|---:|---:|
| **CNN** | **89.37%** | **89.46%** |
| MobileNetV2 | 87.93% | 88.20% |
| Random Forest | 66.90% | 67.39% |
| SVM | 62.67% | 63.10% |
| MLP | 56.47% | 55.52% |

## Key Findings

- CNN achieved the highest classification performance among the five evaluated models.
- MobileNetV2 demonstrated competitive performance through transfer learning.
- Random Forest achieved the best results among classical machine learning models.
- Spatial feature learning played an important role in image classification.
- Visually similar categories, particularly glaciers and mountains, remained challenging.
- Data augmentation helped reduce the training-validation performance gap in the CNN comparison experiment.

## Future Improvements

- Explore higher-resolution image inputs.
- Experiment with advanced data augmentation techniques.
- Improve transfer learning and fine-tuning strategies.
- Evaluate model generalization using external datasets.

## Technologies and Tools

- Python
- TensorFlow
- Keras
- Scikit-learn
- NumPy
- Matplotlib
- Google Colab
- Kaggle

## Team Members

- Nujud Muhayya Alotaibi - Data Lead
- Najd Motab Alsulami
- Athari Abdullah Althomali
- Maha Almajnooni

## Academic Information

- University: Umm Al-Qura University
- College: College of Computing
- Department: Data Science
- Course: DS3122 - Data Modeling
- Supervisor: Dr. Tahani Muqbil Alqurashi

## Project Type

Academic Group Project | Computer Vision | Deep Learning | Machine Learning | Data Science

## Project Files

- [Full Project Report (PDF)](./Natural_Scene_Classification_Report.pdf)
- [Implementation Notebook (Python)](./Natural_Scene_Classification.ipynb)

