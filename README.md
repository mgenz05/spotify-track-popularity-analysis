# Spotify Genre Popularity Analysis (2010-2020)

An analysis of 19K+ songs between the years 2010-2020 using Spotify's popularity metric to identify trends that would make a song popular or unpopular using Python and machine learning.

![Python](https://img.shields.io/badge/Python-3.14.2+-blue.svg)
![Pandas](https://img.shields.io/badge/Pandas-2.0+-green.svg)
![scikit-learn](https://img.shields.io/badge/scikit--learn-1.3+-orange.svg)

## Project Overview

This project explores what makes songs popular on Spotify through analysis of audio/musical characteristics, genre trends, and temporal patterns by way of linear regression modeling and trend analysis.

## Findings

- Low predictive power (R² = 0.19) reveals that musical features, genre, and release year explain only ~19% of popularity variance. External factors such as artist fame and marketing are the real primary factors.
- Energy is most impactful audio feature (coefficient: -29.4): Mainstream audiences prefer moderate or low energy songs over high energy songs and genres like EDM
- Latin and urban genres are surging: Urban contemporary projected to reach 71 popularity by 2025 (+14 points)
- Electronic dance genres declining: Tropical and dance pop projected to lose 4-7 popularity points by 2025
- Vocals matter: Instrumental tracks show -8.4 coefficient penalty

## Technologies & Libraries

- Python 3.14.2
- Data Analysis: Pandas, NumPy
- Machine Learning: Scikit-learn (Linear Regression, Cross Validation)
- Visualization: Matplotlib, Seaborn
- Code Environment: Jupyter Notebook

## Dataset

- Source: Kaggle - https://www.kaggle.com/datasets/joebeachcapital/30000-spotify-songs
- Size: 19,087 songs (filtered from 32,833)
- Time Period: 2010-2020
- Genres: Top 15 most popular subgenres
- Features: 24 columns including popularity, year, genre, and audio features (danceability, energy, etc.)

## How to Run

### Prerequisites
```bash
pip install pandas numpy scikit-learn matplotlib seaborn jupyter
```

### Steps
1. Clone this repository
```bash
git clone https://github.com/mgenz05/spotify-track-popularity-analysis.git
cd spotify-track-popularity-analysis
```

2. Launch Jupyter Notebook
```bash
jupyter notebook
```

3. Open `spotify_analysis.ipynb` and run all cells

## Project Structure
```
spotify-track-popularity-analysis/
│
├── spotify_analysis.ipynb          # Main analysis notebook
├── spotify_clean_final.csv         # Cleaned dataset
├── summary.txt                     # Quick reference summary
└── README.md                       # This file
```

## Analysis Workflow

1. Data Exploration: Analyzed popularity distribution and subgenre characteristics
2. Trend Analysis: Identified genre popularity changes from 2010-2020
3. Regression Modeling: Built 3 progressive models (year, year+genre, year+genre+audio features)
4. Feature Importance: Determined which factors most influence popularity
5. Future Predictions: Projected 2025 genre rankings using linear trends

## Model Performance

| Model | Features | R² Score | Key Insight |
|-------|----------|----------|-------------|
| Model 1 | Year only | 0.068 | Temporal trends alone insufficient |
| Model 2 | Year + Genre | 0.165 | Genre matters but not enough |
| Model 3 | Year + Genre + Audio Features | 0.194 | Best model, but low R² reveals external factors dominate |

## Future Improvements

- Incorporate artist metadata (follower count, previous hits)
- Include social media metrics
- Analyze lyrical content using NLP

## About

This project was developed as a portfolio piece to demonstrate data science and machine learning skills for internship applications.

**Connect with me:**
- LinkedIn: https://www.linkedin.com/in/michael-genzone/
- Email: mgenzone@ufl.edu

---
