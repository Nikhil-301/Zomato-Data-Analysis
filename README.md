# 📊 Zomato Data Analysis

## 📌 Project Overview
This project is a **data analysis of a Zomato dataset** using Python, focusing on understanding **restaurant trends and customer behavior** in a specific city.  
The analysis was performed in a **Jupyter Notebook** using popular Python libraries like **pandas**, **numpy**, **matplotlib**, and **seaborn**.

---

## 📂 Dataset
The dataset used in this analysis is named **`Zomato-data-.csv`** and contains information about various restaurants, including:

- **name**: Name of the restaurant  
- **online_order**: Whether the restaurant accepts online orders (`Yes/No`)  
- **book_table**: Whether table booking is available (`Yes/No`)  
- **rate**: The average rating of the restaurant (e.g., `4.1/5`)  
- **votes**: The total number of votes received  
- **approx_cost(for two people)**: Approximate cost for two people  
- **listed_in(type)**: The type of restaurant (e.g., Buffet, Cafe, etc.)  

---

## 🔍 Key Analyses & Findings
The Jupyter Notebook performs the following analyses:

1. **Data Loading & Inspection**  
   - Load data into a pandas DataFrame  
   - Check data types and null values  

2. **Data Cleaning**  
   - Convert `rate` column from string (e.g., `4.1/5`) to numeric  

3. **Exploratory Data Analysis (EDA)**  
   - **Restaurant Type Distribution** → Countplot for restaurant categories  
   - **Votes by Restaurant Type** → Line plot to show popularity  
   - **Top Restaurant by Votes** → Identify restaurant with the highest votes  
   - **Online Order Distribution** → Countplot of online order availability  
   - **Cost Distribution** → Countplot for `approx_cost(for two people)`  
   - **Online Order vs Rating** → Boxplot comparing ratings  
   - **Heatmap** → Relationship between restaurant type & online ordering  

---

## 📦 Requirements
To run this project, install the following Python libraries:

```bash
pip install pandas numpy matplotlib seaborn
