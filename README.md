# Student Score Prediction using Linear Regression

## Project Overview

This project implements a **Simple Linear Regression Machine Learning Model** to predict a student's exam score based on the number of hours studied.

The model learns the relationship between study hours and exam scores using historical data and predicts the expected score for a new student.

## Objectives

- Understand and implement Simple Linear Regression.
- Perform basic data exploration using Pandas.
- Split the dataset into training and testing sets.
- Train a Linear Regression model using Scikit-learn.
- Evaluate model performance using regression metrics.
- Predict exam scores for new study-hour inputs.
- Visualize actual data and the regression line.

## Technologies Used

- Python
- Pandas
- Matplotlib
- Scikit-learn
- Jupyter Notebook / Google Colab

## Dataset Description

The project uses a simple sample dataset containing 10 observations.

| Feature | Description |
|---|---|
| Hours | Number of hours studied |
| Score | Student's exam score |

### Sample Dataset

| Hours | Score |
|---:|---:|
| 1 | 35 |
| 2 | 45 |
| 3 | 48 |
| 4 | 52 |
| 5 | 60 |
| 6 | 68 |
| 7 | 75 |
| 8 | 82 |
| 9 | 88 |
| 10 | 95 |

## Machine Learning Algorithm

**Simple Linear Regression**

Linear Regression is a supervised machine learning algorithm used to predict a continuous numerical value.

The mathematical equation is:

`Y = mX + C`

Where:
- Y = Predicted score
- X = Hours studied
- m = Slope (coefficient)
- C = Intercept

## Project Workflow

1. Import required Python libraries.
2. Create the sample dataset.
3. Perform Exploratory Data Analysis (EDA).
4. Separate features (X) and target (y).
5. Split data into training (80%) and testing (20%).
6. Train the Linear Regression model.
7. Predict student scores.
8. Evaluate model performance.
9. Visualize the regression line.

## Model Evaluation

The model performance is evaluated using:

- Mean Absolute Error (MAE)
- Mean Squared Error (MSE)
- R-squared (R²) Score

These metrics help understand the prediction errors and how well the model fits the dataset.

## Sample Prediction

The trained model predicts the exam score for a student who studies **4.5 hours**.

Expected prediction: Approximately **59.19 marks**.

*The prediction is based on the sample dataset and is not a guarantee of actual academic performance.*

## Project Structure

```text
Student-Score-Prediction-Linear-Regression/
│
├── Student_Score_Prediction.ipynb
├── README.md
└── requirements.txt
```

## Installation and Execution

### 1. Clone the repository

```bash
git clone https://github.com/YOUR_USERNAME/Student-Score-Prediction-Linear-Regression.git
```

### 2. Navigate to the project directory

```bash
cd Student-Score-Prediction-Linear-Regression
```

### 3. Install dependencies

```bash
pip install pandas matplotlib scikit-learn jupyter
```

### 4. Run the Jupyter Notebook

```bash
jupyter notebook
```

Open `Student_Score_Prediction.ipynb` and execute the cells.

Alternatively, upload the notebook to Google Colab.

## Learning Outcomes

Through this project, I learned:

- Fundamentals of supervised machine learning.
- Data preprocessing and exploration.
- Training and testing dataset splitting.
- Implementing Linear Regression.
- Model evaluation and prediction.
- Data visualization using Matplotlib.

## Future Improvements

- Use a larger real-world student performance dataset.
- Implement Multiple Linear Regression.
- Compare different regression algorithms.
- Improve prediction accuracy through feature engineering.
- Develop a simple web application using Streamlit.

## Author

**Ramana Naveen Kumar**

B.Tech – Computer Science and Engineering (Data Science)

GitHub: [rnaveenkumar-ds](https://github.com/rnaveenkumar-ds)

LinkedIn: [Ramana Naveen Kumar](https://linkedin.com/in/naveen-kumar-ramana/)

---

⭐ If you find this project useful, feel free to star this repository!
