# 🎓 Student Pass Predictor

An interactive Machine Learning web application that predicts whether a student is likely to pass or fail based on their study hours, attendance percentage, and previous marks.

This project uses **Logistic Regression** and **Streamlit** to turn a simple ML model into an interactive web application.

## 🚀 Features

- Predicts whether a student will PASS or FAIL.
- Displays the predicted probability of passing.
- Interactive sliders for student details.
- Shows Logistic Regression model coefficients.
- Allows users to explore the training dataset.
- Uses Streamlit caching to avoid unnecessary model retraining.

## 🛠️ Technologies Used

- Python
- Pandas
- Scikit-learn
- Streamlit
- Logistic Regression
- CSV Dataset

## 📂 Project Structure

```text
student-pass-predictor/
│
├── app.py
├── my_students.csv
└── README.md
```

## ⚙️ How to Run Locally

**1. Clone the repository**

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

**2. Navigate to the project folder**

```bash
cd student-pass-predictor
```

**3. Install the required libraries**

```bash
pip install pandas streamlit scikit-learn
```

**4. Run the Streamlit application**

```bash
streamlit run app.py
```

The application will open in your web browser.

## 🧠 Machine Learning Model

This project uses **Logistic Regression**, a supervised machine learning classification algorithm.

### Input Features

| Feature | Description |
|---|---|
| hours_studied | Number of hours studied |
| attendance | Attendance percentage |
| prev_marks | Previous examination marks |

### Target Variable

- `1` → PASS
- `0` → FAIL

The model is trained using the `my_students.csv` dataset.

## 📊 Prediction Output

The application displays:
- Predicted result (PASS / FAIL).
- Probability of passing.
- Model confidence indicator.

## ⚠️ Disclaimer

This project is created for educational purposes. Predictions depend on the training dataset and should not be treated as actual academic assessments.

## 👨‍💻 Author

**Gouttam Kasera**

Data Science Student | Aspiring Data Scientist

---

⭐ If you find this project interesting, consider giving it a star!
