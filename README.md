
[README.md](https://github.com/user-attachments/files/21757349/README.md)
# Diabetes Prediction Web Application

An interactive **Machine Learning** web application built using **Streamlit** to predict whether a patient is diabetic based on medical data.  
The application allows dataset exploration, data visualization, model training, and real-time prediction.

## Features

- **Dataset Overview**
  - Displays dataset shape, columns, and data types
  - View sample records
  - Interactive column filtering

- **Data Visualizations**
  - Diabetes outcome distribution histogram
  - Correlation heatmap of all features
  - Optional pairplot to see feature relationships

- **Model Training**
  - Trains Logistic Regression and Random Forest Classifier
  - Displays model accuracy
  - Highlights the best-performing model
  - Shows confusion matrix
  - Saves the trained model (`model.pkl`)

- **Prediction**
  - User inputs patient details
  - Predicts diabetes outcome (Diabetic / Non-Diabetic)
  - Displays prediction confidence score

## Project Structure

diabetes-prediction/
│
├── app.py                 # Streamlit application code
├── Healthcare-Diabetes.csv # Dataset
├── model.pkl               # Trained best model
├── requirements.txt        # Dependencies
└── README.md               # Project documentation

## Dataset

- **Source**: Pima Indians Diabetes Dataset  
- **Target Variable**: `Outcome` (1 = Diabetic, 0 = Non-Diabetic)  
- **Features**:
  - Pregnancies
  - Glucose
  - BloodPressure
  - SkinThickness
  - Insulin
  - BMI
  - DiabetesPedigreeFunction
  - Age

## Installation & Setup

1. **Clone the Repository**
   ```bash
   git clone https://github.com/DhananjaniDasanayaka/diabetics-streamlit-app.git
   cd diabetics-streamlit-app
   ```

2. **Install Dependencies**
   ```bash
   pip install -r requirements.txt
   ```

3. **Run the Application**
   ```bash
   streamlit run app.py
   ```

## Live Demo

- **App URL**: [Diabetes Prediction App](https://4m7mtaduqbnjbytwpappgrs.streamlit.app/)  
- **GitHub Repository**: [GitHub Link](https://github.com/DhananjaniDasanayaka/diabetics-streamlit-app)

## Model Details

- **Algorithms Used**:
  - Logistic Regression
  - Random Forest Classifier
- **Best Model**: Random Forest Classifier
- **Evaluation Metrics**:
  - Accuracy
  - Confusion Matrix

## Screenshots

### Dataset Overview
![Dataset Overview](Dataset%20overview.PNG)

### Visualizations
![Visualizations](Visualizations.PNG)

### Model Training
![Model Training](Model%20Training.PNG)

### Prediction
![Prediction](Prediction.PNG)

## 🧑‍💻 Author
**Dhananjani Dasanayaka**
