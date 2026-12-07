# 🌱 AgriVision – Custom CNN

**Stage 1: Plant Disease Classification using a Custom Convolutional Neural Network**

This is the first stage of **AgriVision**, an AI-powered plant disease detection project that uses deep learning to identify plant diseases from leaf images.

In this stage, a custom Convolutional Neural Network (CNN) is developed and trained from scratch using the PlantVillage dataset to classify plant leaves into 38 different categories.

## 🎯 Objectives

- Develop a CNN model for multiclass plant disease classification.
- Identify healthy and diseased plant leaves.
- Experiment with data augmentation and class weighting.
- Evaluate model performance using multiple classification metrics.
- Establish a baseline for comparison with transfer learning models.

## 📂 Dataset

**Dataset:** PlantVillage

- Number of classes: 38
- Image type: Plant leaf images
- Selected dataset variant: Color images
- Image dimensions: 224 × 224
- Training split: 70%
- Validation split: 15%
- Testing split: 15%

The dataset was divided into training, validation, and testing sets using a fixed random seed of 42.

The dataset is not included in this repository because of its large size.

## 🛠️ Technologies Used

- Python
- TensorFlow
- Keras
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab

## 🧠 Model Architecture

A custom CNN was developed using the Keras Functional API.

The architecture consists of:

1. Input Layer – 224 × 224 × 3
2. Data Augmentation
3. Convolutional Block 1 – 32 filters
4. Convolutional Block 2 – 64 filters
5. Convolutional Block 3 – 128 filters
6. Global Average Pooling
7. Fully Connected Dense Layer – 128 neurons
8. Dropout – 0.3
9. Output Layer – 38 neurons with Softmax activation

Each convolutional block uses:
- Conv2D
- Batch Normalization
- ReLU Activation
- Max Pooling

## ⚙️ Training Methodology

The following techniques were implemented:

- **Image Normalization:** Pixel values scaled from 0–255 to 0–1.
- **Data Augmentation:** Random horizontal flipping, rotation, and zooming.
- **Class Weighting:** Balanced class weights to address dataset imbalance.
- **Early Stopping:** Prevented unnecessary training and restored the best weights.
- **Model Checkpoint:** Saved the model with the lowest validation loss.
- **ReduceLROnPlateau:** Reduced the learning rate when validation loss stopped improving.

## 📊 Model Performance

The best checkpoint was selected based on validation loss.

| Metric | Result |
|---|---:|
| Test Accuracy | **76.04%** |
| Test Loss | 0.7837 |
| Macro F1-Score | 0.73 |
| Weighted F1-Score | 0.76 |
| Number of Classes | 38 |

### Evaluation

The model was evaluated using:

- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix

The confusion matrix and classification report were also generated to investigate class-wise performance and misclassifications.

Some disease categories achieved strong classification performance, while visually similar disease classes remained challenging.

## 📁 Project Files

| File | Description |
|---|---|
| `01_AgriVision_custom_CNN.ipynb` | Complete implementation and experimentation |
| `best_model.keras` | Trained CNN model |
| `cnn_training_history.json` | Training and validation history |
| `cnn_classification_report.txt` | Class-wise evaluation metrics |
| `cnn_confusion_matrix.csv` | Confusion matrix data |

## ⚠️ Limitations

- The model was trained and evaluated on PlantVillage images, which are largely captured under controlled conditions.
- Performance on real-world field images has not yet been established.
- Visually similar diseases can be misclassified.
- The model supports only the 38 categories represented in its training dataset.

Therefore, predictions should not be treated as definitive agricultural diagnoses.

## 🚀 Future Improvements

The next stages of AgriVision will focus on:

- Transfer Learning using MobileNetV2.
- Fine-tuning pretrained CNN architectures.
- Comparing custom CNN and pretrained models.
- Grad-CAM for visual explainability.
- FastAPI backend development.
- Frontend integration.
- Model deployment.

## 👨‍💻 Project Status

**Stage 1: Custom CNN — Completed ✅**

---

*AgriVision is an ongoing deep learning project focused on building an explainable and accessible plant disease classification system.*
