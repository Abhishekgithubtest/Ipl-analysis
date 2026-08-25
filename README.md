# 🏏 IPL Match Data Analysis (2008–2023)

**Author:** Abhishek Yadav  
**Tools:** Python · Pandas · Matplotlib · Seaborn · Google Colab  
**Dataset:** IPL Complete Dataset 2008–2023 (Kaggle)  

---

## 📌 Project Overview

This project performs **Exploratory Data Analysis (EDA)** on 16 seasons of Indian Premier League (IPL) match data covering 950+ matches and ~179,000 ball-by-ball delivery records. The goal is to uncover meaningful patterns in team performance, toss strategy, venue trends, and individual player achievements using Python.

---

## 🔍 Key Questions Explored

1. Which IPL team has the highest all-time win rate?
2. Does winning the toss actually help win the match?
3. How has toss decision strategy shifted over the seasons?
4. Which venues produce the highest first-innings scores?
5. Who are the top run-scorers and wicket-takers of all time?
6. Which players have won the most Player of the Match awards?

---

## 📊 Charts & Visualisations (7 Total)

| # | Chart | Type |
|---|-------|------|
| 1 | Matches played per season | Bar chart |
| 2 | Team win rates — all time | Horizontal bar |
| 3 | Toss decision analysis (split + trend by season) | Pie + Line |
| 4 | Average first-innings score by venue | Horizontal bar |
| 5 | Top 10 all-time run scorers | Horizontal bar |
| 6 | Top 10 all-time wicket takers | Horizontal bar |
| 7 | Player of the Match award leaders | Horizontal bar |

---

## 🧹 Data Cleaning Steps

- **Missing values** — Filled missing `winner` entries (washed-out matches) with "No Result"
- **Duplicate removal** — Dropped duplicate match rows from merged datasets
- **Data-type correction** — Converted `date` column from string to `datetime`
- **Column standardisation** — Renamed all headers to uniform lowercase with underscores
- **Team-name standardisation** — Mapped old franchise names to current names:
  - `Deccan Chargers` → `Sunrisers Hyderabad`
  - `Delhi Daredevils` → `Delhi Capitals`
  - `Rising Pune Supergiant` → `Rising Pune Supergiants`

---

## 📌 Key Findings

### Finding 1 — Team Dominance
**Mumbai Indians** have the highest all-time win rate (~58%) across 16 IPL seasons, followed by Chennai Super Kings.

### Finding 2 — Toss Strategy Shift
Post-2015, toss winners chose to **field over 63% of the time**, reflecting a clear league-wide shift toward chasing targets under lights.

### Finding 3 — High-Scoring Venues
**Wankhede Stadium (Mumbai)** consistently produces the highest average first-innings totals (~178 runs), making it the most batting-friendly major IPL venue.

---

## 📁 Project Structure

```
ipl-analysis/
│
├── IPL_Match_Data_Analysis.ipynb   ← Main analysis notebook
├── README.md                       ← Project documentation
├── requirements.txt                ← Python dependencies
│
├── matches.csv                     ← Download from Kaggle (see below)
└── deliveries.csv                  ← Download from Kaggle (see below)
```

> **Note:** The CSV files are not included in this repository due to size.  
> Download them from Kaggle using the link below.

---

## ▶️ How to Run

### Option A — Google Colab (Recommended)
1. Open the notebook in [Google Colab](https://colab.research.google.com/)
2. Download the dataset from [Kaggle](https://www.kaggle.com/datasets/patrickb1912/ipl-complete-dataset-20082020)
3. Upload `matches.csv` and `deliveries.csv` to the Colab session
4. Click `Runtime → Run All`

### Option B — Local (Jupyter Notebook)
```bash
git clone https://github.com/Abhishekgithubtest/ipl-analysis.git
cd ipl-analysis
pip install -r requirements.txt
jupyter notebook IPL_Match_Data_Analysis.ipynb
```

---

## 🛠️ Requirements

```
pandas
numpy
matplotlib
seaborn
jupyter
```

Install all at once:
```bash
pip install -r requirements.txt
```

---

## 📂 Dataset

**Source:** [IPL Complete Dataset (2008–2023) — Kaggle](https://www.kaggle.com/datasets/patrickb1912/ipl-complete-dataset-20082020)

| File | Rows | Description |
|------|------|-------------|
| `matches.csv` | 950+ | One row per match — teams, toss, winner, venue, date |
| `deliveries.csv` | ~179,000 | Ball-by-ball data — runs, wickets, batsman, bowler |

---

## 📬 Contact

**Abhishek Yadav**  
📧 abhishekyaav898318@gmail.com  
🔗 [LinkedIn](https://linkedin.com/in/abhishek-yadav-212b07358)  
💻 [GitHub](https://github.com/Abhishekgithubtest)  

---

*B.Sc. Computer Science | Shankar Narayan College, Maharashtra*
