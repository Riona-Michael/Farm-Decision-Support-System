# Precision Agriculture Performance Monitoring System

A lightweight, Python-based agronomic monitoring system built in **Google Colab** that analyzes soil nutrient and climate data to generate an interactive, standalone **HTML dashboard**.

##  Overview
This tool processes agro-climatic metrics—**Nitrogen (N), Phosphorus (P), Potassium (K), Temperature, Humidity, Soil pH, and Rainfall**—to monitor field health, detect soil pH anomalies, and compare nutrient profiles across crop varieties without requiring external BI tools.

## Key Features
* **Automated KPI Tracking:** Computes average soil pH, temperature, rainfall, and nutrient balances across crop categories.
* **Anomaly Detection:** Flags acidic (`pH < 5.5`) and alkaline (`pH > 7.5`) soil conditions automatically.
* **Interactive HTML Export:** Bundles all charts and data into a single `precision_agriculture_dashboard.html` file viewable in any browser.

## Tech Stack
* **Environment:** Google Colab
* **Language:** Python 3
* **Libraries:** `pandas`, `plotly`
* **Dataset:** [Precision Agriculture Dataset (Kaggle)][(https://kaggle.com](https://www.kaggle.com/datasets/bhagvendersingh/precision-agriculture-dataset?resource=download))

## Quick Start
1. Download the dataset CSV from [Kaggle]([https://kaggle.com](https://www.kaggle.com/datasets/bhagvendersingh/precision-agriculture-dataset?resource=download)).
2. Open the notebook in **Google Colab** and run all cells after defining the path where the dataset is saved.
3. Inspect the interactive dashboard inline or open the auto-downloaded `precision_agriculture_dashboard.html` file in your browser.

<img width="505" height="320" alt="Screenshot 2026-12-28 182013" src="https://github.com/user-attachments/assets/a3af168d-c5ec-45f9-b085-4703e81ade33" />

