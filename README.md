# 🎬 Netflix vs Amazon Prime Video: Power BI Dashboard

![Power BI](https://img.shields.io/badge/Tool-Power%20BI-F2C811?logo=powerbi&logoColor=black)
![Domain](https://img.shields.io/badge/Domain-Data%20Analytics-blue)

A data analytics project that compares the content libraries of **Netflix** and **Amazon Prime Video** by content type, genre, rating and release year.

## 👤 Author Details

| Field | Details |
|---|---|
| **Student Code** | `<YOUR_STUDENT_CODE>` |
| **Student Name** | Abishek B |
| **Training Organization** | `<YOUR_TRAINING_ORGANIZATION>` |
| **Course** | `<YOUR_COURSE_NAME>` |
| **Project Name** | Netflix vs Amazon Prime Video: Power BI Dashboard |

## 📑 Table of Contents

- [Objective](#-objective)
- [Dataset](#-dataset)
- [Dashboard Design](#-dashboard-design)
- [Platform Comparison](#-platform-comparison)
- [Analysis Highlights](#-analysis-highlights)
- [Key Insights](#-key-insights)
- [Getting Started](#-getting-started)

## 🎯 Objective

- Compare the content libraries of Netflix and Amazon Prime Video.
- Study the distribution of content type, genre, rating and release year.
- Present both platforms in a matching, interactive dashboard layout.

## 🗂 Dataset

| Table | Rows | Description |
|---|---:|---|
| Netflix | 8,809 | Netflix titles |
| Prime Video | 9,668 | Amazon Prime Video titles |
| Combined | 18,477 | Both tables, with a `Platform` column |

**Fields include:** title, director, cast, country, date added, rating, duration and genre. The analysis also uses content type and release year.

## 📊 Dashboard Design

| Page | Purpose |
|---|---|
| Overview | Navigation buttons to the analysis pages |
| Netflix Analysis | Netflix content breakdown |
| Amazon Prime Analysis | Prime Video breakdown, in the same layout |

**Visuals used**

- **Donut chart:** Movies vs TV Shows
- **Area chart:** titles by release year
- **Bar charts:** titles by genre and by rating
- **Slicer:** filter by Movie or TV Show

## ⚖ Platform Comparison

| Measure | Netflix | Prime Video |
|---|---:|---:|
| Total titles | 8,809 | 9,668 |
| Movies | 6,132 (69.6%) | 7,814 (80.8%) |
| TV Shows | 2,677 (30.4%) | 1,854 (19.2%) |
| Most common rating | TV-MA (3,208) | 13+ (2,117) |
| Peak release year | 2018 (1,147) | 2021 (1,442) |

## 🔍 Analysis Highlights

### Top 5 Genre Combinations

| Rank | Netflix | Titles | Prime Video | Titles |
|:---:|---|---:|---|---:|
| 1 | Dramas, International Movies | 362 | Drama | 986 |
| 2 | Documentaries | 359 | Comedy | 536 |
| 3 | Stand-Up Comedy | 334 | Drama, Suspense | 399 |
| 4 | Comedies, Dramas, International Movies | 274 | Comedy, Drama | 377 |
| 5 | Dramas, Independent Movies, International Movies | 252 | Animation, Kids | 356 |

### Top 5 Ratings

| Rank | Netflix | Titles | Prime Video | Titles |
|:---:|---|---:|---|---:|
| 1 | TV-MA | 3,208 | 13+ | 2,117 |
| 2 | TV-14 | 2,160 | 16+ | 1,547 |
| 3 | TV-PG | 862 | ALL | 1,268 |
| 4 | R | 799 | 18+ | 1,243 |
| 5 | PG-13 | 490 | R | 1,010 |

## 💡 Key Insights

- Prime Video has the larger catalogue, with **859 more titles**.
- Both platforms are movie-heavy, but Netflix has more TV Shows.
- Netflix's most common rating is **TV-MA**, intended for mature audiences.
- **Drama** is Prime Video's largest single genre entry, with 986 titles.

**Conclusion:** based on these catalogues, Netflix offers more series, while Prime Video offers more movies.

## 🚀 Getting Started

1. Install [Power BI Desktop](https://www.microsoft.com/en-us/power-platform/products/power-bi/desktop).
2. Clone or download this repository.
3. Open the project's `.pbix` file in Power BI Desktop.
4. Use the Overview buttons to move between pages, and the slicer to filter by Movie or TV Show.

---

⭐ If you find this project useful, consider giving the repository a star.
