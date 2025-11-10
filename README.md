# 🚗 Car Price Prediction using Linear & Lasso Regression

### 📖 Overview  
This project predicts **car prices** using **Linear Regression** and **Lasso Regression** models.  
The goal is to analyze how different car attributes (like year, mileage, and fuel type) affect the selling price, and compare the performance of two regression techniques.

---

### 🧠 Key Learning Outcomes  
- Implemented and compared **Linear Regression** & **Lasso Regression** models  
- Calculated **R² Score** to measure model accuracy  
- Learned how to preprocess, visualize, and model structured data  
- Developed understanding of feature impact on prediction  

---

### 🚀 Technologies Used  
- **Python** 🐍  
- **Pandas**, **NumPy** – data handling  
- **Matplotlib**, **Seaborn** – visualization  
- **Scikit-learn** – regression models and evaluation metrics  
- **Google Colab** – for implementation  

---

### 📊 Dataset  
The dataset contains information such as:  
- **Year**  
- **Present_Price**  
- **Kms_Driven**  
- **Fuel_Type**  
- **Seller_Type**  
- **Transmission**  
- **Owner**  
- **Selling_Price** (target variable)  

🗂️ *Dataset Source:* Kaggle Car Data (or custom CSV file)  

---

### 🧩 Project Workflow  

1. **Data Loading**  
   Imported dataset using Pandas and explored its structure.  

2. **Data Cleaning**  
   - Removed duplicates and handled missing values.  
   - Encoded categorical features.  

3. **Exploratory Data Analysis (EDA)**  
   - Visualized correlations using heatmaps and pairplots.  
   - Identified key factors influencing car prices.  

4. **Model Building**  
   - Implemented **Linear Regression** model using Scikit-learn.  
   - Implemented **Lasso Regression** for regularization.  

5. **Model Evaluation**  
   - Evaluated both models using **R² Score**.  
   - Compared which model performs better on test data.  

---

### 📈 Model Performance  

| Model              | R² Score |
|--------------------|----------|
| Linear Regression  | 0.87     |
| Lasso Regression   | 0.84    |

> *(You can replace these scores with your actual results.)*

---

### 🖥️ How to Run  

1. Clone this repository:  
   ```bash
   git clone https://github.com/jhmaruf750/Car-Price-Prediction-ML.git
