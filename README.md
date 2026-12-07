# Zomato Restaurant Analysis (Power BI)

An interactive two-page Power BI report that explores 9,551 Zomato restaurants across 15 countries and 6 continents: where they are, how they are rated, what they cost, and what cuisines they serve. Both pages have a desktop and a mobile layout.

![Global Analysis page](screenshots/desktop/global_analysis.png)

## Headline numbers

| Metric | Value |
|---|---|
| Restaurants | 9,551 |
| Average rating | 2.67 |
| Average cost for two | 1,199.21 (local currency, see [Limitations](#limitations)) |

## Report pages

### 1. Global Analysis
- **KPI cards:** Restaurant Count, Average Rating, Average Cost.
- **Map:** Azure Map using a Continent → Country → City hierarchy. Bubble size shows restaurant count.
- **Infographic Designer chart:** a custom column chart that uses a cup image as the column mark. It shows average rating by restaurant name. The map cross-filters it, so selecting a region or city shows the top 5 restaurants by average cost there.

### 2. Restaurant Analysis
![Restaurant Analysis page](screenshots/desktop/restaurant_analysis.png)

- **Slicers:** Rating Color, Country, City, Has Online Delivery, Has Table Booking.
- **Treemap:** restaurant names sized by cuisine count.
- **Gauges:** Average Cost for Two and Average Rating for the selection.
- **Detail cards:** address and available cuisines for the selected restaurant.
- Interactions are enabled so the slicers and the treemap filter every other visual on the page.

### Mobile layouts

| Global Analysis | | Restaurant Analysis | | | |
|---|---|---|---|---|---|
| <img src="screenshots/mobile/global_analysis_1.png" width="130"> | <img src="screenshots/mobile/global_analysis_2.png" width="130"> | <img src="screenshots/mobile/restaurant_analysis_1.png" width="130"> | <img src="screenshots/mobile/restaurant_analysis_2.png" width="130"> | <img src="screenshots/mobile/restaurant_analysis_3.png" width="130"> | <img src="screenshots/mobile/restaurant_analysis_4.png" width="130"> |

## Data preparation (Power Query)

1. Imported eight Excel sources: Africa, Asia, Europe, NAM, SAM, Oceania, a Fact Table and Country-Code.
2. Appended the six continent files into a single table.
3. Split the combined Restaurant Name / Address column into two columns.
4. Cleaned city names:
   - removed the word "City" wherever it appeared;
   - fixed encoding errors (e.g. "Sí£o Paulo" → "São Paulo", "ÛÁstanbul" → "Istanbul");
   - collapsed "Cedar Rapids/Iowa City" to "Cedar Rapids".
5. Dropped unused columns such as Locality and Locality Verbose.
6. Removed nulls and duplicates from the Country-Code table.
7. Added a **Continent** column to the Country-Code table using this mapping:

   | Continent | Countries |
   |---|---|
   | Africa | South Africa |
   | Asia | Philippines, Singapore, UAE, India, Indonesia, Qatar, Sri Lanka, Turkey |
   | Europe | United Kingdom |
   | North America | United States, Canada |
   | Oceania | Australia, New Zealand |
   | South America | Brazil |

## Data model and measures

Tables used by the report: `Zomato Global` (fact), `Country Master` (country and continent lookup) and `KPIs` (measures).

Measures: **Restaurant Count**, **Average Rating**, **Average Cost**, **Cuisine Count**.

### Rating Color logic

| Aggregate rating | Rating Color |
|---|---|
| Above 4.5 | Dark Green |
| 4.0 to 4.4 | Green |
| 3.5 to 3.9 | Yellow |
| 2.5 to 3.4 | Orange |
| 1.8 to 2.4 | Red |
| 0 to 1.7 | White |

## Repository structure

```
zomato-restaurant-analysis/
├── report/
│   └── Zomato_Restaurant_Analysis.pbix     # Power BI report (data is embedded)
├── docs/
│   ├── Zomato_Restaurant_Analysis_Writeup.pdf
│   └── Zomato_Restaurant_Analysis_Writeup.docx
├── screenshots/
│   ├── desktop/                            # Global Analysis, Restaurant Analysis
│   └── mobile/                             # Phone layouts for both pages
├── .gitattributes
├── .gitignore
└── README.md
```

## How to open the report

1. Install [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (Windows).
2. Open `report/Zomato_Restaurant_Analysis.pbix`. The data is stored inside the file, so no source setup is needed.
3. The Global Analysis page uses the **Infographic Designer** custom visual (v1.9.7), which is bundled in the file. If it shows as unavailable, install it from AppSource.
4. The map uses Azure Maps. Enable it under *File → Options → Global → Security → Map and filled map visuals* if the map is blank.

## Tools

Power BI Desktop, Power Query (M), DAX, Azure Maps, Infographic Designer custom visual.

## Limitations

- **Average cost for two is not currency-normalised.** Restaurants are priced in their local currency (INR, USD, BRL, and so on), so the 1,199.21 figure and the cost gauge are best read within a single country or city.
- The overall average rating (2.67) is a simple average across all restaurants and has not been weighted by vote count.
- The original Excel source files are not included in this repo; the cleaned data lives inside the `.pbix`.

## Author

Melanie Paes · [LinkedIn](https://www.linkedin.com/in/melanie-paes-74278b6) · Jersey City, NJ
