# 🎬 The Netflix Effect — How Streaming Changed Cinema

An end-to-end data analysis project investigating how the rise of streaming platforms has changed the films Hollywood makes. Using 45+ years of movie data, this project uncovers measurable shifts in runtime, ratings, genre popularity, and franchise content.

---

## 🎯 The Central Question

> *Did Netflix and the streaming revolution actually change what kinds of films get made?*

---

## 🔍 Key Findings

| Finding | Pre-Streaming | Streaming Era | Change |
|---|---|---|---|
| 📏 Average Runtime | ~115 mins (1980s) | ~102 mins (2017) | ↓ Shorter films |
| ⭐ Average Rating | ~6.9 (1980) | ~6.0 (2017) | ↓ Lower quality |
| 🎬 Franchise Content | 4.8% of films | 6.9% of films | ↑ +44% increase |
| 🎭 Top Genre | Drama | Drama | No change |
| 📖 Plot Complexity | ~52 Flesch score | ~52 Flesch score | → Unchanged |

---

## 🧠 Analytical Approach

This is a full end-to-end data science project covering every stage of the analytics pipeline:

**1. Data Collection** — Downloaded two real-world datasets from Kaggle (TMDB 5000 Movies + Netflix Titles)

**2. Data Cleaning** — Fixed date formats, handled missing values, extracted genres from nested JSON-like strings using `ast.literal_eval`

**3. Feature Engineering** — Created era classification (Pre-Streaming vs Streaming Era using 2013 as cutoff), extracted primary genres, built franchise detector using regex pattern matching

**4. Exploratory Data Analysis** — Profiled both datasets, identified distributions, outliers, and missing data patterns

**5. NLP Analysis** — Applied Flesch Reading Ease scoring via `textstat` to measure plot summary complexity across eras

**6. Visualisation** — Built interactive charts using Plotly including line charts, grouped bar charts, heatmaps, and a 4-panel summary dashboard

---

## 📊 Visualisations Built

- 📏 Average film runtime trend (1980–2017)
- ⭐ Average ratings trend with overall benchmark line
- 🎭 Genre distribution: Pre-Streaming vs Streaming Era
- 📖 Plot complexity over time (NLP)
- 🎬 Franchise vs original film proportion by era
- 🖥️ 4-panel summary dashboard

---

## 💡 Interesting Insights

**Survivorship bias in ratings** — 1980s films appear higher rated partly because only memorable classics accumulate votes today. This was accounted for by filtering to films with 50+ votes.

**Plot complexity didn't change** — Despite shorter runtimes and lower ratings, storytelling complexity (measured via reading ease scores) remained consistent across 40 years — streaming didn't dumb down plots.

**Romance is declining** — Romance shows the steepest proportional drop in the streaming era, suggesting on-demand viewing habits may be shifting audience preferences away from traditional romantic films.

---

## 🛠️ Tech Stack

| Tool | Purpose |
|---|---|
| `Python` | Core programming language |
| `pandas` | Data cleaning and manipulation |
| `plotly` | Interactive visualisations and dashboard |
| `seaborn` / `matplotlib` | Statistical plots |
| `textstat` | NLP — Flesch Reading Ease scoring |
| `ast` | Parsing nested genre strings |
| `re` (regex) | Franchise/sequel title detection |
| `Google Colab` | Development environment |
| `Kaggle` | Dataset source |

---

## 📦 Datasets Used

- [TMDB 5000 Movie Dataset](https://www.kaggle.com/datasets/tmdb/tmdb-movie-metadata) — 4,803 films with genres, runtime, ratings, budgets, overviews
- [Netflix Movies and TV Shows](https://www.kaggle.com/datasets/shivamb/netflix-shows) — 8,807 Netflix titles with catalogue metadata

---

## 🚀 How to Run

1. Open the notebook in Google Colab
2. Run `!pip install textstat kagglehub`
3. Download datasets via `kagglehub` (instructions in notebook)
4. Run all cells in order

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/1Y4XkJ0H6Rz6U6asA9X8WtMADpVkU8q5U?usp=sharing)

---

## ⚠️ Limitations & Future Work

- Dataset covers up to 2017 — a more recent dataset would give fuller streaming era coverage
- Franchise detector uses regex on titles — a more sophisticated NLP classifier would improve accuracy
- Future version could add **sentiment analysis** on plot summaries to track emotional tone over time
- Could extend to compare **Netflix Originals specifically** vs theatrical releases using the Netflix dataset

---

## 🗣️ How to Explain This Project

**To a recruiter:**
> "I conducted an end-to-end data analysis on 45 years of film data to investigate how streaming changed cinema. I cleaned and merged two datasets, engineered features including era classification and franchise detection using regex, applied NLP for plot complexity analysis, and visualised findings in an interactive Plotly dashboard."

**Key skills demonstrated:** data cleaning, feature engineering, EDA, NLP, regex, data visualisation, analytical storytelling, insight generation

---

## 👩‍💻 Author

Built by Darshna as part of a Data/ML/AI learning portfolio.

*Part of a growing portfolio that includes a Lyrics Mood Analyser (NLP/transformers) and more.*
