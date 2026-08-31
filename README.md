# IPL-2022-Match-Analysis-Exploratory-Data-Analysis
Exploratory data analysis of IPL 2022 match data using Python, Pandas, and Seaborn — uncovering trends in team performance, toss impact, and player stats.
# 🏏 IPL 2022 Match Analysis — Exploratory Data Analysis

An end-to-end EDA project analyzing IPL 2022 match data to uncover patterns in team performance, toss decisions, player stats, and venue trends using Python.

## 📌 Overview

This project explores match-level data from the 2022 Indian Premier League (IPL) season to answer real cricket analytics questions — turning raw match records into insights through data cleaning, aggregation, and visualization.

**Dataset:** 74 matches, 20 columns — including teams, toss details, scores, match outcomes, and player performances.

## ❓ Questions Answered

**Match & Team Trends**
- Which team won the most matches?
- What are the toss decision trends (bat vs field)?
- Does winning the toss correlate with winning the match?
- How do teams typically win — by runs or by wickets?

**Player Performance**
- Who won the most "Player of the Match" awards?
- Who were the top run-scorers of the season?
- What were the 10 best individual bowling figures?

**Venue Analysis**
- Which venues hosted the most matches?

**Custom Insights**
- Which team won by the highest run margin?
- Which player scored the highest individual score?
- Which bowler recorded the best bowling figures?

## 🔑 Key Insights

- **Toss ≠ Match outcome:** Only ~48.65% of toss winners went on to win the match — statistically close to a coin flip, challenging the common assumption that winning the toss is a major advantage.
- **No dominant winning strategy:** Teams won by runs and by wickets in an almost identical split (37 vs 37), showing IPL 2022 was competitive both defending and chasing.
- **Gujarat Titans** led the season with 12 match wins.
- **Kuldeep Yadav** was the standout performer with the most Player-of-the-Match awards.

## 🛠️ Tools & Libraries

- **Python**
- **Pandas** — data cleaning, aggregation, groupby operations
- **NumPy** — numerical operations
- **Matplotlib & Seaborn** — data visualization

## 🧹 Data Cleaning Highlights

Several fields required cleaning before analysis was possible — for example, `best_bowling_figure` was stored as a text string (e.g., `"4--23"`) rather than usable numeric wickets/runs values, requiring string parsing and type conversion before it could be aggregated or ranked correctly.

## 🚀 How to Run

```bash
git clone https://github.com/<your-username>/ipl-2022-match-analysis-eda.git
cd ipl-2022-match-analysis-eda
pip install -r requirements.txt
jupyter notebook notebook/IPL_Capstone_Project.ipynb
```

## 📂 Project Structure
