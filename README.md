# 🎓 Student Exam Performance Predictor

An end-to-end Machine Learning project that predicts a student's **math score** based on demographic and academic factors such as gender, ethnicity, parental education, lunch type, test preparation course, and reading/writing scores. The project follows a modular, production-style ML pipeline (ingestion → transformation → training → prediction) and is served through a Flask web app, deployable on AWS Elastic Beanstalk.

## 📌 Overview

This project explores how a student's background and other exam scores relate to their math performance. It covers the complete ML lifecycle:

- Exploratory Data Analysis (EDA) and model experimentation in Jupyter notebooks
- A modular, reusable training pipeline (data ingestion, preprocessing, model selection & training)
- A prediction pipeline that loads the trained model/preprocessor and serves predictions
- A Flask web interface where users can input student details and get a predicted math score
- Deployment configuration for AWS Elastic Beanstalk

## 🗂️ Project Structure

```
mlproject/
├── artifacts/                     # Generated data & trained model/preprocessor (created at runtime)
│   ├── data.csv
│   ├── train.csv
│   ├── test.csv
│   ├── preprocessor.pkl
│   └── model.pkl
├── Notebook/
│   ├── data/stud.csv              # Raw dataset
│   ├── 1 . EDA STUDENT PERFORMANCE .ipynb
│   └── 2. MODEL TRAINING.ipynb
├── src/
│   ├── componet/                  # Core ML components
│   │   ├── data_ingestion.py      # Reads raw data, splits into train/test
│   │   ├── data_transformation.py # Builds preprocessing pipeline (imputing, encoding, scaling)
│   │   └── model_trainer.py       # Trains & evaluates multiple regression models, saves the best one
│   ├── pipeline/
│   │   ├── train_pipeline.py
│   │   └── predict_pipeline.py    # Loads model/preprocessor and returns predictions
│   ├── exception.py                # Custom exception handling
│   ├── logger.py                   # Logging configuration
│   └── utils.py                    # Shared helper functions (save/load objects, model evaluation)
├── templates/
│   ├── index.html                  # Landing page
│   └── home.html                   # Prediction form
├── app.py / application.py         # Flask application entry point
├── requirements.txt
├── setup.py
└── .ebextensions/                  # AWS Elastic Beanstalk configuration
```

## ⚙️ Tech Stack

- **Language:** Python
- **ML/Data:** pandas, numpy, scikit-learn, CatBoost, XGBoost
- **Web Framework:** Flask
- **Serialization:** dill
- **Deployment:** AWS Elastic Beanstalk

## 📊 Dataset

The dataset (`Notebook/data/stud.csv`) contains student records with the following features:

| Feature | Description |
|---|---|
| `gender` | Student's gender |
| `race_ethnicity` | Ethnic group (A–E) |
| `parental_level_of_education` | Highest education level of parent(s) |
| `lunch` | Type of lunch (standard / free-reduced) |
| `test_preparation_course` | Whether the test prep course was completed |
| `reading_score` | Score in reading |
| `writing_score` | Score in writing |
| `math_score` | **Target variable** — score to predict |

## 🚀 Getting Started

### 1. Clone the repository
```bash
git clone <your-repo-url>
cd mlproject
```

### 2. Create a virtual environment & install dependencies
```bash
python -m venv venv
venv\Scripts\activate      # Windows
source venv/bin/activate   # macOS/Linux

pip install -r requirements.txt
```

### 3. Train the model
Running the data ingestion module executes the full pipeline — ingestion → transformation → training — and saves artifacts (`model.pkl`, `preprocessor.pkl`) to the `artifacts/` folder.
```bash
python src/componet/data_ingestion.py
```

### 4. Run the web app
```bash
python app.py
```
Visit `http://localhost:5000` in your browser, then go to `/predictdata` to use the prediction form.

## 🧠 Model Training

Multiple regression models are trained and evaluated automatically, with hyperparameter tuning via grid search, and the best-performing model (by R² score) is selected and saved:

- Linear Regression
- Decision Tree Regressor
- Random Forest Regressor
- Gradient Boosting Regressor
- AdaBoost Regressor
- XGBoost Regressor
- CatBoost Regressor

## 🔮 Making Predictions

The `PredictPipeline` class loads the saved model and preprocessor from `artifacts/` and transforms new input data (via the `CustomData` class) before returning a prediction. This is wired directly into the `/predictdata` route in the Flask app, so predictions can be made through the web form without writing any code.

## ☁️ Deployment

The project includes an `.ebextensions/python.config` file for deploying to **AWS Elastic Beanstalk**, pointing to `application.py` as the WSGI entry point.

## 📝 License

This project is open source and available for learning purposes. Feel free to fork and adapt it.

## 🙋 Author

**Suvendu Mallik**