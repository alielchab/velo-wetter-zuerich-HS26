
# Bicycle Traffic and Weather in Zurich (2023–2025)

## Data Analytics Project

**Institution:** ZHAW  
**Project Team:** Ali El Chab and Sven Dietiker  
**Project Period:** 2023–2025  
**Course:** Data Analytics

---

## 1. Project Overview

This project investigates the relationship between
weather conditions and bicycle traffic in Zurich,
Switzerland, between January 2023 and December 2025.

The analysis combines bicycle traffic measurements
from the City of Zurich with historical weather data
from Open-Meteo.

The project covers data collection, data preparation,
exploratory data analysis, statistical testing,
machine learning, and data visualization.

## 2. Research Question

**How are weather conditions associated with bicycle
traffic patterns in Zurich between 2023 and 2025?**

The project also investigates two related questions:

- Can weather information improve the prediction of
  hourly bicycle traffic?
- Can typical combinations of weather conditions and
  bicycle traffic be identified using clustering?

## 3. Data Sources

### Bicycle Traffic Data

**Provider:** City of Zurich Open Data

**Dataset:** Automatic Pedestrian and Bicycle Counts

**Period:** 2023–2025

**Source:**
https://data.stadt-zuerich.ch/dataset/ted_taz_verkehrszaehlungen_werte_fussgaenger_velo

The bicycle traffic dataset contains measurements
from automatic counting stations in Zurich.

The original yearly CSV files are stored in:

- `data/raw/velo_2023.csv`
- `data/raw/velo_2024.csv`
- `data/raw/velo_2025.csv`

### Weather Data

**Provider:** Open-Meteo

**API:** Historical Weather API

**Model:** ERA5

**Location:** Zurich, Switzerland

**Period:** 2023–2025

**Source:**
https://open-meteo.com/en/docs/historical-weather-api

Five hourly weather variables are collected:

- Air temperature
- Precipitation
- Relative humidity
- Wind speed
- Cloud cover

The original dataset is stored in:

`data/raw/weather_zurich_hourly_2023_2025.csv`

Weather data is collected in UTC and aligned with
local bicycle traffic timestamps during integration.

## 4. Project Structure

```text
velo-wetter-zuerich-HS26/
|
|-- data/
|   |-- raw/
|   |-- processed/
|
|-- notebooks/
|   |-- A/
|   |-- S/
|   |
|   |-- 01_data_collection.ipynb
|   |-- 02_data_preparation.ipynb
|   |-- 03_eda.ipynb
|   |-- 04_statistical_analysis.ipynb
|   |-- 05_machine_learning.ipynb
|
|-- reports/
|   |-- figures/
|       |-- 05_eda/
|       |-- 06_regression/
|       |-- 08_advanced_analysis/
|       |-- 05_machine_learning/
|
|-- README.md
|-- requirements.txt
|-- .gitignore
```

The `A` and `S` folders contain individual development
notebooks created during the group project.

The five numbered notebooks in the main `notebooks`
directory form the final analytical workflow.

## 5. Final Notebooks

### 01 – Data Collection

**File:** `notebooks/01_data_collection.ipynb`

Documents the collection of bicycle traffic and
historical weather data using public APIs.

### 02 – Data Preparation

**File:** `notebooks/02_data_preparation.ipynb`

Covers data cleaning, timestamp alignment,
hourly aggregation, and data integration.

This notebook is being finalized.

### 03 – Exploratory Data Analysis

**File:** `notebooks/03_eda.ipynb`

Explores bicycle traffic and weather patterns
using descriptive statistics and visualizations.

This notebook is being finalized.

### 04 – Statistical Analysis

**File:** `notebooks/04_statistical_analysis.ipynb`

Investigates relationships between weather
conditions and bicycle traffic using:

- Pearson correlation
- Spearman correlation
- Multiple linear regression
- HAC-robust standard errors
- Holm multiple-testing correction

### 05 – Machine Learning

**File:** `notebooks/05_machine_learning.ipynb`

Applies supervised and unsupervised methods:

