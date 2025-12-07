# 📊 Restaurant Customer Behavior Analysis (EDA)

A clean and structured exploratory data analysis on customer dining behavior, demographics, cuisine preferences, satisfaction scores, and lifestyle factors.  
This project uncovers meaningful insights that can help restaurants understand their target audience, improve services, and make data-driven decisions.

---

## 📦 Dataset

The dataset contains ~200 customer survey responses with details on:

- **Demographics:** Gender, Location, Year of Birth (Age derived)  
- **Profile:** Marital Status, Activity (Student / Professional)  
- **Preferences:** Budget, Cuisine Choice  
- **Lifestyle:** Alcohol & Smoking Habits  
- **Ratings:** Food, Service, Overall  
- **Dining Frequency:** Whether they dine out often (Yes/No)

---

## 🚀 Project Overview

This project follows a full EDA workflow:

### ✔ Data Preparation
- Clean and standardize column names  
- Convert data types for categorical and numeric fields  
- Handle missing values appropriately  
- Create new features:
  - **Age = 2025 − YOB**
  - **Avg_Rating = mean(Food_Rating, Service_Rating, Overall_Rating)**

### ✔ Exploratory Analysis
- Distribution plots for Age, Budget, Cuisines, Alcohol, Smoker  
- Comparison of ratings by gender, activity type, and cuisine  
- Crosstabs for behavior patterns (e.g., Alcohol × Smoker)  
- Heatmaps for rating correlations  
- Segmentation of frequent diners (Often A S = Yes)

---

## 🔎 Insights Explored

This EDA provides answers to questions such as:

- Which cuisines are most preferred?  
- Do students or professionals tend to spend more?  
- How do alcohol/smoking habits relate to dining patterns?  
- What factors influence higher overall ratings?  
- Who are the most frequent diners?  
- How strongly are food, service, and overall ratings correlated?

---

## 📊 Example Visuals (Generated in Notebook)

- Age distribution histogram  
- Cuisine preference bar chart  
- Budget vs Age boxplot  
- Alcohol vs Smoker heatmap  
- Rating correlation heatmap  
- Activity × Cuisine stacked bar chart  


---

## 🧰 Tools Used

- **Python** – Pandas, NumPy  
- **Matplotlib & Seaborn** – visualizations  
- **Jupyter Notebook** – analysis environment  


