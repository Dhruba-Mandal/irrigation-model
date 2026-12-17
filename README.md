# Smart Irrigation Prediction System

### (Using Machine Learning)

*Machine Learning – Project Based Learning (PBL)*

A Machine Learning project focused on predicting agricultural irrigation requirements using numerical and categorical agricultural data.

The system uses a Histogram-Based Gradient Boosting Classifier to analyze agricultural parameters and predict irrigation requirements. It also provides an interactive dashboard where users can enter farm-related data and obtain model-generated irrigation predictions with class probabilities.

---

## Academic Information

| ***Field*** | ***Details*** |
| :--- | :--- |
| University | Brainware University |
| Course | BCA (MAWT) |
| Semester | 5th |
| Student Name | Dhruba Mandal |
| Student Code | BWU/BCM/24/020 |
| Subject | Machine Learning |
| Project Type | Project Based Learning (PBL) |
| Project Topic | AgriAgent – Smart Irrigation Prediction System |

---

## Project Overview

Agriculture plays an important role in food production, and efficient water management is essential for sustainable farming.

Traditional irrigation methods often depend on manual observation and fixed schedules, which may result in unnecessary water consumption.

This project uses Machine Learning techniques to analyze agricultural data and predict irrigation requirements based on different input parameters.

The system trains a classification model using agricultural training data and generates predictions for unseen farm data.

It also includes an interactive prediction dashboard that allows users to enter agricultural parameters and obtain irrigation predictions along with class probability estimates.

---

## Objectives

- Analyze agricultural data related to irrigation requirements.
- Understand the relationship between agricultural parameters and irrigation needs.
- Perform dataset loading and preprocessing.
- Identify numerical and categorical features.
- Apply categorical feature encoding.
- Train a Machine Learning classification model.
- Predict irrigation requirements.
- Evaluate model performance using classification metrics.
- Generate predictions for test datasets.
- Develop an interactive irrigation prediction interface.
- Display class probabilities for predicted irrigation categories.

---

## Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- Histogram-Based Gradient Boosting
- OrdinalEncoder
- ColumnTransformer
- Pipeline
- Google Colab
- IPyWidgets
- IPython
- HTML

---

## Dataset

*Agricultural Irrigation Prediction Dataset*

The project uses CSV files uploaded directly through Google Colab.

### Required Dataset

**1. train.csv**

Contains agricultural input features and the target variable.

**Target Variable:** `Irrigation_Need`

**2. test.csv (Optional)**

Contains agricultural input features for generating predictions.

The notebook requires `train.csv` to train and evaluate the model. The `test.csv` file is optional and is used for generating submission predictions.

### Dataset Features

The notebook automatically identifies:

- Numerical Features
- Categorical Features

The `id` column is excluded from model training when available.

The target variable is:

- `Irrigation_Need`

---

## Data Preprocessing

The following preprocessing techniques are implemented:

- Upload dataset using Google Colab.
- Load CSV files using Pandas.
- Separate input features and target variable.
- Remove the ID column when available.
- Identify numerical and categorical features.
- Analyze target class distribution.
- Split the dataset into training and validation sets.
- Apply stratified sampling.
- Encode categorical features using OrdinalEncoder.

### Categorical Feature Encoding

The project uses:

**OrdinalEncoder**

Configuration:

- `handle_unknown="use_encoded_value"`
- `unknown_value=-1`

This allows the model to handle previously unseen categorical values during prediction.

### Numerical Feature Processing

Numerical features are passed directly to the model without additional scaling.

---

## Machine Learning Algorithm

### Histogram-Based Gradient Boosting Classifier

This project implements the Histogram-Based Gradient Boosting Classifier provided by Scikit-learn.

It is an ensemble learning algorithm that builds decision trees sequentially, where each new tree attempts to improve the predictions of the previous trees.

### Model Configuration

- Algorithm: HistGradientBoostingClassifier
- Maximum Iterations: 250
- Learning Rate: 0.08
- Class Weight: Balanced
- Random State: 42

