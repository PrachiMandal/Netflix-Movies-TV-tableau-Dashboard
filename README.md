# Netflix Catalog Tableau Dashboard

An interactive Tableau dashboard (`1400×1000` px fixed layout, plus a `2200` px phone layout) analyzing `6,234` Netflix catalog records across `12` fields and `11` worksheets.

![Netflix Catalog Tableau Dashboard](NETFLIX_Dashboard.png)

## Dataset & Workbook Metrics

- **Records & Uniqueness**: `6,234` rows (`6,015` approx. unique titles, `2,119` directors, `4,511` cast values, `328` country strings, `373` `listed_in` combinations, `202` durations, and `65` release years)
- **Content Split**: `4,265` Movies (`68.42%`) vs. `1,969` TV Shows (`31.58%`)
- **Structure**: `1` dashboard (`Netflix`), `11` worksheets (`6` title/metadata lookups + `5` analytical views), and `1` color legend (`2` types)
- **Map Scale**: Choropleth range from `1` to `2,032` titles per country
- **Timeline Scope**: Area chart filtered across `13` addition years (`2008–2020`)[cite: 1, 2]

## Dashboard Panels & Key Numbers

- **Header & Title Inspector**: Dropdown filters for `Type` and `Title` (current view: `Movie` / `3 Deewarein`) driving `Rating`, `Release year`, `Duration`, `Date added`, `Genre`, and `Description`
- **Total Movies & TV Shows by Country**: Dark-styled Mapbox/Tableau choropleth scaled `1–2,032`
- **Ratings**: `14` extract rating groups led by `TV-MA` (`2,027`), `TV-14` (`1,698`), `TV-PG` (`701`), and `R` (`508`), down to `G` (`37`), `Null` (`10`), `UR` (`7`), and `NC-17` (`2`)
- **Movies & TV Shows Distribution**: Proportional circles showing `4,265` (`68.42%`) Movies and `1,969` (`31.58%`) TV Shows
- **Top 10 Genre**: Horizontal bar chart capped at `10` categories, led by `Documentaries` (`299`), `Stand-Up Comedy` (`273`), `Dramas, International Movies` (`248`), `Dramas, Independent Movies,...` (`186`), and `Comedies, Dramas, Internatio...` (`174`)
- **Total Movies & TV Shows by Year**: Stacked/overlaid area trend across `2008–2020` peaking near `2019` (`2K+` Movies, under `1K` TV Shows)[cite: 1, 2]




