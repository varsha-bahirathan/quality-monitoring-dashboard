# quality-monitoring-dashboard
Interactive Power BI dashboard for monitoring defect rates and alerts
# Industrial Quality Monitoring Dashboard

An interactive Power BI dashboard that monitors manufacturing defect rates, alert flags and machine performance across 100,000 production records.

![Dashboard](dashboard.png.png)

## Objective
This project analyses manufacturing defect data, calculates defect percentages, and presents KPIs and charts in an interactive dashboard to support quality monitoring. It is built as a digitalization project: moving raw operational data into a clean, shareable and interactive dashboard.

## Dataset
Intelligent Manufacturing Dataset (Kaggle): 100,000 records, one per minute from 1 Jan to 10 Mar 2024, across 50 machines. Source: https://www.kaggle.com/datasets/ziya07/intelligent-manufacturing-dataset/data

Note: the dataset appears to be simulated, so differences are small. The findings demonstrate the analysis approach and should not be read as real factory results.

## What I did
1. Cleaned the data in Excel: removed empty columns, renamed headers, and checked for blanks and duplicates.
2. Added helper columns: Date, Hour, Shift (Morning 06:00-13:59, Evening 14:00-21:59, Night 22:00-05:59) and Quality Status.
3. Defined an alert rule: a record is flagged "Alert" when its defect rate is above the 75th percentile (about 7.51).
4. Loaded the data into Power BI, set the data types in Power Query and checked the columns.
5. Created DAX measures for the KPIs.
6. Built the dashboard: KPI cards, four charts and four slicers.
7. Wrote the key insights on a separate page.

## KPIs (DAX measures)
| Measure | Definition |
|---|---|
| Avg Defect % | Average of Defect_Rate |
| Alert Records | Count of rows with Quality Status = "Alert" |
| Alert % | Alert Records / total rows (about 25% by design, because of the 75th percentile rule) |
| Avg Maintenance Score | Average of Maintenance_Score |
| Avg Production Speed | Average of Production_Speed |
| Avg Error Rate | Average of Error_Rate |

## Dashboard contents
- **KPI cards:** the six measures above
- **Top 10 Machines by Avg Defect %** (bar chart)
- **Avg Defect % over Time** (line chart, daily)
- **Alerts by Shift** (donut chart)
- **Avg Defect % by Operation Mode** (column chart)
- **Slicers:** Month, Shift, Operation_Mode, Efficiency_Status

All visuals respond to the slicers.

## Key insights
1. Defect rate is stable at about 5.0% across the whole period.
2. No machine stands out: the gap between the best and worst machine is only 0.33 percentage points.
3. Efficiency status separates production speed and error rate clearly (about 451, 334 and 255 units/hr for High, Medium and Low), but not defect rate.
4. About 78% of records are Low efficiency, 19% Medium and 3% High.
5. Alerts are spread evenly across shifts and operation modes.
6. Defect rate does not move with any sensor reading (correlations are essentially zero).

![Insights](insights.png.png)

## Challenges and what I learned
- Fixed data preparation problems: empty columns in the CSV, column names that needed renaming, and a timestamp that had to be converted to the right data type.
- Learned to write DAX measures and to choose between averaging and summing for each KPI.
- Learned how slicers and cross-filtering make a dashboard interactive, and to test the dashboard with and without filters.

## Repository contents
```
Quality_Monitoring.pbix                    # Power BI report
Quality_Data.xlsx                          # Cleaned dataset
dashboard.png, insights.png                # Dashboard and insights screenshots
Quality_Monitoring_Dashboard_Final.pdf     # PDF export of both pages
```

## How to open
Download `Quality_Monitoring.pbix` and open it in Power BI Windows Desktop. The PDF shows both pages without needing Power BI.

## Tools
Excel, Power Query, DAX, Power BI Desktop

## Future steps
- Test the same workflow on real plant data
- Connect to a live data source with scheduled refresh

## Author
Varsha | www.linkedin.com/in/varsha-bahirathan-work
