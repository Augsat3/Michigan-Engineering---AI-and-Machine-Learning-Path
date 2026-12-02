# Creating Cohorts of Songs
Exploratory data analysis and cluster analysis of the Rolling Stones songs available on Spotify. It cleans the song data, finds the albums with the most popular songs, studies how the audio features relate to popularity over time, and groups the songs into cohorts of similar songs to support song recommendations.


## Dataset
- `rolling_stones_spotify.csv`: 1,610 tracks from all Rolling Stones albums on Spotify (1964 to 2022) with name, album, release_date, track_number, id, uri, the audio features acousticness, danceability, energy, instrumentalness, liveness, loudness, speechiness, tempo and valence, plus popularity (0 to 100) and duration_ms.


## Project steps
Headings follow the task order of the problem statement.
1. STEP 1: Initial data inspection and data cleaning: missing values, data types, duplicates, irrelevant entries, erroneous entries and outliers
2. STEP 2: Refine the data for further processing
3. STEP 3: Perform exploratory data analysis and feature engineering: Feature Engineering (release year, decade, live flag and popular-song flag); the two albums to recommend; distributions of the song features; live vs studio; correlation with popularity overall, by release year and by decade; PCA and the significance of dimensionality reduction
4. STEP 4: Perform cluster analysis: elbow method, silhouette score and dendrogram to choose the number of clusters; K-means and Agglomerative clustering; cluster profiles


## Data cleaning
- No missing values and no values outside the ranges in the data dictionary
- `release_date` was stored as text; converted to a date with `pd.to_datetime` in 1.a.1 (all 1,610 values in year-month-day format, 0 failed)
- 6 exact content-identical copies (same song and features, different Spotify id) were removed in 1.a.2
- The 2021 "Tattoo You" release was renamed "Tattoo You (2021)" in 1.a.4 so it is not merged with the 1981 album
- In STEP 2, dropped `Unnamed: 0` (a saved row number), `uri` (same as `id`) and `id` (a Spotify reference, not a song feature)
- 96 remaining same-album repeats removed in STEP 2, keeping the most popular copy (102 repeated listings in total, including the 6 removed in 1.a.2)
- 13 spoken live introduction tracks removed in STEP 2 (not songs)
- Outliers (long live tracks, very short pieces, popularity 0) are real recordings and were kept without capping
- Result: 1,495 songs in 91 albums


## Albums to recommend
Popular song = popularity above 28 (the 75th percentile, top quarter of songs).

| Album | Songs | Popular songs | Avg popularity |
|---|---|---|---|
| Exile On Main Street (2010 Re-Mastered) | 18 | 18 | 44.17 |
| Exile On Main Street (Deluxe Version) | 28 | 14 | 29.96 |

Both are editions of the same 1972 album. The next different album is "Out Of Our Heads" (12 popular songs, average popularity 39.58).


## Cohorts of songs (K-means, 4 clusters on 10 standardised audio features)
| Cluster | Cohort | Songs | Avg popularity | Popular songs % | Live % |
|---|---|---|---|---|---|
| 0 | Instrumental-leaning upbeat studio tracks | 187 | 21.40 | 26.20 | 26.20 |
| 1 | Acoustic, mellow songs | 305 | 24.45 | 34.10 | 22.62 |
| 2 | Live, high-energy concert recordings | 502 | 18.37 | 8.76 | 91.63 |
| 3 | Upbeat, danceable studio rock | 501 | 23.17 | 29.34 | 16.37 |

4 clusters were chosen from the silhouette score (0.1788, almost equal to 0.1822 for 3 clusters) and the jump in the dendrogram merge distance from 34.26 to 42.96 when going from 4 to 3 clusters. K-means separated the songs better than Agglomerative clustering (silhouette 0.1788 against 0.1166).


## Key findings
- The catalogue is mostly high-energy, electric rock with vocals: 1,075 songs have energy above 0.7, and 1,037 have instrumentalness below 0.1. Liveness has two peaks, studio-like songs below 0.3 (632) and live songs above 0.8 (463).
- Popularity is low for most songs (median 20), and only 43 songs score 50 or more.
- All correlations with popularity are weak. Live recordings are less popular (correlation -0.258, and 8.33% popular against 34.61% for studio songs), and danceability is slightly positive (0.155).
- Over time, liveness is negative and danceability positive in every decade, while loudness changed from a positive link (1970s to 2010s) to a negative one in the 2020s (-0.20). These are associations in the data, not proven causes.
- PCA needs 6 of 10 components to keep 80% of the variance (84.02%), so the features are only partly redundant. PC1 (31.45%) separates live, intense songs (liveness correlation 0.760 with PC1) from danceable studio songs (danceability -0.709).


## Requirements
- Python 3.14
- pandas
- numpy
- matplotlib
- seaborn
- scikit-learn
- scipy (for the dendrogram)
- Jupyter / VS Code with the Jupyter extension
Install with: `pip install pandas numpy matplotlib seaborn scikit-learn scipy`

## How to run
1. Install: Requirements, Run pip command above
2. Place `rolling_stones_spotify.csv` in the same folder as the notebook.
3. Open the notebook in VS Code or Jupyter and choose Run All.


## Files
- `CreatingCohortsOfSongs_notebook.ipynb`: full analysis
- `rolling_stones_spotify.csv`: source data
- `1736848608_rolling_stones_spotify.zip`: source data (original zip)
- `1736848592_datadictionarycreatingcohortsofsongs.zip`: Data Dictionary
- `1736848576_creating_cohorts_of_songs_problem_statement.docx`: Problem Statement