### Why Histogram-Based Gradient Boosting?

- Efficiently handles numerical datasets.
- Captures nonlinear relationships between features.
- Builds an ensemble of decision trees.
- Supports classification probability predictions.
- Uses histogram-based binning to improve training efficiency.
- Supports balanced class weighting.

---

## Model Training

The dataset is divided into two parts:

- Training Data: 80%
- Validation Data: 20%

**Random State:** 42

**Stratification:** Enabled

The stratified split helps maintain the target class distribution in both training and validation datasets.

The Machine Learning model is trained using a Scikit-learn Pipeline.

The pipeline combines:

1. ColumnTransformer for preprocessing.
2. OrdinalEncoder for categorical features.
3. Histogram-Based Gradient Boosting Classifier for prediction.

---

## Model Evaluation

The trained model is evaluated using the following metrics:

- Accuracy
- Precision
- Recall
- F1-Score
- Classification Report

### Accuracy

Accuracy measures the proportion of correctly predicted irrigation requirements.

### Classification Report

The classification report provides:

- Precision
- Recall
- F1-Score
- Support

These metrics help evaluate the performance of the model across different irrigation classes.

The validation accuracy and classification report are displayed after model training.

---

## Test Dataset Prediction

The project supports optional test dataset prediction.

When `test.csv` is uploaded:

1. The test dataset is loaded.
2. Its columns are aligned with the training features.
3. The trained model generates predictions.
4. Predictions are stored in a submission DataFrame.
5. A CSV file is generated automatically.

**Generated File:** `submission.csv`

The generated submission file contains:

- `id`
- `Irrigation_Need`

The notebook also provides an option to download the generated CSV file.

---

## Interactive Irrigation Prediction System

The project includes an interactive prediction dashboard developed using IPyWidgets.

Users can enter agricultural feature values through interactive input controls.

### Input Parameters

The dashboard automatically generates input controls based on the training dataset.

**Categorical Inputs:**

- Dropdown menus for categorical features.
- Text inputs when no categorical options are available.

**Numerical Inputs:**

- FloatText inputs.
- Default values initialized using the median of the training features.

### Prediction Output

After clicking the **Predict Irrigation Need** button, the system generates:

- Predicted Irrigation Requirement.
- Class Probabilities.
- Interactive Prediction Result.

### Class Probability

The model uses `predict_proba()` to calculate the estimated probability of each target class.

The probabilities are displayed as percentages in the interactive prediction output.

---

## Interactive Dashboard

The dashboard is designed with:

- AgriAgent branding.
- Green-themed interface.
- Two-column input layout.
- Custom agricultural feature inputs.
- Prediction button.
- Dynamic prediction output.
- Class probability display.

The interface allows users to test the trained Machine Learning model with custom agricultural data.

---

## Project Workflow

1. Install required Python dependencies.
2. Upload `train.csv` and optional `test.csv`.
3. Load and explore the datasets.
4. Separate input features and target variable.
5. Identify numerical and categorical features.
6. Perform stratified training-validation split.
7. Apply categorical feature encoding.
8. Build the Machine Learning pipeline.
9. Train the Histogram-Based Gradient Boosting Classifier.
10. Evaluate model performance.
11. Generate predictions for the test dataset when available.
12. Generate `submission.csv`.
13. Create the interactive prediction dashboard.
14. Enter custom agricultural data.
15. Generate irrigation predictions and class probabilities.

---

## How to Run

1. Download or clone this repository.
2. Open `irrigation_model.ipynb` using Google Colab.
3. Execute the notebook cell.
4. Upload the required `train.csv` file when prompted.
5. Optionally upload `test.csv` for test predictions.
6. Allow the model to perform preprocessing and training.
7. Review the validation accuracy and classification report.
8. Explore the interactive irrigation prediction dashboard.
9. Enter custom agricultural values and generate predictions.

### Install Required Dependencies

```bash
pip install scikit-learn ipywidgets numpy pandas
