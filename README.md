# Social Media Sentiment Analysis & ML Model Performance Dashboard

[![Tableau](https://img.shields.io/badge/Tableau-Dashboard-orange?style=flat-square&logo=tableau)](https://public.tableau.com)
[![Python](https://img.shields.io/badge/Python-Data%20Analysis-blue?style=flat-square&logo=python)](https://www.python.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

## 📌 Project Overview
This repository contains the dataset, analytical outputs, and interactive Tableau workbook (`.twb`) developed to analyze multi-year social media sentiment trends (Positive, Neutral, and Distress) alongside machine learning classification model performance metrics.

Using a balanced dataset of **20,000 social media posts** spanning from **August 2009 to January 2017**, this project tracks shifts in emotional and behavioral indicators over time and benchmarks predictive model accuracy to support data-driven insights.

---

## 🗂️ Repository Structure

```text
├── 20019536_Tableau Result_Final.twb    # Main Tableau Workbook containing dashboards and worksheets
├── 20019536_Shreeraksha_Dataset.csv     # Primary dataset (20,000 labeled social media records)
├── sentiment_trends.csv                 # Annual proportions across sentiment categories (Positive, Neutral, Distress)
├── positive_trends.csv                  # Granular time-series data for positive sentiment indicators
├── neutral_trends.csv                   # Granular time-series data for neutral sentiment indicators
├── distress_trends.csv                  # Granular time-series data for distress/anxiety trend indicators
└── model_performance.csv                # Evaluation metrics (Accuracy, Precision, Recall, F1-Score) for ML models
```
## 📊 Dataset Descriptions

### 1. Primary Dataset (`20019536_Shreeraksha_Dataset.csv`)
* **Scale:** 20,000 records (10,000 per class label) from August 2009 to January 2017.
* **Columns:**
  * `post_id` & `post_created`: Unique post identifier and UTC timestamp.
  * `post_text`: Raw text content of the post.
  * `user_id`: Unique user identifier.
  * `followers`, `friends`, `favourites`, `statuses`, `retweets`: User profile and engagement metrics.
  * `label`: Binary classification target (`0` / `1`).

### 2. Aggregated Trend & Model Files
* **`sentiment_trends.csv`**: Tracks annual sentiment proportions (`year`, `Sentiment`, `Proportion`).
* **`positive_trends.csv` / `neutral_trends.csv` / `distress_trends.csv`**: Category-level time-series metrics (`F1` category descriptor, `F2` quantitative metric).
* **`model_performance.csv`**: Comparative classification benchmarks (`model`, `accuracy`, `precision`, `recall`, `f1`).

---

## 📈 Tableau Dashboard Features (`20019536_Tableau Result_Final.twb`)
The Tableau workbook features an interactive multi-view dashboard (**Dashboard 1**) built across four worksheets:
* **Sheet 1 (Positive Trends):** Visualizes positive sentiment trends with interactive category filtering.
* **Sheet 2 (Neutral Trends):** Tracks neutral sentiment distribution over time.
* **Sheet 3 (Distress Trends):** Monitors distress and anxiety-related sentiment indicators across years.
* **Sheet 4 (Model Performance):** Compares machine learning classification models across Accuracy, Precision, Recall, and F1-Score.

---

## 🚀 Getting Started

### Prerequisites
* **Tableau Desktop** or **Tableau Public / Reader** (Version 2025.2 or later).
* **Python 3.x** (`pandas`, `matplotlib`/`seaborn`) if reproducing data preprocessing or exploratory analysis.

### Usage
1. Clone or download this repository to your local machine.
2. Ensure all `.csv` data files are stored in the same directory (or relink the data sources when prompted in Tableau).
3. Open `20019536_Tableau Result_Final.twb` in Tableau Desktop to explore the interactive dashboard.

---

## 👤 Author
* **Shreeraksha K S** — MSc in Data Analytics
