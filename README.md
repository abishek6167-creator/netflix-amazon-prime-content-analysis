# Netflix vs Amazon Prime Video: Power BI Dashboard

A Power BI project comparing the content libraries of Netflix and Amazon Prime Video by content type, genre, rating and release year.

## Table of Contents

- [Author Details](#author-details)
- [Objective](#objective)
- [Dataset](#dataset)
- [Dashboard Design](#dashboard-design)
- [Dashboards](#dashboards)
- [Platform Comparison](#platform-comparison)
- [Key Insights](#key-insights)
- [How to Use](#how-to-use)

## Author Details

| Field | Details |
|---|---|
| Student Code | `<your student code>` |
| Name | ABISHEK B |
| Training Organization | `<organization name>` |
| Course | `<course name>` |
| Project Name | Netflix vs Amazon Prime Video Power BI Dashboard |

## Objective

- Compare the content libraries of Netflix and Amazon Prime Video.
- Study content type, genre, rating and release year.

## Dataset

| Table | Rows | Description |
|---|---|---|
| Netflix | 8,809 | Netflix titles |
| Prime Video | 9,668 | Amazon Prime Video titles |
| Combined | 18,477 | All titles, with a `Platform` column |

Fields include title, director, cast, country, date added, rating, duration and genre.

## Dashboard Design

| Page / Visual | Purpose |
|---|---|
| Overview | Navigation buttons to the analysis pages |
| Netflix Analysis, Amazon Prime Analysis | Same layout for easy comparison |
| Donut chart | Movies vs TV Shows |
| Area chart | Titles by release year |
| Bar charts | Titles by genre and by rating |
| Slicer | Filter by Movie or TV Show |

## Dashboards
### overview

<img width="918" height="535" alt="Screenshot 2026-12-22 132803" src="https://github.com/user-attachments/assets/c0195608-4d0c-4592-8edc-ae5acb7fd14e" />


### Netflix Analysis

<img width="905" height="535" alt="Screenshot 2026-12-22 132827" src="https://github.com/user-attachments/assets/520cb1c7-8225-49d4-9059-b9f65ebca2a0" />


### Amazon Prime Video Analysis

<img width="919" height="541" alt="Screenshot 2026-12-22 132845" src="https://github.com/user-attachments/assets/1c858c22-75a4-455b-a8e8-2ee40761e971" />


### netflix , amazon prime combined analysis

<img width="907" height="529" alt="Screenshot 2026-12-22 132903" src="https://github.com/user-attachments/assets/a073cc5e-2c34-4149-9845-3567a1366270" />


## Platform Comparison

![Platform comparison table](screenshots/platform-comparison.png)

| Measure | Netflix | Prime Video |
|---|---|---|
| Total titles | 8,809 | 9,668 |
| Movies | 6,132 (69.6%) | 7,814 (80.8%) |
| TV Shows | 2,677 (30.4%) | 1,854 (19.2%) |
| Most common rating | TV-MA (3,208) | 13+ (2,117) |
| Peak release year (2012 to 2021) | 2018 (1,147) | 2021 (1,442) |

## Key Insights

- Prime Video has the larger catalogue, with 859 more titles.
- Both platforms are movie-heavy; Netflix has more TV Shows.
- Netflix's most common rating is for mature audiences (TV-MA).
- Drama is Prime Video's largest single genre entry (986 titles).
- Choose Netflix for more series and Prime Video for more movies.

## How to Use

1. Open the project's `.pbix` file in Power BI Desktop.
2. Use the Overview page buttons to open an analysis page.
3. Use the slicer to filter by Movie or TV Show.
