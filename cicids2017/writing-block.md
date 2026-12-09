# Network Intrusion Detection Using Feedforward Neural Networks

## 1. Project Description

This project investigates the use of Feedforward Neural Networks (FNNs) for binary network intrusion detection using the CICIDS2017 dataset.

The objective is to classify network traffic into two categories:

- **BENIGN (0):** Legitimate network activity.
- **ATTACK (1):** Malicious network activity.

A Random Forest classifier is implemented as a baseline before developing the neural network. This makes it possible to compare a traditional ensemble learning method with a deep learning approach on the same classification task.

### What this project covers

- Exploratory Data Analysis (EDA) and data quality assessment.
- Handling missing values and infinite observations.
- Removing redundant and correlated features.
- Feature scaling using RobustScaler.
- Addressing class imbalance .
- Implementing a Random Forest classifier.
- Designing and training a Feedforward Neural Network.
- Evaluating binary classifiers using multiple performance metrics.
- Comparing traditional machine learning and deep learning approaches.

### Skills and competencies developed

After working through this project, I gained practical experience in:

- Developing end-to-end machine learning pipelines for cybersecurity applications.
- Preparing network traffic datasets for supervised learning.
- Understanding the impact of class imbalance on classification.
- Applying feature selection and dimensionality reduction techniques.
- Implementing neural networks with TensorFlow/Keras.
- Evaluating classification models beyond accuracy, particularly using recall, precision, F1-score and ROC-AUC.
- Comparing model performance and identifying situations where traditional machine learning can outperform deep learning.

## 2. Experimental Environment and Reproducibility

### Dataset

The dataset used in this project is the cicids2017 and can be download here https://www.kaggle.com/datasets/chethuhn/network-intrusion-dataset

### Environment

The experiments were conducted using Google Colab, with Google Drive used to access the dataset.

**Main libraries:**

- Python
- Pandas and NumPy – Data manipulation.
- Matplotlib and Seaborn – Data visualization.
- Scikit-learn – Data splitting, preprocessing, Random Forest and evaluation.
- TensorFlow/Keras – Neural network development.

### Dataset access and file organization


A reproducible setup requires:

1. Access to the CICIDS2017 sample CSV.
2. A Google Colab environment.
3. Google Drive mounted and the dataset placed at the expected path.
4. Installation of the required Python libraries.



**6. Evaluation**

Both models are evaluated using:

- Accuracy
- Precision
- Recall
- F1-score
- ROC-AUC
- Confusion matrix


## 3. Experimental Findings and Conclusions

### Random Forest performance

The Random Forest classifier achieved:

| Metric | Score |
|---|---:|
| Accuracy | 0.997 |
| Recall | 0.997 |
| F1-score | 0.998 |
| ROC-AUC | 0.999 |

These results indicate very strong classification performance on the held-out test set.

### Feedforward Neural Network performance

The FNN achieved:

| Metric | Score |
|---|---:|
| Accuracy | 0.9322 |
| Precision | 0.9195 |
| Recall | 0.9719 |
| F1-score | 0.9450 |
| ROC-AUC | 0.9222 |

The model achieved a high recall of 97.19%, meaning it identified a large proportion of the malicious traffic observations. However, its precision was lower, indicating that some benign observations were incorrectly classified as attacks.


The Random Forest outperformed the Feedforward Neural Network across the reported comparable metrics.

One particularly interesting observation is that the FNN achieved high recall but did not match the Random Forest's overall discrimination performance.

This experiment illustrates that increasing model complexity does not necessarily translate into better predictive performance, especially when working with structured, tabular network traffic data.

It also highlights the importance of selecting evaluation metrics according to the application. In intrusion detection, missing an actual attack can be costly, so recall deserves particular attention alongside precision and false-positive rates.

