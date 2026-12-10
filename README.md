# 🎬 Movie Industry Analysis: What Drives Box Office Success?

![Cinema](images/movie.jpg)

A team project (Moringa School, Data Science Phase 2). It combines **IMDb ratings and runtimes** with **Box Office Mojo grosses** to advise a new movie studio on what kinds of film to make.

---

## 📌 Business problem

A company is launching a film studio and has no track record. It needs to know:

- Which **genres** earn the most at the box office, and which earn the best ratings?
- Do **runtime** and **IMDb rating** matter for revenue?
- Is there a **trend over time** in what films earn?

## 🗂 Repository structure

```
├── index.ipynb               # The full analysis (runs top to bottom)
├── images/                   # Charts saved by the notebook + section images
├── zippedData/               # Source data (see "Data" below)
├── movie_data_erd.jpeg       # Schema of the IMDb database
├── IMDb_Project_Proposal.pdf # Original project proposal
├── CONTRIBUTING.md
└── LICENSE.md
```

## 🎞 Data

| Source | What it contains | Years |
|---|---|---|
| **IMDb** (`im.db`, SQLite) | Titles, genres, runtimes, average rating, vote counts | 2010 onwards |
| **Box Office Mojo** (`bom.movie_gross.csv.gz`) | Domestic and foreign gross by title | **2010–2018** |

The two are joined on title and release year (±1 year). This gives **2,712 films** with both ratings and box office figures. Because a film can have up to three genres, the merged table has 6,376 film-genre rows. Film-level statistics and the regression use one row per film.

**Limitations**
- Box office data stops in **2018**, so revenue findings cover 2010–2018 only.
- Box Office Mojo has no foreign gross for many smaller films; those are counted as domestic only, which understates their total.
- There is no **budget** data, so the analysis can't measure profit or return on investment.

## 🔧 Method

1. Load the IMDb tables with SQL and clean runtimes, genres and ratings.
2. Split multi-genre films into one row per genre for genre comparisons.
3. Merge with Box Office Mojo and compute `total_gross = domestic + foreign`.
4. Use summary statistics, correlations, a t-test (Action vs Drama gross) and a linear regression (one row per film, so the same film can't be in both the training and test sets).

## 🔑 Key findings

| Finding | Evidence |
|---|---|
| **Sci-Fi and Adventure earn the most** | Average gross of \$296M and \$279M per film, against \$38M for Drama |
| **Action out-earns Drama** | \$171M vs \$38M average gross; t = 12.2, p < 0.001 |
| **Reach matters more than rating or runtime** | Gross correlates 0.69 with vote count, but only 0.15 with rating and 0.16 with runtime |
| **No steady trend by year** | Average gross per film moves between about \$61M (2015) and \$105M (2017) with no clear direction (r ≈ 0) |
| **Best-rated genres aren't the top earners** | Documentary (7.3), News (7.3) and Biography (7.2) rate highest |
| **Regression** | Runtime, rating, votes and genre explain **57%** of the variation in gross on held-out films (RMSE ≈ \$121M) |

> ⚠️ Vote counts build up *after* release, so they show which films reached big audiences rather than predicting success in advance.

## 📊 Visualizations

### Top 10 genres by average IMDb rating
![Top genres by rating](images/top_genres_rating.png)

Documentary, News and Biography lead on ratings. None of the big box office genres make the top 10.

### Runtime distribution
![Runtime distribution](images/runtime_distribution_enhanced.png)

Most films run 75–105 minutes. Among films with box office data, the median gross is highest for 120–150-minute films. That mostly reflects big-budget releases, which tend to run long, rather than runtime itself.

### Average box office gross by year (2010–2018)
![Gross by year](images/gross_trend_enhanced.png)

Year-to-year averages swing with a handful of blockbusters. There is no steady rise.

### Correlation heatmap
![Correlation heatmap](images/corr_heatmap_enhanced.png)

Vote count is the only variable strongly linked to gross.

### Predicted vs actual gross
![Predicted vs actual](images/pred_vs_actual.png)

## 🎯 Recommendations

1. **Lead with Sci-Fi, Adventure and Action** for box office revenue. These genres average 4–8× the gross of Drama.
2. **Invest in reach.** Marketing and building an audience before release go hand in hand with earnings far more than ratings do.
3. **Don't treat runtime or ratings as levers on their own.**
4. **For prestige**, a small slate of Documentary and Biography films earns the best ratings.

**Next steps:** add production budgets to measure return on investment, and extend the box office data beyond 2018.

## 🚀 How to run

```bash
git clone https://github.com/Love-Reen/movie-industry-analysis-2010-2023.git
cd movie-industry-analysis-2010-2023
pip install pandas numpy matplotlib seaborn scipy scikit-learn
unzip zippedData/im.db.zip -d zippedData/im.db   # the notebook reads zippedData/im.db/im.db
jupyter notebook index.ipynb
```

## 🛠 Tools

Python · pandas · NumPy · SQLite · Matplotlib · Seaborn · SciPy · scikit-learn · Jupyter
