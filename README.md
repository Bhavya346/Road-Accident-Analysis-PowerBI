# Road Accident Analysis | Power BI Dashboard

An interactive Power BI dashboard designed to explore road-accident casualties through key performance indicators, vehicle categories, monthly trends, road types, location, and light conditions.

## Dashboard preview

![Road Accident Analysis dashboard](assets/dashboard-preview.png)

## Project files

- `dashboard/Road_Accident_Analysis.pbix` — Power BI Desktop report.
- `dashboard/Road_Accident_Analysis_Report.pdf` — exported dashboard preview.
- `assets/dashboard-preview.png` — image preview for quick viewing.

## Dashboard highlights

The dashboard presents the following figures and comparisons from the report:

- **Total current-year casualties:** 195.7K (**11.9% decrease**).
- **Total current-year accidents:** 144.4K (**11.7% decrease**).
- **Fatal casualties:** 2.9K (**33.3% decrease**).
- **Serious casualties:** 27.0K (**16.2% decrease**).
- **Slight casualties:** 165.8K (**10.6% decrease**).
- **Vehicle category:** Cars account for 155,804 casualties, followed by bikes (15,610) and vans (15,905).
- **Road type:** Single carriageways show the largest count in the displayed breakdown (about 145K).
- **Urban/rural split:** 61.95% urban and 38.05% rural.
- **Light conditions:** 73.84% day and 26.16% dark.

These are dashboard-reported values; percentage changes are shown as displayed in the report. The report's source dataset, data dictionary, and refresh period are not included in the supplied files.

## Dashboard features

- KPI cards for total casualties, accidents, and casualty severity.
- Monthly comparison of current-year and previous-year casualties.
- Casualties by vehicle type.
- Casualties by road type.
- Urban versus rural casualty distribution.
- Casualties by light conditions.
- Geographic distribution map.
- Slicers for road surface and weather conditions.

## Tools

- Microsoft Power BI Desktop
- Power Query / data preparation
- Data modelling and DAX measures
- Interactive charts, cards, slicers, and map visual

> The tools above describe the dashboard workflow and report features. The supplied files do not include a separate source-data file or a written data-preparation script.

## How to open

1. Download `dashboard/Road_Accident_Analysis.pbix`.
2. Open it in **Power BI Desktop**.
3. If Power BI prompts for a data source or credentials, reconnect the original source as required.
4. Use the road-surface and weather-condition slicers to explore the report.

## Suggested next improvements

- Add the original dataset and a data dictionary, if redistribution is permitted.
- Document the DAX measures and Power Query steps.
- Add a methodology section explaining the reporting period and year-over-year calculations.
- Validate the geographic and category-level figures against the source dataset.

## Note

This repository contains the Power BI report and its PDF export supplied for this project. It does not claim to provide the original dataset or independently validate the dashboard's figures.
