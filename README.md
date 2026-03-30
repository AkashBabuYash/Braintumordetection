# Brain Tumor Detection using Pre train model

This project implements a **Convolutional Neural Network (CNN)** model to detect brain tumors from MRI images. The model classifies MRI scans into one of the following categories:

- Meningioma
- Glioma
- Pituitary Tumor
- No Tumor

The goal is to provide a quick and accurate tool for medical professionals to support diagnosis.

---

## **Features**

- Detects the presence of brain tumors from MRI images
- Classifies the type of tumor (Meningioma, Glioma, Pituitary)
- Simple interface for testing individual images
- Uses a pre-trained CNN model for prediction
- Can be extended to web or desktop applications

---

## **Dataset**

The model is trained on a publicly available brain MRI dataset. The dataset contains:

- MRI images of different tumor types and healthy brains
- Images preprocessed and resized to 224x224 pixels
- Normalization applied (pixel values scaled to 0–1)

> Note: Only MRI images should be used for prediction. X-rays or other image modalities are not compatible.

---

## **Model Architecture**

The project uses a **Convolutional Neural Network (CNN)** with the following layers:


The model is trained using **TensorFlow/Keras**.

---

## **Installation**

1. Clone the repository:

```bash
git clone https://github.com/your-username/brain-tumor-detection.git
cd brain-tumor-detection
