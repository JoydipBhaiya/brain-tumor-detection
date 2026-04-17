#  Brain Tumor Classification using CNN

This repository contains a Convolutional Neural Network (CNN) model for classifying brain tumors from MRI images into four categories:

* Glioma
* Meningioma
* Pituitary
* No Tumor

---

##  Overview

The model is trained on MRI image data and achieves strong performance in multi-class classification. It is designed to assist in automated medical image analysis.

---

##  Results

* **Training Accuracy:** ~96%
* **Test Accuracy:** ~92%
* **Epochs:** 80

### Classification Report:

| Class      | Precision | Recall | F1-score |
| ---------- | --------- | ------ | -------- |
| Glioma     | 1.00      | 0.77   | 0.87     |
| Meningioma | 0.89      | 0.93   | 0.91     |
| No Tumor   | 0.88      | 1.00   | 0.93     |
| Pituitary  | 0.94      | 0.99   | 0.97     |

* **Overall Accuracy:** 92%

---

## Model Details

* Architecture: Convolutional Neural Network (CNN)
* Loss Function: CrossEntropyLoss
* Optimizer: Adam
* Learning Rate Scheduler used
* Regularization: Dropout & Batch Normalization

---

## Installation

```bash
pip install torch torchvision matplotlib numpy
```

---

## Usage

1. Open the notebook:

```bash
jupyter notebook CNN_MODEL.ipynb
```

2. Run all cells to:

* Load dataset
* Train model
* Evaluate performance

---

## Key Observations

* The model performs best on **pituitary tumors**.
* **Glioma** has comparatively lower recall, indicating some missed predictions.
* Overall, the model generalizes well with minimal overfitting.

---

## Future Improvements

* Use data augmentation for better generalization
* Try transfer learning (ResNet, EfficientNet)
* Hyperparameter tuning
* Deploy as a web application

---

## Acknowledgment

Dataset sources and inspiration from medical imaging research and open datasets.
