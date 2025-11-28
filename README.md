<!-- PROJECT LOGO -->
<p align="center">
  <img src="https://api.iconify.design/mdi:city-variant-outline.svg?color=%23007bff" width="120" />
</p>

<h1 align="center">UrbanPulse 311</h1>

<p align="center">
  <b>Smart Data Discovery on NYC 311 Service Requests</b><br>
  A clean, analytical, and insight-driven exploratory data project.
</p>

---

## 📌 Overview

**UrbanPulse 311** is a Smart Data Discovery project built for academic coursework.  
It performs **data understanding, preparation, wrangling, exploration, and statistical analysis**  
on the **NYC 311 Customer Service Requests dataset (2010–Present)**.

The goal is to uncover insights about:

- Public complaint patterns  
- Agency responsiveness  
- Geographic & temporal trends  
- Request closing efficiency  

This project is built using **Python**, **Jupyter Notebook**, **Pandas**, and **SciPy**.

---

## 🖼 Project Banner  


---

## 🌍 Dataset Description

Dataset: **NYC 311 Service Requests (2010–Present)**  
Rows: ~300,000  
Columns: 53  

Contains information such as:

- Complaint types  
- Agency details  
- Timestamps  
- Geographic coordinates  
- ZIP codes  
- Response & closing times  

The dataset is ideal for statistical analysis and real-world data preparation tasks.

---

## 🚀 Features

### ✔ Data Understanding
- Complete column profiling  
- Dataset characteristics  
- Identification of irrelevant attributes  

### ✔ Data Preparation
- Conversion of date columns  
- Creation of `Request_Closing_Time`  
- Removal of missing values  
- Cleanup of 30+ irrelevant fields  

### ✔ Exploratory Data Analysis
- Unique value extraction  
- Dataset distribution exploration  

### ✔ Statistical Analysis
- Summary statistics (sum, mean, std)  
- Skewness & kurtosis  
- Correlation matrix for all numerical variables  

---

## 🧠 Technologies Used

| Category | Tools |
|---------|-------|
| Language | Python |
| Notebook | Jupyter Notebook |
| Libraries | Pandas, NumPy, SciPy |

---

## 📂 Folder Structure


UrbanPulse-311/
│
├── notebook.ipynb 
├── README.md 



---

## 🧪 Example Code Snippets

### Convert date columns & calculate new field
```python
df['Created Date'] = pd.to_datetime(df['Created Date'])
df['Closed Date'] = pd.to_datetime(df['Closed Date'])

df['Request_Closing_Time'] = df['Closed Date'] - df['Created Date']

Drop irrelevant columns
df.drop(columns=columns_to_drop, inplace=True)
Remove missing values
df.dropna(inplace=True)

Summary statistics
numeric = df.select_dtypes(include=['int64','float64'])
for col in numeric.columns:
    print(col)
    print("Mean:", numeric[col].mean())
    print("Std Dev:", numeric[col].std())

📊 Insights & Outcomes

Cleaned 53 → 15 essential columns

Removed 9,000+ invalid records

Extracted statistical distributions for numeric fields

Computed correlation matrix

Identified complaint patterns, city service response trends

🧑‍💻 Author

Ankit Bhandari


📄 Coursework

The full academic submission is included in the repository.

📜 License

This project is for academic and research purposes only.
