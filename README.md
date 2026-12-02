# 🏛️ Google Landmark Recognition Using Deep Learning

A deep learning-based image classification project for recognizing landmarks using Convolutional Neural Networks (CNN).

## 📌 Project Overview

The **Google Landmark Recognition** project uses computer vision and deep learning to identify famous landmarks from photographs. A Convolutional Neural Network is trained on labelled landmark images so that it can learn their visual patterns, such as shapes, textures and structures, and classify a new image into the correct landmark category.

Landmark recognition has practical uses in tourism apps, photo organization, travel guides and location identification.

**Note:** This is an educational project built to practise image classification with deep learning.

## 🎯 Objectives

- Understand how Convolutional Neural Networks work for image classification.
- Prepare and organize a landmark image dataset.
- Apply image preprocessing: resizing, normalization and augmentation.
- Build, train and evaluate a CNN model.
- Predict the landmark category of new images.
- Visualize training progress and prediction results.

## 🛠️ Technologies Used

- Python
- Convolutional Neural Networks (CNN)
- [TensorFlow / Keras / PyTorch]
- NumPy
- Pandas
- OpenCV / Pillow (PIL)
- Matplotlib
- Scikit-learn
- Jupyter Notebook / Kaggle / Google Colab

> Keep only the libraries you actually used.

## 📊 Dataset Description

The project uses a landmark image dataset based on **Google Landmarks**: [dataset name and link].

| Detail | Value |
|---|---|
| Number of landmark classes | [value] |
| Total images used | [value] |
| Training / validation / test split | [e.g. 70 / 15 / 15] |
| Image size after resizing | [e.g. 224 x 224] |

## ⚙️ Project Methodology

### 1. Importing Libraries
Import the Python libraries for data handling, image processing, visualization and deep learning.

### 2. Dataset Loading
Load the landmark images and their category labels from the dataset folders.

### 3. Image Preprocessing
Resize all images to a fixed size, normalize pixel values and [apply augmentation such as flipping, rotation and zoom to improve generalization].

### 4. Dataset Preparation
Split the data into training, validation and test sets, and encode the landmark labels.

### 5. Model Building
Build a CNN with [number] convolutional layers, pooling layers, [dropout] and fully connected layers, ending with a softmax layer that outputs the landmark class.

### 6. Model Training
Train the model for [number] epochs with the [Adam] optimizer and [categorical cross-entropy] loss, tracking accuracy and loss on the validation set.

### 7. Model Evaluation
Evaluate the model on the test set using accuracy, loss and a confusion matrix.

### 8. Prediction and Visualization
Run the trained model on new landmark images and display the predicted category with its confidence score.

## 📂 Project Structure

```text
Google-Landmark-Recognition/
│
├── Google_Landmark_Recognition.ipynb   # main notebook (use your actual file name)
├── README.md
├── requirements.txt
├── data/                # dataset or download instructions
├── models/              # saved trained model
└── results/             # screenshots of predictions and graphs
```

## 💻 Installation

1. Clone the repository:

```bash
git clone https://github.com/isaacrich080-ctrl/Google-Landmark-Recognition.git
cd Google-Landmark-Recognition
```

2. Install the required libraries:

```bash
pip install -r requirements.txt
```

## ▶️ How to Run

1. Open the notebook in Jupyter Notebook, Kaggle or Google Colab.
2. Set the dataset path to match your environment.
3. Run the notebook cells in order.
4. Train the model and review the accuracy and loss graphs.
5. Test the model by giving it a new landmark image.

## 📈 Results and Evaluation

| Metric | Value |
|---|---|
| Training accuracy | [value] |
| Validation accuracy | [value] |
| Test accuracy | [value] |

### Sample Predictions

Add 2 or 3 screenshots of input images with their predicted landmark names, plus the accuracy and loss graphs, for example:

```markdown
![Prediction result](results/prediction_1.png)
```

*Replace the `[value]` entries with the results from your own training run. Do not report numbers you did not measure.*

## ⚠️ Limitations

- Accuracy depends on the size and quality of the dataset.
- Landmarks that look alike can be confused.
- Poor lighting, unusual angles or partly hidden landmarks lower accuracy.
- The model only recognizes the landmark classes it was trained on.

## 🔮 Future Enhancements

- Use transfer learning with pretrained models such as ResNet, VGG or MobileNet.
- Increase the number of landmark classes and training images.
- Build a simple web app (Flask or Streamlit) where users upload a photo.
- Add location and landmark details to the prediction output.
- Deploy the model as a mobile or web application.

## 📝 Conclusion

This project demonstrates a complete deep learning workflow for image classification: dataset preparation, preprocessing, CNN model building, training, evaluation and prediction. It gave me practical experience with Python and computer vision, and with how CNNs learn to recognize visual patterns.

## 👨‍💻 Author

**P Paul Isaac Richard**

GitHub: https://github.com/isaacrich080-ctrl

LinkedIn: https://www.linkedin.com/in/paul-isaac-richard-49b143281
