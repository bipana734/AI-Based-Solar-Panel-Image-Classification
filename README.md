# AI-Based-Solar-Panel-Image-Classification
Clean and Dirty Solar Panel Image Classification using MobileNetV2 and TensorFlow.
## Project Overview

This project focuses on classifying solar panel images into two categories: **Clean** and **Dirty** using Artificial Intelligence and Deep Learning.

A Convolutional Neural Network (CNN) approach with **MobileNetV2** is used to train the model on solar panel images. The goal is to identify the condition of solar panels through image classification.

## Objectives

- Train an AI model to identify clean and dirty solar panel images.
- Apply MobileNetV2 for image classification.
- Understand the process of image preprocessing, model training, and evaluation.
- Evaluate the model using a confusion matrix and performance metrics.

## Technologies Used

- Python
- TensorFlow / Keras
- MobileNetV2
- Google Colab
- CNN (Convolutional Neural Network)

## Project Architecture

The architecture diagram illustrates the structure and main components of the image classification model.

![View architecture(PDF)](architecture.pdf)

## Project Workflow

The flowchart represents the overall workflow, from preparing the image dataset to training and evaluating the classification model.

![View Project Flowchart (PDF)](flowchart.pdf)

## Project Structure

```text
Solar-Panel-Classification/
│
├── SolarPanel_CNN_MobileNetV2.ipynb
├── confusion_matrix.png
├── dataset_summary.csv
├── metrics_summary.csv
├── architecture.png
├── flowchart.png
└── README.md
```

*Note: The architecture and flowchart filenames above are examples. Replace them with your actual image filenames.*

## Model Evaluation

The model is evaluated using a confusion matrix and performance metrics to understand its classification performance.

### Confusion Matrix

![Confusion Matrix](confusion_matrix_test.png)
![Confusion Matrix](confusion_matrix_val.png)

## How to Run the Project

1. Open the notebook `SolarPanel_CNN_MobileNetV2.ipynb`.
2. Upload it to Google Colab.
3. Make sure the required dataset is available.
4. Run the notebook cells in order.
5. Review the model training and evaluation results.

## Project Outcome

This project demonstrates how AI and deep learning techniques can be applied to solar panel image classification by identifying images as clean or dirty.

## Future Improvements

- Improve model accuracy through further training and experimentation.
- Expand the dataset with more solar panel images.
- Explore real-time solar panel image classification.
- Develop a user-friendly interface for image prediction.

## Author

**Bipana Gurung**
