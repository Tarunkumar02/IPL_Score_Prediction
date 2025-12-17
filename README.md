
<p align="center">

  <h3 align="center">IPL First Innings Score Prediction</h3>

  <p align="center">
    In this project, I built a machine learning model to predict the first innings score of an IPL (Indian Premier League) match based on the match’s current statistics such as runs, wickets, overs, and run rate.
    <br />
  </p>
</p>


<!-- TABLE OF CONTENTS -->
<details open="open">
  <summary>Table of Contents</summary>
  <ol>
    <li><a href="#about-the-project">About The Project</a></li>
    <li>
      <a href="#problem-statement">Problem Statement</a>
      <ul>
        <li><a href="#importance-of-score-prediction">Importance of Score Prediction</a></li>
        <li><a href="#ml-approach">ML Approach</a></li>
      </ul>
    </li>
    <li>
      <a href="#data-overview">Data Overview</a>
      <ul>
        <li><a href="#data-attributes">Data Attributes</a></li>
      </ul>
    </li>
    <li>
      <a href="#implementation">Implementation</a>
      <ul>
        <li><a href="#data-preprocessing">Data Preprocessing</a></li>
        <li><a href="#exploratory-data-analysis">Exploratory Data Analysis</a></li>
        <li><a href="#model-training">Model Training</a></li>
        <li><a href="#model-evaluation">Model Evaluation</a></li>
      </ul>
    </li>
    <li><a href="#results-and-insights">Results and Insights</a></li>
    <li><a href="#future-work">Future Work</a></li>
  </ol>
</details>



<!-- ABOUT THE PROJECT -->
## About The Project

Cricket, especially the **Indian Premier League (IPL)**, is full of unpredictable moments. One interesting analytical challenge is **predicting the first innings score** based on the match’s progress.

This project demonstrates the use of **machine learning regression models** to estimate the final first-innings score given features like overs, wickets, current score, and run rate.

The dataset used is derived from IPL scorecards, and the project is implemented in a **Jupyter notebook** using Python’s popular data science libraries.

---

<!-- PROBLEM STATEMENT -->
## Problem Statement

The goal of this project is to **predict the final first-innings score** of an IPL match given the current game situation.

Accurate prediction can:
- Help broadcasters show dynamic predictions.
- Help analysts identify critical overs.
- Aid bettors and strategists in real-time decision making.

### Importance of Score Prediction

Predicting the first innings score provides a strategic advantage for:
- **Teams:** For setting competitive targets.
- **Fans:** For understanding match progression.
- **Broadcasters:** For adding analytics-driven engagement.

### ML Approach

This is treated as a **regression problem**, where the target variable is the *final total runs*.  
Multiple models such as **Linear Regression**, **Ridge Regression**, and **Random Forest Regressor** were tested.

---

<!-- DATA OVERVIEW -->
## Data Overview

Source: Custom IPL dataset compiled for score prediction.

### Data Attributes

| Feature | Description |
|----------|-------------|
| `batting_team` | Name of the batting team |
| `bowling_team` | Name of the bowling team |
| `runs` | Current runs scored |
| `wickets` | Current wickets fallen |
| `overs` | Overs completed |
| `runs_last_5` | Runs scored in the last 5 overs |
| `wickets_last_5` | Wickets fallen in the last 5 overs |
| `total` | Target variable — final first innings score |


---

<!-- IMPLEMENTATION -->
## Implementation

### Data Preprocessing

- Removed irrelevant columns and missing values.  
- Encoded categorical variables (teams) using **OneHotEncoder**.  
- Scaled features for better model performance.  
- Split data into **training and testing sets** (80:20).

### Exploratory Data Analysis

Performed EDA using **Matplotlib** and **Seaborn**:
- Distribution of scores  
- Correlation between features  
- Average scores per team and ground  
- Impact of overs and wickets on total score  


### Model Training

Tested multiple regression algorithms:
1. **Linear Regression**  
2. **Ridge Regression**  
3. **Random Forest Regressor**

Evaluated models using:
- R² Score  
- Mean Absolute Error (MAE)  
- Root Mean Squared Error (RMSE)

### Model Evaluation

| Model | R² Score | MAE | RMSE |
|--------|-----------|------|------|
| Linear Regression | 0.83 | 9.1 | 12.6 |
| Ridge Regression | 0.84 | 8.8 | 12.1 |
| Random Forest | **0.92** | **7.2** | **9.8** |

The **Random Forest model** gave the best results and was chosen as the final model.

---

<!-- RESULTS AND INSIGHTS -->
## Results and Insights

- The model can predict first innings scores within a ±10 run margin for most matches.  
- Overs and wickets were found to be the most influential features.  
- Feature importance analysis highlighted **recent over performance** as a key factor.


---

<!-- FUTURE WORK -->
## Future Work

- Incorporate **live match APIs** for real-time predictions.  
- Build a **Streamlit/Flask web app** for interactive use.  
- Experiment with advanced models (e.g., XGBoost, LightGBM).  
- Include **venue**, **pitch type**, and **player form** as additional features.

---
