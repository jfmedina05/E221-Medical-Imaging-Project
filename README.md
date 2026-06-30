# Bone Fracture Detection CNN

<p align="center">
  <img alt="Python" src="https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white">
  <img alt="TensorFlow" src="https://img.shields.io/badge/TensorFlow-FF6F00?logo=tensorflow&logoColor=white">
  <img alt="Keras" src="https://img.shields.io/badge/Keras-D00000?logo=keras&logoColor=white">
  <img alt="NumPy" src="https://img.shields.io/badge/NumPy-013243?logo=numpy&logoColor=white">
  <img alt="pandas" src="https://img.shields.io/badge/pandas-150458?logo=pandas&logoColor=white">
  <img alt="scikit-learn" src="https://img.shields.io/badge/scikit--learn-F7931E?logo=scikitlearn&logoColor=white">
  <img alt="Pillow" src="https://img.shields.io/badge/Pillow-3776AB?logo=python&logoColor=white">
  <img alt="Matplotlib" src="https://img.shields.io/badge/Matplotlib-11557C?logo=python&logoColor=white">
  <img alt="Seaborn" src="https://img.shields.io/badge/Seaborn-4C72B0?logo=python&logoColor=white">
  <img alt="Jupyter Notebook" src="https://img.shields.io/badge/Jupyter%20Notebook-F37626?logo=jupyter&logoColor=white">
  <img alt="Google Colab" src="https://img.shields.io/badge/Google%20Colab-F9AB00?logo=googlecolab&logoColor=white">
  <img alt="Computer Vision" src="https://img.shields.io/badge/Computer%20Vision-CNN-6f42c1?logoColor=white">
  <img alt="GitHub" src="https://img.shields.io/badge/GitHub-181717?logo=github&logoColor=white">
  <img alt="Markdown" src="https://img.shields.io/badge/Markdown-000000?logo=markdown&logoColor=white">
</p>

A healthcare-focused computer vision project that uses a convolutional neural network (CNN) to classify bone X-ray images as either fractured or normal. This project explores how deep learning can support medical image classification workflows and demonstrates the use of Python, TensorFlow/Keras, image preprocessing, CNN architecture design, and model evaluation.

This project was developed as an ENGR-E 221 Intelligent Systems I mini project and reflects my broader interest in healthcare engineering, medical devices, and human-centered intelligent systems.

---

## Overview

Medical imaging is one of the most important application areas for computer vision. In this project, I built a CNN-based image classification pipeline for bone fracture detection using labeled image data.

The workflow includes:

- Loading and extracting an image dataset
- Organizing images into fracture and normal classes
- Preprocessing image data for deep learning
- Resizing images to a consistent input shape
- Training a CNN model using TensorFlow/Keras
- Evaluating model performance using test loss and test accuracy
- Visualizing training and validation accuracy/loss

The project is not intended for clinical diagnosis. Instead, it is an academic machine learning project showing how CNNs can be applied to a healthcare-related image classification problem.

---

## Project Goals

- Build a CNN model for bone fracture image classification
- Apply deep learning to a healthcare-focused computer vision problem
- Load, preprocess, and label medical image data
- Train and evaluate a TensorFlow/Keras model
- Visualize training and validation performance
- Strengthen experience with medical imaging workflows
- Connect machine learning development with human-centered engineering applications

---

## Technical Areas

| Area | Description |
|---|---|
| Medical Imaging | Working with X-ray style bone fracture image data |
| Computer Vision | Processing and classifying image-based inputs |
| Deep Learning | Training a CNN for image classification |
| TensorFlow/Keras | Building, compiling, training, and evaluating the model |
| Image Preprocessing | Resizing images, converting to RGB, normalizing pixel values, and preparing labels |
| Model Evaluation | Measuring test loss, test accuracy, and visualizing training behavior |
| Healthcare AI | Exploring how ML can support medical decision-support workflows |

---

## Dataset Structure

The project expects the dataset to be organized into two class folders:

```text
Dataset/
│
├── fracture/
│   └── Bone images labeled as fractured
│
└── normal/
    └── Bone images labeled as normal
```

Images are loaded from the class folders, resized, converted to RGB format, and stored as NumPy arrays for model training.

---

## Machine Learning Workflow

```text
Bone Image Dataset
        │
        ▼
Dataset Extraction and Verification
        │
        ▼
Image Loading and Labeling
        │
        ▼
Image Resizing and RGB Conversion
        │
        ▼
Train/Test Split
        │
        ▼
CNN Model Training
        │
        ▼
Model Evaluation
        │
        ▼
Accuracy and Loss Visualization
```

---

## Model Pipeline

### 1. Dataset Loading

The project loads images from two folders:

```text
fracture
normal
```

Each image is resized to a consistent shape and converted into an RGB NumPy array.

### 2. Label Assignment

