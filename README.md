# Worldwide earthquakes 2015-2024 – KDD analysis

Final project – Programming for Data Science (ESILV A4)

Repository: https://github.com/Enzo-Sierra-Guisset/earthquakes-kdd

**Team**
- Enzo SIERRA-GUISSET (team head)
- FirstName FAMILYNAME
- FirstName FAMILYNAME

## Dataset
- **USGS Earthquake Catalog** – every earthquake of magnitude ≥ 4.5 from 2015-01-01 to 2024-12-31 (73 031 rows, 22 columns).
  Downloaded with the USGS API, one request per year (the API allows 20 000 events max per request):
  `https://earthquake.usgs.gov/fdsnws/event/1/query?format=csv&starttime=2015-01-01&endtime=2016-01-01&minmagnitude=4.5`
- **External dataset** – tectonic plate boundaries PB2002 (Bird, 2003), from https://github.com/fraxen/tectonicplates

Dimensions: temporal (`time`), spatial (`latitude`, `longitude`, `depth`, `place`), analytical (`mag`, `magType`, ...).

## Queries
| # | Type | Technique | Main result |
|---|------|-----------|-------------|
| 1 | Grouping | groupby region: count, max magnitude, mean depth | top 10 regions = 52 % of earthquakes |
| 2 | Frequent patterns | Apriori + association rules | Fiji → deep (confidence 79 %, lift 16) |
| 3 | Temporal | monthly series, Naive vs Holt-Winters vs ARIMA vs Prophet (test = 2024) | ARIMA best, MAE 110 earthquakes/month |
| 4 | Spatial | DBSCAN (haversine, eps 150 km) compared with OPTICS + distance to plate boundaries | 39 hotspots, 68 % < 100 km from a boundary |

## Files
```
SierraGuisset_notebook.ipynb    notebook (all functions + main block)
SierraGuisset_dashboard.html    static export of the dashboard (evidence it works)
SierraGuisset_slides.pdf        presentation slides
data/                           earthquakes_2015_2024.csv, plate_boundaries.json
results/                        figures of the 4 queries + dashboard screenshot
slides_src/                     HTML sources of the slides
```

## How to run
```
pip install -r requirements.txt
jupyter notebook SierraGuisset_notebook.ipynb
```
Run all cells. To open the interactive Dash dashboard, set `RUN_DASHBOARD = True` in the main block and go to http://127.0.0.1:8050.
