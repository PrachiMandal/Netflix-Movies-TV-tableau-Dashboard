# Netflix Catalog Tableau Dashboard

An interactive Tableau dashboard exploring the Netflix catalog across content type, geography, maturity ratings, genres, and year-over-year additions, using a dark Netflix-inspired layout.

![Netflix Catalog Tableau Dashboard](NETFLIX Dashboard.png)

## Dashboard Overview

Based on the current workbook view (`Type = Movie`, `Title = 3 Deewarein`), the dashboard combines header filters and title metadata with five visual panels:

- **Header & Title Inspector**: Filter controls for `Type` and `Title`, plus dynamic fields for `Rating`, `Release year`, `Duration`, `Date added`, `Genre`, and `Description`.
- **Total Movies & TV Shows by Country**: Choropleth map highlighting catalog volume by country (peaking up to 2,032+ in the map scale).
- **Ratings**: Vertical bar chart comparing counts across maturity ratings, led by `TV-MA` (2,027), `TV-14` (1,698), `TV-PG` (701), and `R` (508), with minor/null categories such as `Null` (10), `UR` (7), and `NC-17` (2).
- **Movies & TV Shows Distribution**: Proportional bubble view showing `Movie` at 4,265 titles (68.42%) and `TV Show` at 1,969 titles (31.58%).
- **Top 10 Genre**: Horizontal bar chart ranking leading categories, including `Documentaries` (299), `Stand-Up Comedy` (273), `Dramas, International Movies` (248), `Dramas, Independent Movies,...` (186), and `Comedies, Dramas, Internatio...` (174).
- **Total Movies & TV Shows by Year**: Area trend by `Year of Date Added` showing growth accelerating after 2015 and peaking around 2019 before the edge of the dataset.

## Key Takeaways

- **Catalog Mix**: Movies make up just over two-thirds of the tracked split (68.42% vs. 31.58% TV Shows).
- **Audience Targeting**: Mature and teen-oriented ratings (`TV-MA` and `TV-14`) account for the bulk of the rating distribution.
- **Format & Genre Concentration**: Non-fiction and stand-up formats (`Documentaries`, `Stand-Up Comedy`) sit at the top of the genre ranking alongside international dramas.
- **Growth Window**: Additions rise sharply in the late 2010s, with the steepest visible surge occurring between 2016 and 2019.

## Repository Structure

```text
netflix-catalog-tableau-dashboard/
├── README.md
├── data/
│   └── netflix_titles.csv          # Source dataset (add if permitted by license)
├── tableau/
│   └── netflix_dashboard.twbx      # Packaged Tableau workbook
└── images/
    └── dashboard_overview.png      # Exported dashboard screenshot
