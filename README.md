
# Software Release Performance Dashboard

## Project Overview

This project is an interactive Power BI dashboard designed to analyse software release performance, delivery efficiency, automation, and production incidents.

The dashboard provides insights into release trends, delayed releases, automation performance, and incident resolution to help monitor software delivery and operational performance.

## Dashboard Pages

### 1. Release Performance
- Total release performance analysis.
- On-time releases compared with the target.
- Delayed release analysis.
- Average release delay.
- Release trends and performance breakdowns.

### 2. Automation & Operations
- Automation rate analysis.
- Release and operational performance.
- Performance breakdowns across different dimensions.

### 3. Production Incident Performance
- Production incident analysis.
- Average incident resolution time.
- Incident resolution performance compared with benchmarks.
- Operational reliability analysis.

## Key Features

- Interactive Power BI visualisations.
- Dynamic filters and slicers.
- Release performance tracking.
- Benchmark and target comparisons.
- DAX-based calculations and measures.
- Date, team, product, module, and release-type analysis.

## Data Model

The project uses the following tables:

| Table Name | Description |
|---|---|
| FactReleasePerformance | Main fact table for release and incident performance |
| DimDate | Date and calendar information |
| DimRelease | Release-related information |
| DimTeam | Team-related information |
| DimProduct | Product and module information |
| Benchmarks | Performance targets and benchmark values |
| ReleaseItems | Release item details |
| DowntimeCost | Downtime cost information |

## Tools & Technologies

- Microsoft Power BI Desktop
- DAX (Data Analysis Expressions)
- Data Modelling
- Data Visualisation
- Business Intelligence

## Project Structure

```text
Software-Release-Analysis/
│
├── software.pbix
└── README.md
```

## How to Use

1. Clone or download this repository.
2. Open `software.pbix` using Microsoft Power BI Desktop.
3. Explore the different dashboard pages.
4. Use the available filters and slicers to analyse performance across different dimensions.

**Note:** Data refresh may require access to the original data sources and appropriate credentials.

## Project Objective

The objective of this project is to demonstrate the use of Power BI for analysing software release performance, monitoring operational metrics, and presenting business insights through interactive dashboards.

---

**Tools:** Power BI | DAX | Data Modelling | Data Visualisation
