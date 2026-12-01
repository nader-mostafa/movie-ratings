<h1 align="center">🎬 Movie Ratings Prediction & Insights</h1>

<p align="center"><b>A Team Data Analysis Project: from raw TMDB data to clear, tested insights about what drives movie ratings and revenue</b></p>

<p align="center">
  <img src="https://img.shields.io/badge/PYTHON-3-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/PANDAS-DATA%20WRANGLING-150458?style=for-the-badge&logo=pandas&logoColor=white" alt="Pandas">
  <img src="https://img.shields.io/badge/NUMPY-NUMERICAL-013243?style=for-the-badge&logo=numpy&logoColor=white" alt="NumPy">
  <img src="https://img.shields.io/badge/JUPYTER-NOTEBOOK-F37626?style=for-the-badge&logo=jupyter&logoColor=white" alt="Jupyter">
</p>
<p align="center">
  <img src="https://img.shields.io/badge/DATA%20CLEANING-DONE-2ea44f?style=flat-square" alt="Data cleaning done">
  <img src="https://img.shields.io/badge/EDA-NEXT-lightgrey?style=flat-square" alt="EDA next">
  <img src="https://img.shields.io/badge/HYPOTHESIS%20TESTING-PLANNED-lightgrey?style=flat-square" alt="Hypothesis testing planned">
  <img src="https://img.shields.io/badge/PCA-PLANNED-lightgrey?style=flat-square" alt="PCA planned">
  <img src="https://img.shields.io/badge/LICENSE-MIT-blue?style=flat-square" alt="MIT license">
</p>

---

## 📌 Overview

This project analyzes the variables that influence **movie ratings and revenue**. It is a team project for the **Data Analysis** course and follows the full data analysis workflow: data wrangling, exploratory data analysis (EDA), feature engineering and selection, probability and hypothesis testing, and dimensionality reduction with PCA.

The dataset is the public **TMDB 5000 Movie Dataset**. It joins movie metadata (budget, revenue, genres, release date, votes) with cast and crew information for **4,803 films**.

**Project goal:** find out which factors (budget, genre, runtime, release season, cast, director, popularity) are linked to higher ratings and higher revenue, and support each insight with a visualization and a statistical test.

**Current status:** Step 1, *Data Understanding & Cleaning*, is complete and the cleaned dataset is ready for the next stage.

---

## 🗺️ Project Roadmap

The project follows the six roles required by the course. Each role hands a clean, documented result to the next one.

| # | Stage | Owner role | Main tasks | Status |
|---|-------|------------|------------|--------|
| 1 | **Data Acquisition & Cleaning** | Data Acquisition & Cleaning | Load and merge the files, handle missing values and impossible zeros, fix budgets and release dates, extract years, flatten JSON columns | ✅ Done |
| 2 | **Exploratory Data Analysis & Visualization** | EDA & Visualization | Univariate and multivariate analysis, distributions, correlation analysis between budget, revenue, popularity and ratings | ⬜ Next |
| 3 | **Feature Engineering & Selection** | Feature Engineering & Selection | Encode genres, create new features (for example decade, release season, budget groups), select the most useful features | ⬜ Planned |
| 4 | **Statistical Modeling & Hypothesis Testing** | Statistical Modeling & Hypothesis Testing | t-tests between genres, probability analysis, statistical validation of the EDA findings | ⬜ Planned |
| 5 | **PCA & Insight Visualization** | PCA & Insight Visualization | PCA to visualize genre similarity, plots that explain the main findings | ⬜ Planned |
| 6 | **Documentation & Presentation** | Documentation & Presentation | Final notebook, short report and presentation with actionable insights | ⬜ Planned |

```mermaid
flowchart LR
    A[Raw TMDB files] --> B[1. Cleaning]
    B --> C[2. EDA and visualization]
    C --> D[3. Feature engineering and selection]
    D --> E[4. Hypothesis testing]
    E --> F[5. PCA and insights]
    F --> G[6. Report and presentation]
```

---

## 🧱 Dataset

| File | Rows | Columns | Content |
|------|------|---------|---------|
| `raw/tmdb_5000_movies.csv` | 4,803 | 20 | Budget, revenue, genres, keywords, release date, runtime, votes, popularity, companies, countries, languages |
| `raw/tmdb_5000_credits.csv` | 4,803 | 4 | Full cast and crew for each movie (stored as JSON text) |

The two files are joined on the movie id (`id` in movies, `movie_id` in credits). All 4,803 ids match and none is repeated.

