
# ☕ How Much Coffee Do You Need? – Machine Learning Predictor

## 📌 Overview
This project predicts the **number of coffee cups** a person might need in a day based on:
- Hours of sleep 😴
- Stress level (1–10) 😤
- Deadline pressure (Yes/No) ⏳

It’s a **simple regression-based ML model** designed as a fun, small-scale project for academic purposes.

---

## 🎯 Objective
The goal is to demonstrate a **machine learning regression pipeline** using a **randomly generated dataset** that simulates coffee consumption patterns in students and professionals.

---

## 🧠 Methodology
1. **Dataset Generation**  
   - Synthetic dataset of 100 samples created with NumPy.
   - Formula:  
     ```
     Coffee = (8 - Hours_Slept) + (Stress_Level × 0.3) + (Deadline × 2) + Noise
     ```
   - Random noise is added to simulate real-world unpredictability.

2. **Feature Selection**  
   - `Hours_Slept`: Continuous (float)  
   - `Stress_Level`: Integer (1–10)  
   - `Deadline_Pressure`: Binary (0 = No, 1 = Yes)  

3. **Model Training**  
   - Algorithm: **Linear Regression** (Scikit-learn)
   - Train-test split: 80/20
   - Metrics: R² Score, RMSE

4. **Prediction Function**  
   - Custom function to take user inputs and predict coffee requirement.

---

## 📂 Project Structure
````

coffee-predictor/
│
├── coffee_data.csv      # Generated dataset
├── coffee_predictor.py  # Model training + prediction
├── README.md            # Project documentation
└── requirements.txt     # Python dependencies

````

---

## 📊 Results
Example predictions:
| Hours Slept | Stress Level | Deadline | Predicted Coffee Cups |
|-------------|-------------|----------|-----------------------|
| 4           | 8           | 1        | 6.7                   |
| 7           | 2           | 0        | 1.5                   |
| 5           | 10          | 1        | 7.3                   |

Scatter plot of sleep vs coffee consumption (color = stress level):  

![Sleep vs Coffee](plot.png)

---

## 🚀 How to Run
```bash
run the main.ipynb
````

---

## 📌 Dependencies

* Python 3.13
* pandas
* numpy
* scikit-learn
* matplotlib

---

## 📝 Notes

* This project is purely for **fun and educational purposes**.
* The dataset is **synthetic**, meaning no real coffee drinkers were harmed in the making of this model.
* Accuracy depends on how relatable your fake data is to actual caffeine addicts.

