<div align="center">

# 🚀 SpaceX Launch Success Prediction — IBM Capstone

[![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://python.org)
[![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)](https://jupyter.org)
[![IBM](https://img.shields.io/badge/IBM-052FAD?style=for-the-badge&logo=ibm&logoColor=white)](https://www.coursera.org/professional-certificates/ibm-data-science)
[![Scikit-Learn](https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)](https://scikit-learn.org)

> Capstone project for the IBM Data Science Professional Certificate — predicting Falcon 9 first-stage landing success.

</div>

---

## 🎯 Overview

This is the final capstone project of the **IBM Data Science Professional Certificate** on Coursera. The goal: predict whether SpaceX's Falcon 9 first stage will successfully land after launch — a key factor in determining launch cost (~$62M vs $165M for competitors).

---

## 📋 Project Phases

### 1. Data Collection
- SpaceX REST API data collection
- Web scraping from Wikipedia using BeautifulSoup

### 2. Data Wrangling
- Handling missing values
- One-hot encoding of categorical features
- Feature selection

### 3. Exploratory Data Analysis
- SQL-based analysis on launch data
- Visualization of launch sites, payload mass, orbit types
- Success rate trends over time

### 4. Interactive Visual Analytics
- Folium maps for launch site geospatial analysis
- Plotly Dash interactive dashboard

### 5. Predictive Modeling
- Logistic Regression, SVM, Decision Tree, KNN
- GridSearchCV hyperparameter tuning
- Best model selection based on accuracy

---

## 🔑 Key Findings

- Launch success rate has improved significantly over the years
- KSC LC-39A has the highest success rate among launch sites
- Heavier payloads to LEO orbit show higher success rates
- Decision Tree achieved the best classification accuracy

---

## 🚀 Getting Started

```bash
git clone https://github.com/Affanalikhan/IBM-applied-data-science-capstone-project-on-spaceX-dataset.git
cd IBM-applied-data-science-capstone-project-on-spaceX-dataset
pip install pandas numpy matplotlib seaborn scikit-learn folium dash plotly jupyter
jupyter notebook
```

---

## 🛠️ Tech Stack

`Python` · `Pandas` · `NumPy` · `Scikit-learn` · `Plotly Dash` · `Folium` · `BeautifulSoup` · `SQL` · `Jupyter`

---

## 🏆 Certificate

Part of the [IBM Data Science Professional Certificate](https://www.coursera.org/professional-certificates/ibm-data-science) on Coursera.

---

<div align="center">
Made with ❤️ by <a href="https://github.com/Affanalikhan">Affan Ali Khan</a>
</div>