- Baseline Linear Regression
- Weather Linear Regression
- Extended Linear Regression
- Model evaluation and error analysis
- K-Means clustering

## 6. Technical Environment

The project was developed using:

- Python
- Jupyter Notebooks
- pandas and NumPy
- Matplotlib
- SciPy and statsmodels
- scikit-learn
- requests
- Git and GitHub

Required Python packages are listed in:

`requirements.txt`

## 7. Installation

### Step 1 – Clone the Repository

Clone the GitHub repository and open the
project directory.

### Step 2 – Create a Virtual Environment

On Windows:

```powershell
python -m venv .venv
```

### Step 3 – Install Dependencies

```powershell
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```

### Step 4 – Check Dependencies

```powershell
.\.venv\Scripts\python.exe -m pip check
```

### Step 5 – Open Jupyter Notebooks

Open the project in Visual Studio Code.

Select the Python interpreter from `.venv`
as the Jupyter kernel.

## 8. Running the Analysis

The intended order of execution is:

1. `01_data_collection.ipynb`
2. `02_data_preparation.ipynb`
3. `03_eda.ipynb`
4. `04_statistical_analysis.ipynb`
5. `05_machine_learning.ipynb`

The statistical and machine learning notebooks
use the integrated dataset:

`data/processed/velo_weather_2023_2025.csv`

The processed dataset must be available before
executing these notebooks.

Notebooks can be executed in VS Code using
"Restart Kernel and Run All Cells".

The data preparation and EDA notebooks are
still being finalized.

## 9. Key Findings

### Statistical Analysis

The statistical analysis used 1,096 daily
observations from 2023 to 2025.

Temperature, precipitation, relative humidity,
and wind speed showed statistically significant
conditional associations with bicycle traffic
after applying temporal controls, HAC-robust
standard errors, and Holm correction.

Cloud cover was not statistically significant
in the adjusted regression model.

### Machine Learning

Three regression models were evaluated
using a chronological train-test split.

**Training:** 2023–2024

**Test:** 2025

The Weather Regression model achieved the
best overall predictive performance:

- R²: 0.5745
- MAE: 35.518
- RMSE: 52.949

Including weather features improved predictive
performance compared with the baseline model.

### K-Means Clustering

K-Means clustering identified two broadly
interpretable groups of daily observations.

**Cluster 0:** Cooler and wetter days with
relatively lower bicycle traffic.

**Cluster 1:** Warmer and drier days with
relatively higher bicycle traffic.

The silhouette score of 0.2649 indicates
limited separation between the clusters.

## 10. Limitations

The project uses observational data.

Statistical associations and prediction results
do not establish causal effects.

The regression model may produce negative
predictions and underestimate high traffic volumes.

The 2025 evaluation period was also examined
during earlier model development and should
not be interpreted as a completely untouched
test dataset.

The clustering results depend on the selected
features, scaling method, and number of clusters.

Additional factors such as holidays, daylight,
special events, and infrastructure changes
may influence bicycle traffic.

## 11. Reproducibility

The project preserves the original raw datasets
and documents the data collection and analytical
procedures in Jupyter Notebooks.

Fixed random states are used for relevant
machine learning procedures.

The integrated processed dataset is used
consistently across the statistical and
machine learning analyses.

The original development notebooks are retained
as supporting documentation.

## 12. Project Team

**Ali El Chab**

Bicycle traffic data collection, cleaning,
data integration, database implementation,
and geographical analysis.

**Sven Dietiker**

Weather data collection and cleaning,
exploratory data analysis, statistical analysis,
machine learning, and final notebook consolidation.

Both team members contribute to project reviews,
documentation, interpretation, and the final
presentation.

## 13. Conclusion

The project demonstrates that weather information
is relevant for understanding and predicting
bicycle traffic patterns in Zurich.

Combining public data sources, statistical methods,
and machine learning provides complementary
insights into the relationship between weather
conditions and urban bicycle traffic.

The results remain observational and should
be interpreted within the methodological
limitations of the project.