The labels are assigned based on the class folder:

```text
fracture → class label
normal   → class label
```

### 3. Train/Test Split

The dataset is split into training and testing sets so the model can be evaluated on unseen data.

### 4. CNN Training

The CNN model uses convolutional and pooling layers to learn spatial features from the bone images.

### 5. Evaluation

The trained model is evaluated using test loss and test accuracy.

### 6. Visualization

Training and validation accuracy/loss are plotted to understand the model’s learning behavior over time.

---

## CNN Architecture

The project uses a convolutional neural network built with TensorFlow/Keras.

General architecture:

```text
Input Image
    │
    ▼
Conv2D Layer
    │
    ▼
MaxPooling2D Layer
    │
    ▼
Conv2D Layer
    │
    ▼
MaxPooling2D Layer
    │
    ▼
Flatten Layer
    │
    ▼
Dense Layer
    │
    ▼
Output Classification Layer
```

This architecture allows the model to learn image features such as edges, shapes, and patterns that may help distinguish fractured bone images from normal bone images.

---

## Repository Structure

```text
bone-fracture-detection-cnn/
│
├── E221 Mini Project
│   └── Original mini project file
│
├── E221_Mini_Project.ipynb
│   └── Notebook-based implementation and experimentation
│
├── e221_mini_project.py
│   └── Python script version exported from the notebook
│
├── e221_mini_project_dec_16.py
│   └── Updated or alternate Python implementation
│
└── README.md
```

---

## Important Files

### `E221_Mini_Project.ipynb`

Notebook version of the project. This file contains the main workflow for loading the dataset, preprocessing image data, building the model, training the CNN, evaluating performance, and visualizing results.

### `e221_mini_project.py`

Python script version of the notebook-based implementation.

### `e221_mini_project_dec_16.py`

Updated or alternate script version with additional comments and project refinements.

---

## Tools and Technologies

### Languages

- Python

### Machine Learning and Data

- TensorFlow
- Keras
- NumPy
- pandas
- scikit-learn

### Image Processing and Visualization

- PIL
- Matplotlib
- Seaborn

### Development Environment

- Jupyter Notebook
- Google Colab
- GitHub

---

## Skills Demonstrated

- Medical image classification
- CNN model development
- TensorFlow/Keras workflow
- Image preprocessing
- Dataset loading and verification
- Train/test splitting
- Model training and evaluation
- Accuracy and loss visualization
- Python-based machine learning development
- Healthcare-focused AI experimentation

---

## Results and Evaluation

The project evaluates the trained CNN using:

- Test loss
- Test accuracy
- Training accuracy
- Validation accuracy
- Training loss
- Validation loss

The training and validation plots help show whether the model is learning effectively, overfitting, or underfitting.

Future versions of this project should include the final accuracy value directly in the README along with additional evaluation metrics.

---

## Future Improvements

- Add the final test accuracy and test loss directly to the README
- Add a confusion matrix
- Add precision, recall, and F1-score
- Include training and validation accuracy/loss images
- Improve class balancing if the dataset is uneven
- Compare the custom CNN against transfer learning models such as MobileNetV2, ResNet50, or EfficientNet
- Add data augmentation to improve generalization
- Save and load the trained model for reproducible testing
- Add a `requirements.txt` file for easier setup
- Add a clear dataset source and setup instructions
- Restructure the repo into cleaner `notebooks/`, `src/`, `data/`, and `results/` folders

---

## Suggested Future Repository Structure

```text
bone-fracture-detection-cnn/
│
├── notebooks/
│   └── E221_Mini_Project.ipynb
│
├── src/
│   ├── train.py
│   ├── preprocess.py
│   └── evaluate.py
│
├── results/
│   ├── accuracy_loss_plot.png
│   └── confusion_matrix.png
│
├── models/
│   └── trained_cnn_model.h5
│
├── requirements.txt
└── README.md
```

This structure would make the project easier to reproduce, understand, and present as a portfolio project.

---

## Why This Project Matters

This project connects machine learning with healthcare-focused engineering. It shows how computer vision models can be applied to medical image classification problems and how intelligent systems may support future diagnostic and decision-support tools.

For me, this project is especially meaningful because it aligns with my interest in medical devices, human-centered technology, and engineering systems that improve people’s lives.

---

## Disclaimer

This project is for academic and educational purposes only. It is not a medical device, diagnostic tool, or clinical decision-making system.

---

## Author

**Jaiden Medina**  
Computer Engineering @ Indiana University  
Accelerated M.S. in Intelligent Systems Engineering  

- GitHub: [jfmedina05](https://github.com/jfmedina05)
- Portfolio: [www.jaidenmedina.com]( http://www.jaidenmedina.com/)
- LinkedIn: [jaiden-medina](https://www.linkedin.com/in/jaiden-medina)
