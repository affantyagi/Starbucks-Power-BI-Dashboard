# Starbucks Power BI Dashboard

An interactive portfolio project exploring Starbucks beverage nutrition, menu categories and the geographic distribution of stores in the supplied datasets.

## Dashboard preview

![Starbucks dashboard](Assets/dashboard-preview.png)

[Watch the dashboard demonstration](Assets/dashboard-demo.mp4)

## Features

- Four KPI cards: distinct beverages, average sugar, calories and caffeine.
- Beverage-category calorie comparison and category distribution.
- Average caffeine by beverage and Top 5 beverages ranked by average caffeine.
- Beverage category share donut chart.
- ArcGIS map showing geographic store locations.
- Interactive protein range and beverage preparation slicers.
- Custom Starbucks-inspired dashboard theme.

## Datasets

| File | Records | Description |
| --- | ---: | --- |
| [starbucks.csv](Dataset/starbucks.csv) | 242 | Beverage nutrition and preparation variants; 33 distinct beverages across 9 categories. |
| [directory.csv](Dataset/directory.csv) | 25,600 | Store directory records across 73 distinct country codes. |

The datasets are supplied with the project. Their original source, snapshot date and redistribution terms have not been verified. They should not be treated as current Starbucks operational data.

## Dashboard observations

The recorded dashboard displays 33 beverages, average sugar of 33.02 g, average calories of 194.30 kcal and average caffeine of 81 mg. Brewed Coffee is ranked first by displayed average caffeine (294 mg), followed by Caffè Americano (188 mg). These are report outputs, not independently validated calculations; raw CSV averages differ from the report values and should be reconciled before treating them as definitive. The category distribution and category share may use different counting definitions; confirm their aggregations and label them accordingly.

## Tools and skills

Microsoft Power BI Desktop, Power Query, DAX measures, interactive slicers, Top N filtering, data visualization and ArcGIS for Power BI.

## How to open

1. Download the repository and open `Starbucks project.pbix` in Power BI Desktop.
2. If refresh fails, use **Transform data > Data source settings > Change Source** to point the queries to the CSV files in `Dataset/`.
3. Refresh the report and test the protein and beverage preparation slicers. ArcGIS requires internet access and may depend on local settings.
4. Review measures, filters and category-count definitions before relying on the numbers.

## Repository contents

- `Starbucks project.pbix` — editable Power BI report.
- `Dataset/` — source CSV files.
- `Assets/` — dashboard preview, design template and demo recording.

## Disclaimer

Independent educational portfolio project; not affiliated with or endorsed by Starbucks. Brand assets belong to their respective owners. Verify data and image reuse permissions before publishing publicly. No license is asserted over third-party assets.
