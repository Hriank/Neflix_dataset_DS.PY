# Netflix Data Analysis & Prediction Project

A data science project exploring the Netflix Titles dataset — from raw data
to a cleaned dataset, exploratory analysis, and a predictive model with a
recommendation system.

---

## 📁 Project Structure

| File | Description |
|---|---|
| `Task1.ipynb` | Dataset understanding — explores the raw data's structure |
| `Task2.ipynb` | Data cleaning & preprocessing |
| `Task3.ipynb` | Exploratory Data Analysis (EDA) |
| `Task4_Predictive_Model_Netflix.ipynb` | Predictive model + recommendation system |
| `netflix_titles.csv` | Raw dataset |
| `netflix_cleaned.csv` | Cleaned dataset (output of Task 2, used by Task 3 & 4) |

---

## 📊 About the Dataset

The **Netflix Titles Dataset** contains metadata for 8,800+ Movies and TV
Shows available on Netflix, including:

- `show_id`, `type`, `title`, `director`, `cast`, `country`
- `date_added`, `release_year`, `rating`, `duration`
- `listed_in` (genre), `description`

---

## 1️⃣ Dataset Understanding

- Identifies all columns and their data types
- Documents dataset size (8,800+ records, 12 columns)
- Notes early observations: missing values in `director`, `cast`, `country`;
  Movies outnumber TV Shows; `duration` mixes minutes and seasons

---

## 2️⃣ Data Cleaning & Preprocessing

- Checked and visualized missing values before/after cleaning
- Confirmed no duplicate rows
- Filled missing values (e.g. `director`, `cast`, `country`)
- Converted `date_added` to a proper date format
- Engineered new features: `year_added`, `month_added`, `day_added`
- Removed unwanted whitespace from text columns
- Standardized the `type` column (`MOVIE` / `TV SHOW`)
- Split `duration` into `duration_number` and `duration_type` (minutes vs.
  seasons)
- Saved the final cleaned dataset → `netflix_cleaned.csv` (8,794 rows,
  17 columns, no missing values)

---

## 3️⃣ Exploratory Data Analysis (EDA)

- Movies vs. TV Shows by top 10 countries
- Content added to Netflix over time
- Top genres and top content-producing countries
- Ratings distribution
- Movie duration analysis, histogram, and outlier detection
- Correlation analysis between numeric features
- Trend between release year and content volume
- Top directors analysis
- Statistical summary table
- Content "age" at time of addition (release year vs. year added)
- Monthly content-addition patterns
- Summary of key insights on content strategy and global content trends

---

## 4️⃣ Predictive Model & Insight Project

**Part A — Classification**
- Predicts whether a title is a `MOVIE` or `TV SHOW` using Logistic
  Regression and Random Forest
- Features: `release_year`, `rating`, `main_genre`, `main_country`,
  `duration_number`, `year_added`
- Evaluated with accuracy score, classification report, confusion matrix,
  and a feature-importance chart
- **Key insight:** `duration_number` is the strongest predictor, since
  Movies are measured in minutes and TV Shows in seasons

**Part B — Content-Based Recommendation System**
- Built with TF-IDF (on genre + description + director) and cosine
  similarity
- `recommend("Title Name")` returns the top-N most similar titles in the
  catalog — no user rating data required

---

## 🛠️ Tools & Libraries

- `pandas`, `numpy` — data loading & manipulation
- `matplotlib`, `seaborn`, `plotly` — visualization
- `scikit-learn` — label encoding, train/test split, Logistic Regression,
  Random Forest, TF-IDF, cosine similarity, evaluation metrics

---

## ▶️ How to Run

1. Clone this repo and make sure `netflix_titles.csv` and
   `netflix_cleaned.csv` are in the same folder as the notebooks.
2. Open each notebook in **Jupyter Notebook** or **VS Code** (with the
   Jupyter extension).
3. Run in order — **Task1 → Task2 → Task3 → Task4** — since Task 2 generates
   `netflix_cleaned.csv`, which Task 3 and Task 4 depend on.
4. Install dependencies:
   ```bash
   pip install pandas numpy matplotlib seaborn plotly scikit-learn
   ```

---

## 📌 Notes

This project was built as a hands-on exercise in the full data science
workflow — from raw data to cleaning, EDA, and modeling — using the Netflix
Titles dataset as a real-world example.
