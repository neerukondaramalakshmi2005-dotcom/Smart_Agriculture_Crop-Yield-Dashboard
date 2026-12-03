# 🌾 Smart Agriculture Dashboard

> A Power BI dashboard for exploring crop recommendations through soil nutrients and climate conditions.

![Power BI](https://img.shields.io/badge/Power%20BI-Dashboard-F2C811?logo=powerbi&logoColor=black)
![Dataset](https://img.shields.io/badge/Records-2%2C200-2E7D32)
![Crop classes](https://img.shields.io/badge/Crop%20classes-22-4CAF50)

🔗 **GitHub repository:** [Smart Agriculture Crop-Yield Dashboard](https://github.com/neerukondaramalakshmi2005-dotcom/Smart_Agriculture_Crop-Yield-Dashboard)

## 🧭 Project Overview

This project brings together an interactive Power BI report, its crop recommendation dataset, and a slide deck reviewing the report design and findings.

| File | Description |
| --- | --- |
| [`smart_Agriculture DashBoard.pbit`](smart_Agriculture%20DashBoard.pbit) | Power BI report template |
| [`Crop_recommendation.csv`](Crop_recommendation.csv) | Source dataset used by the report |
| [`Smart_Agriculture_Dashboard_Review.pptx`](Smart_Agriculture_Dashboard_Review.pptx) | Dashboard review, findings, and improvement suggestions |

## 🗺️ Dashboard Pages

```mermaid
flowchart LR
    A[🌿 Overview] --> B[🌦️ Weather Analysis]
    B --> C[🧪 Crop Recommender]
    D[Crop slicer] -. filters .-> A
    D -. filters .-> B
    D -. filters .-> C
```

| Page | What it shows | Suggested visual types |
| --- | --- | --- |
| 🌿 **Overview** | Total records, average conditions, and crop-wise nutrient comparisons | KPI cards, clustered columns, donut chart, crop slicer |
| 🌦️ **Weather Analysis** | Rainfall, humidity, temperature, and crop comparisons | Column chart, scatter chart, crop slicer |
| 🧪 **Crop Recommender** | Crop conditions, nutrient information, and summary findings | Cards, crop comparison table, written insights |

## 📈 Key Findings

Averages calculated from the included CSV show:

- 🟤 **Highest average nitrogen:** cotton — **117.77**
- 🟣 **Highest average phosphorus:** apple — **134.22**
- 🟠 **Highest average potassium:** grapes — **200.11**
- 🌧️ **Highest average rainfall:** rice — **236.18**
- ☀️ **Lowest average rainfall:** muskmelon — **24.69**
- 💧 **Highest average humidity:** coconut — **94.84**
- 🌡️ **Highest average temperature:** papaya — **33.72**

Values are dataset averages rounded to two decimal places. They describe this dataset and should not be read as universal agricultural prescriptions.

## 🖼️ Dashboard Previews

### Crop and soil overview
![Crop and soil overview](Dashboard_Overview.png)

### Weather and growing conditions
![Weather and growing conditions](Dashboard_Weather.png)

### Nutrient profile by crop
![Nutrient profile by crop](Dashboard_Nutrients.png)

## 🧾 Dataset Fields

The CSV contains **2,200 records** across **22 crop labels**, with **100 records per crop**.

| Field | Description |
| --- | --- |
| `N` | Nitrogen value |
| `P` | Phosphorus value |
| `K` | Potassium value |
| `temperature` | Temperature value |
| `humidity` | Humidity value |
| `ph` | Soil pH value |
| `rainfall` | Rainfall value |
| `label` | Recommended crop name |

> **Note:** The dataset does not document the units or rainfall aggregation period for every field. Confirm the original dataset documentation before interpreting the values as fertilizer application rates or annual rainfall.

## ▶️ Run the Dashboard

1. Download or clone this repository.
2. Open `smart_Agriculture DashBoard.pbit` in **Power BI Desktop**.
3. If prompted, select `Crop_recommendation.csv` as the data source.
4. If Power BI cannot find the CSV, update the source path in Power Query and refresh the report.
5. Save a `.pbix` copy to keep your changes.

## 🧰 Technology Stack

- Microsoft Power BI Desktop
- Power BI template (`.pbit`)
- CSV crop recommendation dataset

## ✅ Review Highlights

The review presentation documents the report layout and recommends improving comparison visuals, replacing static helper tables with refreshable calculations, checking the temperature measure, and making the data source path portable before sharing.





