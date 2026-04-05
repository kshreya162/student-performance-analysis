# Student Performance Analysis

## Project Overview
This project performs Exploratory Data Analysis (EDA) on student performance data to understand the factors that influence academic results. The analysis focuses on identifying relationships between study habits, past academic history, resources available to students, and their final grades.

The project is implemented using Python with Pandas for data analysis and Matplotlib for visualization.

---

## Objectives
- Understand overall student performance levels
- Identify factors affecting final grades
- Analyse the relationship between study habits and academic results
- Visualize patterns in student performance data

---

## Dataset
The dataset contains information about students including demographic details, study habits, and academic scores.

Key columns used in analysis:
- studytime → weekly study time
- failures → number of past failures
- internet → internet access availability
- higher → intention to pursue higher education
- absences → number of absences
- G1, G2, G3 → student grades (G3 is final grade)

Dataset file: data/student_data.csv

---

## Technologies Used
- Python
- Pandas
- Matplotlib
- Google Colab / Jupyter Notebook

---

## Analysis Performed

### 1. Overall Performance Analysis
- Average final grade (G3)
- Maximum and minimum scores

### 2. Study Time vs Performance
Analysed whether increased study time leads to better academic performance.

### 3. Past Failures vs Performance
Observed how previous failures affect final grades.

### 4. Internet Access vs Performance
Compared performance of students with and without internet access.

### 5. Higher Education Intention
Examined whether students planning higher education perform better academically.

### 6. Absences vs Performance
Studied how attendance affects final grades.

---

## Visualizations
The project includes bar charts showing relationships between:

- Study time and final grade
- Number of failures and final grade
- Internet access and final grade
- Higher education intention and final grade

---

## Key Insights
- Students who study more tend to achieve higher final grades.
- Students with past failures generally score lower.
- Access to internet shows slight improvement in academic performance.
- Students planning higher education tend to perform better.
- Higher number of absences can negatively affect final grades.

---

## Project Structure
student-performance-analysis
│
├── data
│ └── student_data.csv
│
├── analysis.ipynb
│
└── README.md


---

## Learning Outcome
Through this project, I improved my understanding of:
- Data analysis using Pandas
- Grouping and aggregation techniques
- Identifying patterns in real-world datasets
- Data visualization using Matplotlib
- Structuring a data science project

---

## Future Improvements
- Apply statistical correlation analysis
- Build predictive model using machine learning
- Perform deeper feature analysis
- Create interactive visualizations
