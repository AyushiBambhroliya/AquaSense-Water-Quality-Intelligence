# AquaSense – Water Quality Intelligence

An exploratory framework for environmental data quality assessment, anomaly detection, and visualization using environmental monitoring datasets from Gujarat, India.

## Project Overview

AquaSense explores how data science and machine learning can help analyze environmental monitoring data and identify unusual patterns.

The project examines four environmental datasets:
- Rainfall data
- River discharge data
- Chemical water quality data
- Physical water quality data

## Dashboard Preview

![AquaSense Dashboard](images/aquasense-dashboard.png)

## Key Features

- Environmental dataset exploration
- Missing data analysis
- Descriptive statistical analysis
- Anomaly detection using Isolation Forest
- Dissolved oxygen imputation experiments
- Interactive data visualizations
- Monitoring station exploration

## Technologies Used

- Python
- Pandas and NumPy
- Scikit-learn
- Streamlit
- Plotly
- Matplotlib
- Folium

## Research Focus

The project investigates:
- Data availability and quality
- Missing environmental observations
- Unusual patterns in monitoring measurements
- Exploratory anomaly detection
- Data visualization for environmental analysis

Anomaly flags are intended for further investigation and do not independently establish pollution or water safety.

## Project Structure

```text
AquaSense-Water-Quality-Intelligence/
│
├── app.py
├── Data/
├── notebooks/
├── images/
│   └── aquasense-dashboard.png
├── README.md
└── requirements.txt
```

*The structure above describes the intended organization; actual folders and files may differ.*

## Running the Dashboard

```bash
pip install -r requirements.txt
streamlit run app.py
```

## Research Project

**Project Name:** AquaSense – Water Quality Intelligence

**Domain:** Data Science, Machine Learning, Environmental Data Analysis








**Location:** Gujarat, India

**Research Purpose:** Exploring environmental data quality and identifying unusual patterns in monitoring datasets.

---

Developed as an independent research project by Ayushi Bambharoliya.
