\# 🎓 Student Habits vs Academic Performance Prediction



\## 📌 Project Overview



This machine learning project predicts student exam scores based on various academic, lifestyle, and behavioral factors such as study hours, attendance, sleep habits, mental health, exercise frequency, internet quality, and more.



The objective is to understand which factors most strongly influence academic performance and compare multiple regression models.



\---



\## 📊 Dataset Features



\### Input Features



\* Age

\* Gender

\* Study Hours Per Day

\* Social Media Hours

\* Netflix Hours

\* Part-Time Job

\* Attendance Percentage

\* Sleep Hours

\* Diet Quality

\* Exercise Frequency

\* Parental Education Level

\* Internet Quality

\* Mental Health Rating

\* Extracurricular Participation



\### Target Variable



\* Exam Score



\---



\## 🛠️ Technologies Used



\* Python

\* Pandas

\* NumPy

\* Matplotlib

\* Seaborn

\* Scikit-Learn



\---



\## 🔄 Machine Learning Workflow



1\. Data Loading

2\. Exploratory Data Analysis (EDA)

3\. Missing Value Handling

4\. Categorical Encoding

5\. Feature Scaling

6\. Train-Test Split

7\. Model Training

8\. Hyperparameter Tuning using GridSearchCV

9\. Model Evaluation

10\. Visualization

11\. Feature Importance Analysis



\---



\## 🤖 Models Implemented



| Model                  | R² Score | MAE  | RMSE |

| ---------------------- | -------- | ---- | ---- |

| Linear Regression      | 0.8988   | 4.14 | 5.09 |

| Ridge Regression       | 0.8987   | 4.14 | 5.10 |

| Elastic Net Regression | 0.8979   | 4.16 | 5.12 |

| Lasso Regression       | 0.8702   | 4.63 | 5.77 |



\---



\## 🏆 Best Performing Model



\*\*Linear Regression\*\* achieved the highest performance among all tested models.



\* R² Score = 0.8988

\* MAE = 4.14

\* RMSE = 5.09



\---



\## 📈 Visualizations



\### Correlation Analysis



!\[Correlation Matrix](Images/corr-plot.png)



\### Actual vs Predicted Scores



!\[Linear Regression](Images/linearReg.png)



\### Model Performance Comparison



!\[Model Comparison](Images/model%20compare.png)



\### Feature Importance Analysis



!\[Feature Importance](Images/featuresImp.png)



\---



\## 🔍 Key Insights



\* Study Hours Per Day was the most influential feature affecting exam scores.

\* Mental Health Rating showed a strong positive impact on academic performance.

\* Exercise Frequency and Sleep Hours contributed positively.

\* Attendance Percentage improved student outcomes.

\* Lifestyle and study habits had a greater impact than demographic factors.



\---



\## 🚀 Future Improvements



\* Experiment with ensemble learning algorithms.

\* Deploy the model using Streamlit.

\* Perform advanced feature engineering.

\* Explore larger educational datasets.



\---



\## 👨‍💻 Author



\*\*Himanshu\*\*



B.Tech Computer Science (AI \& ML)

GLA University



