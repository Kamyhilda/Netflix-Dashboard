# Netflix Movies & TV Shows Dashboard & Analysis

**Complete Data Cleaning, EDA, and Dashboard Project**  
**Dataset**: Netflix Movies & TV Shows  
**Source**: [Kaggle - Shivam Bansal Netflix Shows](https://www.kaggle.com/datasets/shivamb/netflix-shows)

---

## Project Overview

This project delivers **end-to-end data analytics** on the Netflix catalog as part of the AnalystLab Africa Week 1–2 assignment.

**Objective**: Transform raw Netflix metadata into clean, analysis-ready data, uncover content trends through EDA, create insightful visualizations, and build a simple dashboard for content monitoring.

**Focus**: Strong emphasis on **Data Cleaning** (as per assignment guidelines), followed by comprehensive EDA, visualizations, and business-relevant insights.

---

## Dataset Description

- **Rows**: 8,807 titles
- **Columns**: 12
- **Time Period**: Titles released up to ~2021, added to Netflix between 2008–2021

### Columns

| Column          | Description                                      | Type              |
|-----------------|--------------------------------------------------|-------------------|
| `show_id`       | Unique identifier                                | Categorical       |
| `type`          | Movie or TV Show                                 | Categorical       |
| `title`         | Title name                                       | Text              |
| `director`      | Director(s)                                      | Text              |
| `cast`          | Main cast                                        | Text              |
| `country`       | Production country                               | Categorical       |
| `date_added`    | Date added to Netflix                            | Datetime          |
| `release_year`  | Original release year                            | Numeric           |
| `rating`        | Content rating (TV-MA, TV-14, etc.)              | Categorical       |
| `duration`      | Duration (minutes or seasons)                    | Text              |
| `listed_in`     | Genres / Categories                              | Text              |
| `description`   | Short plot summary                               | Text              |

---

## Project Structure
netflix-analysis/
├── data/
│   ├── netflix_titles.csv                  # Original dataset
│   └── netflix_titles_cleaned.csv          # Cleaned dataset (output)
├── notebooks/
│   └── Netflix_Content_Analysis.ipynb      # Full Jupyter Notebook
├── visualizations/                         # Exported charts
├── README.md
├── requirements.txt
└── summary_report.pdf                      # One-page summary
text---

## Task 1: Dataset Understanding

- Loaded using `pandas`
- 8,807 rows × 12 columns
- Numerical features: `release_year`, `duration_num`
- Categorical features: `type`, `rating`, `country`, `listed_in`
- Primary key: `show_id`

**Dataset contains**: Metadata of movies and TV shows available on Netflix, including production details, ratings, and genres.

---

## Task 2: Data Cleaning (Core Focus)

**Key Steps Performed**:

- Filled missing values (`director`, `cast`, `country` → "Unknown"; `rating` → mode)
- Converted `date_added` to datetime
- Extracted numeric `duration_num`
- Split `listed_in` into `genres` list
- Removed duplicates
- Handled minor invalid entries

**Cleaning Summary**:

| Issue Found           | Action Taken                          | Records Affected |
|-----------------------|---------------------------------------|------------------|
| Missing Values        | Filled with "Unknown" or mode         | High (director/cast) |
| Duplicates            | Removed                               | 0                |
| Date formats          | Converted to datetime                 | All rows         |
| Duration              | Extracted numeric value               | 91 NaNs handled  |
| Text inconsistency    | Stripped & standardized               | All text fields  |

**Cleaned dataset saved as**: `netflix_titles_cleaned.csv`

---

## Task 3: Exploratory Data Analysis (EDA)

### Summary Statistics
- Release year distribution
- Duration statistics

### Key Categorical Analyses
1. Movies vs TV Shows distribution
2. Content added by year (growth trend)
3. Top 10 producing countries
4. Most common ratings
5. Top 10 genres

---

## Task 4: Data Visualizations (Dashboard Ready)

**5+ Professional Visualizations Included**:

1. **Bar Chart** – Movies vs TV Shows Distribution
2. **Line Chart** – Netflix Content Growth by Year
3. **Bar Chart** – Top 10 Content Producing Countries
4. **Pie Chart** – Distribution of Content Ratings
5. **Histogram** – Movie Duration Distribution
6. **Box Plot** – Release Year by Content Type

*(All charts include titles, axis labels, and clear insight annotations)*

---

## Task 5: Key Insights

1. **Movies dominate** the catalog (~70% of titles) compared to TV Shows.
2. **Rapid content expansion** occurred between 2016–2020, peaking around 2019.
3. **United States** is the leading content producer, followed by India and the UK.
4. **TV-MA and TV-14** are the most common ratings — mature audience focus.
5. **International Movies & Dramas** are the top genres, showing strong global appeal.

---

## How to Run the Project

1. Place the original `netflix_titles.csv` in the `data/` folder.
2. Install dependencies:
   ```bash
   pip install -r requirements.txt

Open the Jupyter Notebook:Bashjupyter notebook notebooks/Netflix_Content_Analysis.ipynb
Run all cells sequentially.

Requirements (requirements.txt):
textpandas
numpy
matplotlib
seaborn
jupyter