# 📊 Week 1 – Student Performance EDA
**NSP Nexus Internship Project**

---

## 📘 Project Overview
This project analyzes student exam performance data to identify patterns and insights related to:
- Gender
- Lunch type
- Parental level of education
- Test preparation course

Dataset Source: [Kaggle - Students Performance in Exams](https://www.kaggle.com/datasets/spscientist/students-performance-in-exams)

---

## 🧩 Dataset Description
| Column | Description |
|:--|:--|
| gender | Student’s gender |
| parental level of education | Highest education level of a parent |
| lunch | Type of lunch (standard or free/reduced) |
| test preparation course | Whether the student completed a test preparation course |
| math score | Student’s math exam score (0–100) |
| reading score | Student’s reading exam score (0–100) |
| writing score | Student’s writing exam score (0–100) |

---

## 🛠️ Tools & Libraries
- **Python**
- **Pandas** – for data handling
- **Matplotlib & Seaborn** – for data visualization
- **Google Colab** – notebook environment

---

## 📈 Steps Performed

### 1️⃣ Load the Dataset
- Used `pandas.read_csv()` to load `StudentsPerformance.csv`
- Previewed data using `df.head()`

### 2️⃣ Explore and Clean
- Checked structure with `df.info()` and `df.describe()`
- Verified missing values with `df.isnull().sum()`

### 3️⃣ Analyze Score Patterns
Used `groupby()` and `mean()` to identify relationships between:
- Gender and scores  
- Lunch type and scores  
- Parental education and scores  
- Test preparation course and scores  

### 4️⃣ Visualize the Data
Created clean, labeled visualizations using Seaborn:
- **Bar Plots** – for category comparisons  
- **Box Plots** – for distributions  
- **Histograms** – for overall score distributions  

### 5️⃣ Generate Insights
Summarized 4–5 data-driven insights from the EDA process.

---

## 📊 Key Insights
1. **Female students** generally perform better in **reading** and **writing**, while **male students** slightly outperform in **math**.  
2. Students who **completed the test preparation course** scored higher in all subjects.  
3. Students with **free/reduced lunch** performed marginally better than those with standard lunch.  
4. A **higher parental education level** correlates with better student performance.  
5. The dataset is **clean and balanced**, with no missing values.

---

## 📂 Project Submission
**Repository Name:** `Week1-StudentPerformance-EDA`

Include:
- `Week1_StudentPerformance_EDA.ipynb`
- `README.md`

---

## 🕒 Deadline
**Saturday – 11:59 PM**

---

## ✍️ Author
**[Your Name]**  
NSP Nexus Internship – Data Science, Week 1
