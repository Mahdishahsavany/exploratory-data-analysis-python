<div align="center">

# 📊 Exploratory Data Analysis with Python

**Four end-to-end EDA projects on real-world datasets: Titanic, Restaurant Tips, NYC Taxis and Diamonds.**

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=for-the-badge)
![Seaborn](https://img.shields.io/badge/Seaborn-4C72B0?style=for-the-badge)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)

</div>

---

## 📑 Table of Contents

1. [Overview](#-overview)
2. [Datasets at a Glance](#-datasets-at-a-glance)
3. [Workflow](#-workflow)
4. [Key Findings](#-key-findings)
5. [Visual Highlights](#-visual-highlights)
6. [Project Structure](#-project-structure)
7. [How to Run](#-how-to-run)
8. [Tech Stack](#-tech-stack)
9. [Limitations](#-limitations)
10. [Contact](#-contact)

---

## 🎯 Overview

This repository contains four exploratory data analysis (EDA) notebooks built with **pandas**, **NumPy** and **Matplotlib**. Each notebook follows the same structured workflow: understand the data, clean it, then move from single-variable to multi-variable analysis, and finish with a written conclusion that includes limitations and next steps.

The goal is to practice asking clear questions of a dataset, answering them with data, and explaining the results honestly.

> The notebooks' explanations are written in **Persian (فارسی)** with English technical terms.

---

## 📊 Datasets at a Glance

All datasets are loaded directly with `seaborn.load_dataset(...)`, so no manual download is needed.

| # | Notebook | Dataset | Rows | Columns | Main question |
| :-: | --- | --- | :-: | :-: | --- |
| 1 | [`01_titanic_analysis.ipynb`](notebooks/01_titanic_analysis.ipynb) | 🚢 Titanic passengers | 891 | 15 | Which factors were linked to survival? |
| 2 | [`02_tips_analysis.ipynb`](notebooks/02_tips_analysis.ipynb) | 🍽️ Restaurant tips | 244 | 7 | What affects how much customers tip? |
| 3 | [`03_taxis_analysis.ipynb`](notebooks/03_taxis_analysis.ipynb) | 🚕 NYC taxi trips (March 2019) | 6,433 | 14 | How do payment, fare and tip differ by taxi color and area? |
| 4 | [`04_diamonds_analysis.ipynb`](notebooks/04_diamonds_analysis.ipynb) | 💎 Diamonds | 53,940 | 10 | What drives a diamond's price? |

---

## 🔄 Workflow

Every notebook follows the same structure:

| Step | What is done |
| --- | --- |
| **1. Data Understanding** | Shape, dtypes, descriptive statistics, missing values |
| **2. Data Cleaning** | Handling missing values, checking duplicates, validating categories, optimizing dtypes |
| **3. Univariate Analysis** | Distribution of single variables |
| **4. Bivariate Analysis** | Relationship between two variables |
| **5. Multivariate Analysis** | Combined effect of several variables |
| **6. Conclusion** | Findings, limitations and next steps |

---

## 🔍 Key Findings

### 🚢 Titanic
- **342 of 891 passengers (about 38%) survived.**
- About **74% of women** survived versus about **19% of men**, and survival dropped with ticket class (about 63% → 47% → 24%).
- Gender was the strongest factor: first-class women survived at about 97%, while third-class men survived at only about 13.5%.
- Traveling alone did not affect men and women the same way: alone women about 79% vs 71% with family, alone men about 16% vs 27%.

### 🍽️ Tips
- Average bill is about **$19.8** and average tip about **$3.0**; most tips are roughly **10–20%** of the bill.
- Men tipped slightly more on average (about $3.09 vs $2.84), but the effect was **not consistent across days**.
- **Sunday** had the highest average tip (about $3.26).

### 🚕 NYC Taxis
- Yellow taxis made about **85%** of the trips and **72%** of rides were paid by card.
- Cash tips are not recorded (average $0), so tip analysis only makes sense for **card payments**: about **$2.96** (yellow) vs **$1.34** (green).
- Green taxis dominate trips starting in Bronx (about 84%) and Brooklyn (about 82%), but account for only about **6%** of trips starting in Manhattan.

### 💎 Diamonds
- **Ideal** cut diamonds have the **lowest** average price (about $3,458), which looks surprising at first.
- The reason is **weight**: Ideal diamonds are lighter (about 0.70 carat vs 1.05 for Fair), and diamonds of **1 carat or more cost about 5× more** than lighter ones (about $8,142 vs $1,633).
- Naive group averages can be misleading; **carat is the dominant factor** in this dataset.

---

## 🖼️ Visual Highlights

### Titanic: survival rate by ticket class and sex
<p align="center">
  <img src="images/titanic_survival_class_sex.png" alt="Titanic survival by class and sex" width="48%">
  <img src="images/titanic_survival_by_sex.png" alt="Titanic survival by sex" width="48%">
</p>

### Tips: average tip by day and by day and sex
<p align="center">
  <img src="images/tips_avg_tip_by_day.png" alt="Average tip by day" width="48%">
  <img src="images/tips_avg_tip_day_sex.png" alt="Average tip by day and sex" width="48%">
</p>

### Taxis: tip by color and payment, trips by borough and color
<p align="center">
  <img src="images/taxis_tip_color_payment.png" alt="Tip by taxi color and payment" width="48%">
  <img src="images/taxis_trips_borough_color.png" alt="Trips by borough and taxi color" width="48%">
</p>

### Diamonds: price distribution and carat vs price
<p align="center">
  <img src="images/diamonds_price_distribution.png" alt="Diamond price distribution" width="48%">
  <img src="images/diamonds_carat_vs_price.png" alt="Carat versus price" width="48%">
</p>

---

## 📁 Project Structure

```text
exploratory-data-analysis-python/
├── notebooks/
│   ├── 01_titanic_analysis.ipynb
│   ├── 02_tips_analysis.ipynb
│   ├── 03_taxis_analysis.ipynb
│   └── 04_diamonds_analysis.ipynb
├── images/                 # Plots exported from the notebooks for this README
├── requirements.txt
├── .gitignore
└── README.md
```

---

## 🚀 How to Run

```bash
# 1. Clone the repository
git clone https://github.com/Mahdishahsavany/exploratory-data-analysis-python.git
cd exploratory-data-analysis-python

# 2. (Recommended) create a virtual environment
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate

# 3. Install dependencies
pip install -r requirements.txt

# 4. Launch Jupyter and open any notebook in the notebooks/ folder
jupyter notebook
```

> **Note:** `seaborn.load_dataset()` downloads each dataset from the seaborn data repository the first time it is used, so an internet connection is required on the first run.

---

## 🛠️ Tech Stack

| Tool | Used for |
| --- | --- |
| **Python** | Main language |
| **pandas** | Data loading, cleaning, grouping and aggregation |
| **NumPy** | Numerical operations and dtype optimization |
| **Matplotlib** | Bar charts, histograms and scatter plots |
| **Seaborn** | Loading the example datasets |
| **Jupyter Notebook** | Interactive analysis and documentation |

---

## ⚠️ Limitations

- The analyses are **descriptive** (averages and group comparisons). No statistical tests or predictive models are included, and a relationship in the data does not prove a cause.
- Some conclusions depend on small groups (for example, Friday in the Tips dataset), so small differences should not be treated as definitive.
- Each notebook lists its own limitations and next steps in its conclusion section.

---

## 📬 Contact

**Mahdi Shahsavany**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Mahdishahsavany-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/Mahdishahsavany)
[![GitHub](https://img.shields.io/badge/GitHub-Mahdishahsavany-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Mahdishahsavany)
[![Email](https://img.shields.io/badge/Email-mahdishahsavany%40gmail.com-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:mahdishahsavany@gmail.com)
