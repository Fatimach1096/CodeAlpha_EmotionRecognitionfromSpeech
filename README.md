#  Emotion Recognition from Speech using Deep Learning

##  Project Overview
This project focuses on **Speech Emotion Recognition (SER)** using deep learning techniques. It classifies human emotions from speech recordings by converting audio signals into spectrogram images and training multiple neural network architectures.

The project compares the performance of:
- CNN-X (Custom CNN)
- Multi-Layer Perceptron (MLP)
- VGG16 (Transfer Learning)
- InceptionV3 (Transfer Learning)

---

##  Dataset

**RAVDESS (Ryerson Audio-Visual Database of Emotional Speech and Song)**

The dataset contains speech recordings representing eight different emotions:

- Neutral
- Calm
- Happy
- Sad
- Angry
- Fearful
- Disgust
- Surprised

---

##  Features

- Audio preprocessing using Librosa
- Spectrogram generation
- Emotion label extraction from filenames
- Custom CNN architecture
- MLP implementation
- Transfer learning using VGG16
- Transfer learning using InceptionV3
- Model comparison
- Accuracy, Precision, Recall and F1-score evaluation
- Confusion Matrix visualization
- Training history plots

---

##  Technologies Used

- Python
- TensorFlow / Keras
- NumPy
- Pandas
- Librosa
- OpenCV
- Matplotlib
- Seaborn
- Scikit-learn

---

##  Model Evaluation

The models are evaluated using:

- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix
- Training & Validation Curves

---

##  Project Structure

```
Emotion Recognition from Speech.ipynb
README.md
Dataset (RAVDESS)
```

---

##  How to Run

1. Clone the repository.

```bash
git clone https://github.com/yourusername/Emotion-Recognition-from-Speech.git
```

2. Install dependencies.

```bash
pip install tensorflow librosa opencv-python matplotlib seaborn scikit-learn pandas numpy
```

3. Download the RAVDESS dataset.

4. Update the dataset path inside the notebook.

5. Run all notebook cells.

---

##  Future Improvements

- Real-time emotion recognition
- Support for additional speech datasets
- Audio data augmentation
- Hyperparameter tuning
- Deployment as a web application

---

##  Author

**Fatima Chaudhary**

BS Bioinformatics Student

Interested in:
- Bioinformatics
- Machine Learning
- Deep Learning
- Speech Processing
- Artificial Intelligence

---

## ⭐ If you found this project useful, consider giving it a star!