**Source:** [TMDB 5000 Movie Dataset on Kaggle](https://www.kaggle.com/datasets/tmdb/tmdb-movie-metadata), built from [The Movie Database (TMDB)](https://www.themoviedb.org/). The files in `raw/` are the original files and were **not modified**.

---

## 🧹 Step 1: Data Understanding & Cleaning

Notebook: [`movie_ratings_step1_cleaning.ipynb`](movie_ratings_step1_cleaning.ipynb)

### Result in numbers

| | Rows | Columns |
|---|-----:|--------:|
| After merging movies and credits | 4,803 | 22 |
| **After cleaning (final)** | **4,741** | **22** |

62 rows were removed: 61 movies with `vote_count = 0` (no rating information) and 1 movie without a release date. No rows were lost in the merge.

### What was done

1. **Merged** movies and credits on the movie id and checked that there are no duplicated ids.
2. **Checked duplicates:** a few titles repeat, but they have different ids and release dates (remakes), so they were kept. There are no duplicated `title` + `release_date` pairs in the final file.
3. **Dropped columns:** `homepage` and `tagline` (mostly empty), the duplicated credits `title`, and the raw `cast` and `crew` columns (replaced by `top_cast` and `director`).
4. **Handled impossible zeros:** a budget, revenue or runtime of 0 means "unknown". They were replaced by missing values. `runtime` was then filled with the median. `budget` and `revenue` were **not** filled, to avoid inventing data.
5. **Fixed types and dates:** `release_date` converted to a real date, with new `release_year` and `release_month` columns.
6. **Flattened JSON columns** (`genres`, `keywords`, `production_companies`, `production_countries`, `spoken_languages`) into simple `A|B|C` text. Created `top_cast` (first 3 different actors) and `director`.
7. **Cleaned text:** removed extra and non-breaking spaces and line breaks, removed empty items inside the `|` lists, and turned empty text into real missing values.
8. **Validated the saved file:** shape, no duplicated ids, `release_year` and `release_month` match `release_date`, no negative numbers, no empty or padded items in the `|` columns.

### Columns of the clean dataset

| Column | Type | Description |
|--------|------|-------------|
| `id` | int | TMDB movie id (unique) |
| `title`, `original_title` | text | Movie title and original-language title |
| `overview` | text | Short plot description |
| `release_date` | date | Release date, saved as `YYYY-MM-DD` |
| `release_year`, `release_month` | int | Extracted from `release_date` |
| `runtime` | int | Duration in minutes |
| `budget`, `revenue` | float | Dollars, missing when unknown |
| `popularity` | float | TMDB popularity score |
| `vote_average`, `vote_count` | float, int | Average rating (0 to 10) and number of votes |
| `genres`, `keywords` | text | `A\|B\|C` lists |
| `production_companies`, `production_countries`, `spoken_languages` | text | `A\|B\|C` lists |
| `original_language`, `status` | text | Language code and release status |
| `top_cast` | text | First 3 different actors |
| `director` | text | Director name |

---

## 📝 Notes for the EDA stage

- `vote_average` is the likely target for the rating prediction. Check `vote_count` too, because some movies have very few votes.
- `budget` has **986** missing values and `revenue` has **1,367**. They were left empty on purpose, so decide how to treat them (drop, impute or analyze separately).
- About **28** movies have a budget under 1,000 dollars and **22** have a revenue under 1,000 dollars. These values are probably wrong in the source and should be checked.
- One movie has `vote_average = 0` with a single vote. It is a real value and was kept.
- Other missing values: `keywords` 371, `production_companies` 313, `production_countries` 147, `spoken_languages` 66, `top_cast` 25, `director` 17, `genres` 14, `overview` 3.
- Read the file with dates:

```python
import pandas as pd

movies = pd.read_csv("processed/tmdb_movies_clean.csv", parse_dates=["release_date"])

# list columns are text separated by "|"
movies["genre_list"] = movies["genres"].str.split("|")
```

---

## ⚠️ Known Limitations

- **Missing budget and revenue** (986 and 1,367 rows). Any analysis of financial success covers only the movies that have these values.
- **Suspicious small amounts** in budget and revenue could not be corrected because the true values are unknown.
- **Popularity and vote data** are a snapshot from the time the dataset was collected. The dataset covers films released between 1916 and 2017.
- **Rating bias:** ratings come from TMDB users and are not a perfect measure of quality. Movies with few votes have unstable averages.
- **Cast information** is reduced to the first 3 actors and **crew** to the director, to keep the file simple.
- `runtime` has a few values filled with the median.

---

## 📁 Folder Structure

```text
movie-ratings-prediction-insights/
├── raw/                                   # Original Kaggle files, not modified
│   ├── tmdb_5000_movies.csv
│   └── tmdb_5000_credits.csv
├── processed/
│   └── tmdb_movies_clean.csv              # Clean dataset (4,741 rows x 22 columns)
├── movie_ratings_step1_cleaning.ipynb     # Step 1: data understanding and cleaning
├── requirements.txt
├── .gitignore
├── LICENSE
└── README.md
```

Keep `raw/` and `processed/` next to the notebook, because the notebook reads and writes them with relative paths.

---

## 🚀 How to Run

```bash
# 1. Clone the repository
git clone https://github.com/<your-username>/movie-ratings-prediction-insights.git
cd movie-ratings-prediction-insights

# 2. Install the requirements
pip install -r requirements.txt

# 3. Open the notebook and run all cells from top to bottom
jupyter notebook movie_ratings_step1_cleaning.ipynb
```

Running the notebook again recreates `processed/tmdb_movies_clean.csv` from the files in `raw/`.

It also runs in Google Colab: upload the notebook together with the `raw/` and `processed/` folders.

---

## 👥 Team

| # | Member | Role |
|---|--------|------|
| 1 | Nader Mostafa | _add role_ |
| 2 | Youssef Ibrahim | _add role_ |
| 3 | Youssef Ehab | _add role_ |
| 4 | Hana Hamam | _add role_ |
| 5 | Naja Mahmoud | _add role_ |
| 6 | Nada Ahmed | _add role_ |
| 7 | Hana Mohamed | _add role_ |

Roles come from the six project roles listed in the roadmap above.

---

## 🙏 Credits

- Dataset: [TMDB 5000 Movie Dataset](https://www.kaggle.com/datasets/tmdb/tmdb-movie-metadata) on Kaggle. Data originally from [The Movie Database (TMDB)](https://www.themoviedb.org/). Please check the Kaggle and TMDB pages for the terms of use of the data.
- Course: Data Analysis.

## 📄 License

The code and documentation in this repository are released under the [MIT License](LICENSE). The dataset in `raw/` belongs to its original owners and is not covered by this license.
