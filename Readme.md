# Kathmandu Air Quality Index (AQI) Analysis & Dashboard

## Project Overview

This project analyzes air quality data from Kathmandu (2023–2024) using Apache Spark and machine learning techniques. The analysis includes:

- Exploratory Data Analysis (EDA)
- Data preprocessing and feature engineering
- AQI calculation and categorization
- Random Forest Classification
- Linear Regression for AQI prediction
- K-Means Clustering
- Statistical analysis (correlation, skewness, kurtosis)
- Tableau dashboards for interactive visualization

The repository contains both the analytical workflow (Jupyter Notebook) and the visualization layer (Tableau Workbook).

---

## Repository Structure

```
.
├── Kathmandu_AQI_Analysis.ipynb       # PySpark analysis notebook
├── STW7082CEM_AQI_Dashboards.twb      # Tableau dashboard workbook
├── output/                            # Generated CSV files (created after notebook execution)
└── README.md
```

---

## Requirements

### Python Environment

Install the following packages:

```bash
pip install pyspark pandas numpy matplotlib seaborn scikit-learn
```

### Software

- Jupyter Lab or Jupyter Notebook
- Tableau Desktop (recommended version 2023.x or later)

---

# Running the Jupyter Notebook

## Step 1: Launch Jupyter Lab

```bash
jupyter lab
```

Open:

```text
Kathmandu_AQI_Analysis.ipynb
```

## Step 2: Prepare the Dataset

Place the AQI dataset in the same directory as the notebook.

The notebook expects:

```text
kathmandu_full_raw_2023_2024.csv
```

If your dataset has a different name, update the following line in the notebook:

```python
FILE_PATH = "kathmandu_full_raw_2023_2024.csv"
```

## Step 3: Run All Cells

Execute all notebook cells sequentially.

The notebook performs:

1. Data loading and schema inspection
2. Exploratory Data Analysis
3. Missing value assessment
4. Feature engineering
5. AQI calculation
6. Statistical analysis
7. Random Forest Classification
8. Hyperparameter tuning with CrossValidator
9. Linear Regression modelling
10. K-Means clustering
11. Exporting Tableau-ready CSV files

## Step 4: Generated Outputs

After execution, an `output/` folder is created containing Tableau-ready CSV files such as:

- Enriched AQI dataset
- Hourly pollutant averages
- Monthly pollutant averages
- Correlation matrix
- Model evaluation results
- Cluster analysis outputs

These files are used as data sources for the Tableau dashboard.

---

# Opening the Tableau Dashboard

## Step 1: Open Tableau Workbook

Launch Tableau Desktop and open:

```text
STW7082CEM_AQI_Dashboards.twb
```

## Step 2: Reconnect Data Sources

If Tableau cannot locate the CSV files:

1. Go to **Data → Edit Data Source**
2. Locate the required CSV files inside the generated:

```text
output/
```

folder.

3. Update all broken file paths.

## Step 3: Refresh Data

After reconnecting:

```text
Data → Refresh
```

The dashboards will update automatically.

---

# Tableau Dashboard Contents

The workbook contains visualizations for:

- AQI trends over time
- Monthly pollution analysis
- Hourly pollution patterns
- Correlation analysis
- Random Forest model performance
- AQI category distribution
- K-Means cluster analysis
- Environmental factor relationships

---

# Workflow

```text
Raw AQI Dataset
        │
        ▼
PySpark Data Processing
        │
        ▼
Machine Learning Models
        │
        ▼
CSV Export
        │
        ▼
Tableau Dashboard
```

