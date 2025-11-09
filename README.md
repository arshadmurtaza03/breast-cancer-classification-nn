# 🔬 Breast Cancer Classification using Neural Networks

This project is a machine learning model built to predict whether a breast tumor is **malignant (cancerous)** or **benign (non-cancerous)** based on 30 diagnostic features. The model is a simple neural network built with TensorFlow and Keras.

## 🎯 Project Goal
The objective is to build an accurate and reliable classifier using the Breast Cancer Wisconsin Diagnostic Dataset from Scikit-learn.

## 📊 Dataset
The project uses the **Breast Cancer Wisconsin (Diagnostic) Dataset** available in `sklearn.datasets`.

* **Instances:** 569
* **Features:** 30 numeric, predictive features (e.g., mean radius, mean texture, mean smoothness).
* **Target:** `0` (Malignant) or `1` (Benign).
* **Class Distribution:** 212 Malignant, 357 Benign.

## 🛠️ Methodology
The project follows a standard machine learning workflow:
1.  **Data Loading:** The dataset is loaded directly from Scikit-learn.
2.  **Data Exploration:** Checked for null values (none found) and visualized the class distribution (imbalance is minor).
3.  **Preprocessing:**
    * The features (X) and target (y) are separated.
    * The data is split into training (80%) and testing (20%) sets.
    * Features are scaled using `StandardScaler` to normalize the data for the neural network.
4.  **Model Building:** A Sequential Neural Network was built using Keras.
5.  **Training:** The model was trained for 50 epochs with a batch size of 32.
6.  **Evaluation:** The model's performance was evaluated on the unseen test set.

## 📈 Model Architecture
The neural network consists of:
* **Input Layer:** 30 input features.
* **Hidden Layer 1:** `Dense` layer with 16 neurons (ReLU activation).
* **Hidden Layer 2:** `Dense` layer with 8 neurons (ReLU activation).
* **Output Layer:** `Dense` layer with 1 neuron (Sigmoid activation) for binary classification.

The model is compiled with the **Adam** optimizer and **Binary Cross-Entropy** loss function.

## 🚀 Results
The model performed well on the test data:

* **Test Accuracy:** **94.74%**

### Classification Report
| | Precision | Recall | F1-Score |
| :--- | :---: | :---: | :---: |
| **Malignant (0)** | 0.89 | 0.98 | 0.93 |
| **Benign (1)** | 0.99 | 0.93 | 0.96 |

### Confusion Matrix
The confusion matrix shows a high number of correct predictions (True Positives and True Negatives) with very few errors.


## 🔧 Technologies Used
* Python
* TensorFlow / Keras
* Scikit-learn
* Pandas
* NumPy
* Matplotlib
* Seaborn
