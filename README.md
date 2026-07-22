# IMDb Top 250 Movies — Tableau Analysis

An analysis of the IMDb Top 250 Movies dataset (1921–2022), exploring what drives a film's place among the highest-rated movies of all time: genre, era, financial performance, and the people behind the films.

| | |
|---|---|
| **Project site** | [amandalucymens.github.io/IMDb-Top250-Movies-Tableau-Analysis](https://amandalucymens.github.io/IMDb-Top250-Movies-Tableau-Analysis/) |
| **Live workbook** | [View on Tableau Public](https://public.tableau.com/app/profile/amanda.mensah6308/viz/IMDbTop250MoviesAnalysis/) |
| **Tools** | Tableau (calculated fields, sets, groups, dashboard actions, story points) |
| **Data** | IMDb Top 250 Movies dataset (Kaggle) — included as `IMDB Top 250 Movies.csv` |

---

## What This Project Covers

- Which genres are rated highest, and by which audience segments
- Whether bigger budgets translate into bigger box office returns
- How Top 250 films are distributed across eras
- Which directors, actors, and writers show up most consistently among the best-reviewed films

## Dashboards

### Top 250 at a Glance

Genre ratings, a 5-year moving average of release timing, a rating-distribution histogram, and a budget vs. box office scatterplot — tied together with shared filters and filter actions.

![Top 250 at a Glance](screenshots/top250-at-a-glance.png)

### People Behind the Movies

A director bubble chart, a lead-actor scatterplot, and a writer treemap, with shared filters across all three.

![People Behind the Movies](screenshots/people-behind-the-movies.png)

## Key Calculated Fields

- **Certificate Audience Group** — collapses raw certificate values into Family, Teen, Adult, and Other/Unrated buckets
- **Movies (5-year moving avg)** — `WINDOW_AVG(COUNT([Movie ID]), -2, 2)`, smoothing a noisy annual release count into a clearer trend line
- **Performance Category** — classifies each film as Blockbuster, Profitable, or Underperformed based on box office relative to budget

## Key Findings

- Crime, Action, and Western films rate highest across all audience segments
- Top-rated films cluster in specific eras, notably the 1990s–early 2000s
- High budgets do not guarantee high box office returns
- A small group of directors and actors (Christopher Nolan, Peter Jackson, Elijah Wood, Liam Neeson among them) account for a disproportionate share of Top 250 appearances

## Repository Contents

```
├── index.html                  # Project site (GitHub Pages)
├── PROJECT TOP 250.11.twbx     # Tableau workbook
├── IMDB Top 250 Movies.csv     # Source dataset
├── screenshots/                # Dashboard previews for the README
│   ├── top250-at-a-glance.png
│   └── people-behind-the-movies.png
├── IMDB_Top250_Movies_Tableau_Project_Summary.docx
├── Top 250 Movies Tableau Project Documentation.docx
└── README.md
```

## How to Explore

1. Open the [project site](https://amandalucymens.github.io/IMDb-Top250-Movies-Tableau-Analysis/) for an embedded, interactive view of the workbook.
2. Or open the full viz on [Tableau Public](https://public.tableau.com/app/profile/amanda.mensah6308/viz/IMDbTop250MoviesAnalysis/) and use the tabs to switch dashboards.
3. To rebuild locally, open `PROJECT TOP 250.11.twbx` in Tableau Desktop, or connect a new workbook to `IMDB Top 250 Movies.csv`.

---

*Note: this was originally a group project, submitted here with permission. This repository reflects the parts of the analysis and build I can speak to directly.*
