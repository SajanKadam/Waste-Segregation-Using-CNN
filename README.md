
# Waste Segregation Using Convolutional Neural Network (CNN)

## 1. Project Overview

This project focuses on automated waste classification using Deep Learning and Convolutional Neural Networks (CNN).

The model analyzes waste images and classifies them into seven different categories to support efficient waste segregation and recycling.

## 2. Problem Statement

Improper waste segregation makes recycling difficult and creates environmental challenges.

This project explores an automated image classification approach that identifies waste categories from images using CNN.

## 3. Waste Categories

The model classifies waste images into seven categories:

1. Metal
2. Glass
3. Cardboard
4. Paper
5. Food Waste
6. Plastic
7. Other

## 4. Technologies Used

- Python
- Google Colab
- TensorFlow / Keras
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- OpenCV (if used)

## 5. Dataset Description

The dataset is organized into seven class folders:

```text
data/
├── Metal/
├── Glass/
├── Cardboard/
├── Paper/
├── Food_Waste/
├── Plastic/
└── Other/
```

Each folder contains images belonging to the respective waste category.

The dataset is not included in this repository. Refer to the dataset source and download instructions before running the notebook.

## 6. Project Workflow

1. Dataset Collection
2. Dataset Exploration
3. Image Preprocessing
4. Image Resizing and Normalization
5. Dataset Splitting
6. CNN Model Development
7. Model Training
8. Model Evaluation
9. Waste Image Classification

## 7. Model Architecture

A Convolutional Neural Network (CNN) is used to extract visual features from images and classify them into the seven waste categories.

The detailed architecture and training configuration are available in the Jupyter Notebook.

## 8. Evaluation Metrics

The model can be evaluated using:

- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix

Actual evaluation results are available in the notebook.

## 9. Project Structure

```text
Waste-Segregation-Using-CNN/
│
├── notebooks/
│   ├── Waste_Classification_CNN.ipynb
│   └── README.md
│
├── results/
│
├── README.md
├── requirements.txt
└── .gitignore
```

## 10. How to Run

1. Clone or download this repository.
2. Open the notebook in Google Colab.
3. Download and extract the required dataset.
4. Configure the dataset path.
5. Install the required libraries if necessary.
6. Execute the notebook cells sequentially.

## 11. Applications

- Automated waste classification
- Smart waste management
- Recycling support
- Environmental monitoring

## 12. Future Enhancements

- Real-time waste classification using a camera
- IoT-based waste segregation
- Mobile application integration
- Deployment using Flask or Django
- Transfer learning for improved performance

## 13. Author

Sajan Kadam

GitHub: https://github.com/sajan_kadam

