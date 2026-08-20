# Sales Performance & Target Achievement Dashboard

## Project Overview

This project is an interactive sales performance dashboard built in Microsoft Excel to analyze the performance of sales executives across different regions.

The dashboard uses daily sales data to calculate total sales, target achievement, and the gap between actual performance and the assigned target. Interactive regional controls and multiple dashboard views make it easier to compare sales executives and identify performance differences.

The project was created as a practical exercise in turning raw business data into a reporting dashboard that can be used for performance monitoring.

---

## Business Objective

The main objective of the dashboard is to give sales management a quick view of executive-level and regional performance.

The analysis focuses on:

- Sales performance by sales executive
- Regional sales performance
- Target achievement
- Performance gap against assigned targets
- Comparison of high- and low-performing executives
- Interactive regional analysis

Instead of reviewing individual daily sales records manually, the dashboard brings the main performance measures together in one place.

---

## Key Business Questions

The dashboard is designed to answer questions such as:

- Which sales executives are generating the highest sales?
- Which executives are closest to their assigned targets?
- Which executives have the largest gap from their targets?
- How does sales performance vary across regions?
- Which executives have the highest Target Hit %?
- How does actual sales compare with the overall assigned target?
- How can regional performance be compared quickly?

---

## Dataset & Data Source

The project uses a structured sales-performance dataset containing **141 sales executives** across **8 regions**.

Each record contains:

- Employee Code
- Sales Executive
- Region
- Day 1 Sales
- Day 2 Sales
- Day 3 Sales
- Day 4 Sales
- Day 5 Sales
- Total Sales
- Target
- Target Hit %
- Away From Target %

The assigned target for each sales executive is **500**.

### Regions Covered

- Chennai
- Delhi
- Mumbai
- Nagpur
- Patna
- Pune
- Ranchi
- Surat

The dataset represents a five-day sales period and is used for performance reporting and dashboard analysis.

---

## Dashboard Overview

The dashboard provides an interactive way to explore sales performance across different regions.

### Regional Analysis

Users can select a region using the dashboard controls. The displayed sales executives and performance measures update according to the selected region.

### Sales Performance Analysis

The dashboard includes:

- Total Sales by Sales Executive
- Target Hit % analysis
- Away From Target % analysis
- Executive-level performance comparison
- Regional performance analysis

### Dashboard Views

The workbook contains multiple dashboard views, allowing the same sales data to be examined from different performance perspectives.

### Visualizations

The dashboard uses:

- Horizontal bar charts for sales comparison
- Pie charts for target achievement distribution
- Line charts for Away From Target % comparison

---

## Key Performance Metrics

| Metric | Value |
|---|---:|
| Sales Executives | 141 |
| Regions | 8 |
| Target per Executive | 500 |
| Total Sales | 38,945 |
| Total Target | 70,500 |
| Overall Target Achievement | 55.24% |

---

## Key Insights

- Total recorded sales are **38,945** against a combined target of **70,500**.
- Overall target achievement is approximately **55.24%**.
- **Nagpur** recorded the highest regional sales total in the dataset.
- **Jagdish Chandra** recorded the highest individual sales figure at **389**.
- Jagdish Chandra achieved a **77.8% Target Hit %**.
- The dashboard makes it easier to identify executives performing relatively well and those with larger gaps from their assigned targets.
- Regional filtering allows performance to be compared without manually reviewing the underlying sales records.

---

## Excel Skills Demonstrated

This project demonstrates practical skills in:

- Dashboard Development
- Data Analysis
- Data Visualization
- PivotTables
- PivotCharts
- Interactive Dashboard Controls
- KPI Analysis
- Target Achievement Analysis
- Percentage Calculations
- Performance Comparison
- Business Reporting
- VBA-enabled Excel Workbooks

---

## Technical Implementation

The dashboard follows a straightforward reporting workflow:

```text
Raw Sales Data
      ↓
Data Preparation
      ↓
Calculated Performance Metrics
      ↓
PivotTable / PivotChart Analysis
      ↓
Interactive Dashboard Controls
      ↓
Visual Performance Reporting
```


The main calculated measures used in the dashboard are:

* Total Sales
* Target Hit %
* Away From Target %

These measures are used to compare individual sales executives and present regional performance through tables and charts.
---
## Dashboard Screenshots

### Main Dashboard

![Main Dashboard](./Screenshots/dashboard.png)

### Regional Dashboard View

![Regional Dashboard](./Screenshots/dashboard_mumbai.png)

### Raw Data

![Raw Data](./Screenshots/raw_data.png)

---

## Project Structure

```text
Excel-Sales-Performance-Dashboard/
│
├── Documentation/
│   └── Project_Documentation.pdf
│
├── Excel/
│   └── Sales_Performance_Dashboard.xlsm
│
├── Screenshots/
│   ├── dashboard.png
│   ├── dashboard_mumbai.png
│   └── raw_data.png
│
└── README.md
```

---

## Tools & Technologies

**Microsoft Excel**

Key Excel features used:

`PivotTables` `PivotCharts` `VBA` `Dashboard Controls` `Data Visualization` `KPI Analysis` `Business Reporting`

---

## Project Limitations

The analysis is based on a five-day sales period and a fixed target of 500 per sales executive.

Therefore, the dashboard is intended for short-period performance reporting. It is not designed as a long-term sales forecasting or predictive analytics model.

---

## Portfolio Value

This project demonstrates how Microsoft Excel can be used to move from raw business data to an interactive reporting dashboard.

The project covers data preparation, KPI calculations, performance comparison, regional analysis, dashboard design, and visual reporting in a single workflow.
