# What Makes an Anime Successful?

A five-phase data analytics, machine learning, and NLP project exploring the **MyAnimeList 2023 Dataset** (`anime-dataset-2023.csv`, **24,905 titles**) to uncover what separates average releases from standout hits—both in **audience reach (`Members`)** and **critical quality (`Score`)**.

---

## 📌 Project Overview

With thousands of anime competing for attention and raw ratings skewed by small voter counts (e.g., 50 voters vs. 500,000+), it is hard to tell which shows are genuinely great or what drives their success. This project transforms raw catalog metadata into actionable insights through a single cohesive storyline:

1. **Data Cleaning** — Turn messy raw data into reliable, analysis-ready tables.
2. **Exploratory Data Analysis (EDA)** — Visualize industry trends, popularity vs. quality, source material, and studio output.
3. **Statistical Analysis** — Validate findings with non-parametric tests and fix small-sample rating bias using Bayesian weighting.
4. **Machine Learning** — Predict critical scores, classify top-10% hits, and analyze high-scoring genre pairs.
5. **NLP on Synopses** — Build a content-based recommender and uncover latent story themes with topic modeling.

---

## 🗂️ Repository Structure

```text
├── what_makes_an_anime_successful.ipynb          # Complete 5-phase analysis notebook
├── What_Makes_an_Anime_Successful_Presentation.docx  # Slide-style presentation deck with visuals
├── anime-dataset-2023.csv                        # Dataset (place in the same directory)
├── requirements.txt                              # Python dependencies
└── README.md                                     # Project documentation
```

---

## 🔍 Key Findings

* **Dataset Scale:** 24,905 total anime titles (**15,692 rated**, 63.0%).
* **Tight Score Distribution:** Ratings cluster around a mean of **6.38** (median **6.39**, SD **0.93**); any title above **7.5** sits well above the catalog average.
* **Popularity ≠ Quality:** Mass-market genres (*Action*, *Comedy*) drive high audience counts with wide quality swings, while narrative-heavy genres (*Drama*, *Suspense*, *Award Winning*) consistently achieve higher average scores.
* **Proven Stories Outperform Originals:** Manga adaptations (**6.87** median) score significantly higher than Original anime (**6.04** median; Mann-Whitney U, $p = 4.15 \times 10^{-282}$), and differences across the top five source types are strongly significant (Kruskal-Wallis $H = 1,733.5$).
* **Fairer Rankings via Bayesian Weighting:** Applying an IMDb-style weighted rating ($C = 6.38$, 90th-percentile vote threshold $m = 59,841$) eliminates low-vote outliers, led by:
  1. *Fullmetal Alchemist: Brotherhood* (**9.022**)
  2. *Steins;Gate* (**8.955**)
  3. *Hunter x Hunter (2011)* (**8.947**)

---

## 🛠️ Methodology Breakdown

### Phase 1: Data Cleaning
* Converted `"UNKNOWN"` / empty placeholders to `NaN` and fixed numeric data types.
* Flagged and dropped duplicates by `anime_id` and metadata keys.
* Parsed `Aired` into `start_date`, `end_date`, `aired_year`, and `season`.
* Parsed `Duration` into minutes and computed `total_watch_time_min = Episodes × duration_min`.
* Exploded `Genres`, `Studios`, and `Producers` into tidy DataFrames and documented missing-data decisions.

### Phase 2: EDA with a Story
* Release trends by year (1960–2023), format (`Type`), and premiere season.
* Score distribution with mean/median benchmarks.
* Bubble chart comparing **genre popularity** (`Members`) vs. **genre quality** (`Score`).
* Source material comparisons and Top 10 studios by output, score, and total members.

### Phase 3: Statistical Analysis
* Spearman rank correlation heatmap for skewed engagement metrics.
* Mann-Whitney U test (Manga vs. Original) and Kruskal-Wallis H test across the top 5 source types.
* IMDb-style Bayesian Weighted Rating:

$$WR = \frac{v}{v + m} R + \frac{m}{v + m} C$$

### Phase 4: Machine Learning
* **Score Prediction (Regression):** 5-fold cross-validated comparison of Ridge Linear Regression, Random Forest, `HistGradientBoosting`, and optional `XGBoost`, explained with **SHAP** (with Random Forest feature-importance fallback).
* **Hit Classification:** Balanced Random Forest predicting top-10% titles by `Members`.
* **Genre-Combination Analysis:** Pairwise genre associations (min 100 titles) ranked by average score.

### Phase 5: NLP on Synopses
* **TF-IDF** vectorization (unigrams & bigrams, 5,000 features) on plot synopses.
* **Content-Based Recommender:** Cosine similarity lookup (`recommend_anime('Cowboy Bebop')`).
* **Topic Modeling (LDA):** 6-topic latent theme extraction compared against average `Score` and `Members`.

---

## ⚙️ Setup & How to Run

1. **Clone the repository** and place `anime-dataset-2023.csv` in the project root folder.
2. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```
3. **Launch Jupyter and run the notebook:**
   ```bash
   jupyter notebook what_makes_an_anime_successful.ipynb
   ```

---

## 🚀 Future Improvements
* Deploy the TF-IDF recommender as a lightweight **Streamlit** web app.
* Upgrade Phase 5 similarity matching using **sentence embeddings** (e.g., `sentence-transformers`) for deeper semantic recommendations.

---

## 👤 Author
**Aditi Verma**  
Data Analytics Portfolio Project  
*Tools: Python • Pandas • SciPy • Scikit-Learn • XGBoost • SHAP • NLP (TF-IDF & LDA)*