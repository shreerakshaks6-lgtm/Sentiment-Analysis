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
