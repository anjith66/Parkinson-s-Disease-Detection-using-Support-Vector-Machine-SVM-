# Parkinson's Disease Detection using Machine Learning

## Overview

This project predicts whether a person has Parkinson's Disease using Machine Learning. The model is built using the Support Vector Machine (SVM) algorithm and is trained on biomedical voice measurements.

Parkinson's Disease is a progressive neurological disorder that affects movement, speech, and balance. Early detection can assist healthcare professionals in diagnosis and treatment planning. This project demonstrates the complete Machine Learning workflow from data preprocessing to prediction.

---

## Features

- Data preprocessing and cleaning
- Exploratory Data Analysis (EDA)
- Feature scaling using StandardScaler
- Model training using Support Vector Machine (SVM)
- Model evaluation on training and testing datasets
- Predict disease status for new patient data
- Easy-to-understand implementation using Scikit-learn

---

## Dataset

The dataset contains biomedical voice measurements collected from individuals.

### Target Variable

- **status**
  - `1` → Parkinson's Disease
  - `0` → Healthy

### Dataset Information

- Voice frequency measurements
- Jitter
- Shimmer
- Noise-to-Harmonic Ratio (NHR)
- Harmonic-to-Noise Ratio (HNR)
- Various nonlinear dynamic complexity measures

---

## Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- Jupyter Notebook

---

## Machine Learning Workflow

1. Import Libraries
2. Load Dataset
3. Data Exploration
4. Data Preprocessing
5. Feature Scaling
6. Train-Test Split
7. Model Training using SVM
8. Model Evaluation
9. Prediction on New Data

---

## Project Structure

```
Parkinson-Disease-Detection/
│
├── Parkinson's Disease Detection.ipynb
├── parkinsons.csv
├── README.md
├── LICENSE
└── requirements.txt
```

---

## Installation

Clone the repository

```bash
git clone https://github.com/anjith66/Parkinson-Disease-Detection.git
```

Navigate to the project folder

```bash
cd Parkinson-Disease-Detection
```

Install the required packages

```bash
pip install -r requirements.txt
```

---

## Required Libraries

```text
numpy
pandas
matplotlib
scikit-learn
jupyter
```

or install manually

```bash
pip install numpy pandas matplotlib scikit-learn notebook
```

---

## Model Used

**Support Vector Machine (SVM)**

Support Vector Machine is a supervised Machine Learning algorithm widely used for classification problems. It performs well on high-dimensional datasets and is effective for medical diagnosis tasks.

---

## Model Evaluation

The project evaluates the model using:

- Training Accuracy
- Testing Accuracy

Additional evaluation metrics can also be added, such as:

- Accuracy Score
- Precision
- Recall
- F1 Score
- Confusion Matrix

---

## Prediction Example

```python
input_data = (...)

input_array = np.asarray(input_data)
input_reshaped = input_array.reshape(1, -1)

prediction = model.predict(input_reshaped)

if prediction[0] == 0:
    print("Healthy Person")
else:
    print("Person has Parkinson's Disease")
```

---

## Applications

- Healthcare diagnosis support
- Medical research
- Disease screening
- AI-assisted healthcare systems
- Educational Machine Learning projects

---

## Future Improvements

- Hyperparameter tuning using GridSearchCV
- Cross-validation
- Feature selection
- Deployment using Streamlit or Flask
- REST API integration
- Model explainability using SHAP
- Deep Learning comparison

---

## Learning Outcomes

This project demonstrates:

- Data preprocessing
- Feature scaling
- Classification algorithms
- Model evaluation
- Medical data analysis
- Predictive analytics using Machine Learning

---

## Author

**Anjith Shetty**

If you found this project helpful, consider giving it a ⭐ on GitHub.

---

## License

This project is licensed under the MIT License.
