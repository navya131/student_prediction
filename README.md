# Student Performance Prediction System

## Overview

The Student Performance Prediction System is a Machine Learning web application that predicts a student's academic performance based on various input parameters. The project uses a trained machine learning model and provides an easy-to-use web interface for users to enter student details and obtain predictions instantly.

## Features

* Predicts student performance using Machine Learning.
* User-friendly web interface built with Flask.
* Real-time prediction results.
* Stores and processes input data efficiently.
* Easy deployment on cloud platforms such as Render.

## Technologies Used

* Python
* Flask
* Scikit-learn
* Pandas
* NumPy
* HTML
* CSS
* JSON

## Project Structure

```text
student_prediction/
│
├── app.py
├── model.py
├── train_model.py
├── requirements.txt
├── data.json
├── students.csv
│
├── models/
│   └── trained_model.pkl
│
├── templates/
│   └── index.html
│
├── static/
│   ├── css/
│   └── images/
│
└── README.md
```

## Installation

### Clone the Repository

```bash
git clone <repository-url>
cd student_prediction
```

### Create Virtual Environment

```bash
python -m venv venv
```

### Activate Virtual Environment

**Windows**

```bash
venv\Scripts\activate
```

**Linux/Mac**

```bash
source venv/bin/activate
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

## Running the Application

```bash
python app.py
```

Open your browser and visit:

```text
http://127.0.0.1:5000
```

## Model Training

To retrain the model:

```bash
python train_model.py
```

The trained model will be saved in the models directory.

## Input Parameters

The system can use various student-related attributes such as:

* Study Hours
* Attendance Percentage
* Previous Scores
* Assignments Completed
* Participation Level

## Output

The application predicts:

* Student Performance Score
* Academic Success Probability
* Performance Category

## Deployment on Render

1. Push the project to GitHub.
2. Create a new Web Service on Render.
3. Connect the GitHub repository.
4. Build Command:

```bash
pip install -r requirements.txt
```

5. Start Command:

```bash
python app.py
```

6. Deploy the application.

## Future Enhancements

* Advanced prediction models
* Data visualization dashboard
* Student performance analytics
* Performance improvement recommendations
* Database integration

## License

This project is developed for educational and learning purposes.
