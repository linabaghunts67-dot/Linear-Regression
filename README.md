# Insurance Charges – Linear Regression Model

This project builds and analyzes a **Linear Regression** model to predict **insurance charges** based on personal and lifestyle features (age, BMI, smoking status, etc.).  
The goal is to understand **which factors influence insurance cost the most** and how well a simple linear model can approximate the charges.

---

## 🧾 Dataset

The dataset contains columns such as (example):

- `age` – age of the person  
- `bmi` – body mass index  
- `children` – number of children  
- `smoker` – whether the person smokes  
- `region` – residential region  
- `charges` – medical insurance cost (target variable)

> ⚠️ If you are using a Kaggle/other dataset, you can add the link here later.

---

## 🧠 What I did in this project

Inside `LinearRegression.ipynb`, I:

1. **Loaded and explored the data**
   - Checked basic statistics and distributions
   - Looked at correlations between features and `charges`

2. **Preprocessed the data**
   - Converted categorical variables (like `smoker`, `region`, etc.) into numeric form
   - Split the data into training and test sets

3. **Trained a Linear Regression model**
   - Fit a model to predict `charges` from the available features
   - Extracted the **intercept** and **coefficients** of the model

4. **Evaluated the model**
   - Computed metrics such as R² and error measures
   - Compared which features have the strongest effect on insurance charges

5. **Interpreted the results**
   - Analyzed which factors increase or decrease the predicted cost
   - Commented on interesting findings (for example, the strong impact of smoking)

---

## 🛠 Technologies Used

- **Python**
- **pandas**, **NumPy** – data handling
- **scikit-learn** – Linear Regression and train/test split
- **matplotlib / seaborn** (if used) – basic visualization
- **Jupyter Notebook** – experimentation and analysis

---

## ▶️ How to run

1. Clone the repository:
   ```bash
   git clone <your-repo-url>
   cd <your-repo-folder>
