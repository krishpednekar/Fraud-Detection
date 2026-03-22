# Fraud Detection System (End-to-End Machine Learning Project)

## Overview

This project implements an end-to-end machine learning pipeline for detecting fraudulent financial transactions. It covers the full workflow from data preprocessing and exploratory data analysis to model training, evaluation, and deployment using Streamlit.

## Objectives

* Detect fraudulent transactions using machine learning
* Handle imbalanced datasets effectively
* Build a reusable prediction pipeline
* Deploy an interactive web application using Streamlit

## Features

* Data preprocessing and cleaning
* Exploratory Data Analysis (EDA)
* Model training and evaluation
* Saved machine learning pipeline (.pkl)
* Streamlit-based user interface
* Structured and scalable project layout

## Tech Stack

* Language: Python
* Libraries: pandas, numpy, scikit-learn, matplotlib, seaborn
* Deployment: Streamlit
* Tools: Jupyter Notebook, Pickle

## Project Structure

```
Fraud-Detection/
│── fraud_detection.py
│── analysis_model.ipynb
│── fraud_detection_pipeline.pkl
│── data.txt
│── .gitignore
│── README.md
```

## Dataset

The dataset used in this project is:

AIML Dataset.csv

Due to GitHub file size limitations (100MB), the dataset is not included in this repository.

### Download Dataset

Download from the link below:
[https://www.kaggle.com/datasets/amanalisiddiqui/fraud-detection-dataset?resource=download]

### Setup Instructions

1. Ensure the file name is:
   AIML Dataset.csv

2. Place it in the root project directory:

```
Fraud-Detection/
│── AIML Dataset.csv
│── fraud_detection.py
│── analysis_model.ipynb
```

## Installation and Setup

### Clone the repository

```
git clone https://github.com/krishpednekar/Fraud-Detection.git
cd Fraud-Detection
```

### Create a virtual environment (recommended)

```
python -m venv venv
venv\Scripts\activate
```

### Install dependencies

```
pip install -r requirements.txt
```

## Running the Application

### Run Streamlit app

```
python -m streamlit run fraud_detection.py
```

### Run Jupyter Notebook (optional)

```
jupyter notebook analysis_model.ipynb
```

## Model Workflow

1. Data preprocessing
2. Feature engineering
3. Train-test split
4. Model training
5. Model evaluation (accuracy, precision, recall, F1-score)
6. Model serialization (.pkl)

## Future Improvements

* Real-time fraud detection dashboard
* Advanced models such as XGBoost or deep learning
* Cloud deployment (AWS, GCP)
* API integration using Flask or FastAPI

## Contributing

Contributions are welcome. Please fork the repository and submit a pull request.

## License

This project is licensed under the MIT License.

## Author

Krish Pednekar
https://github.com/krishpednekar

## Support

If you find this project useful, consider starring the repository.
