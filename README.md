# 🎵 Spotify & YouTube EDA

Exploratory Data Analysis of music tracks across Spotify and YouTube — uncovering listening patterns, engagement metrics, and audio features using Python.

---

## 📌 Overview

This project analyses a combined Spotify & YouTube dataset to answer key questions about artist popularity, track performance, album types, and audience engagement. The notebook covers end-to-end EDA: data cleaning, aggregation, and visualisation.

---

## 📊 Questions Explored

| # | Question |
|---|----------|
| 1 | Which **Top 10 Artists** have the highest total YouTube views? |
| 2 | Which **Top 10 Tracks** have the most Spotify streams? |
| 3 | What are the most common **Album Types** on Spotify? |
| 4 | How do average **Views, Likes, and Comments** compare across album types? |
| 5 | Which **Top 5 YouTube Channels** have the most views? |
| 6 | What is the **single most-viewed track** on YouTube? |
| 7 | Which tracks have the highest and lowest **Like-to-View ratio** on YouTube? |
| 8 | Which **Albums** contain tracks with the highest total danceability? |
| 9 | What is the **correlation** between Views, Likes, Comments, and Streams? |

---

## 🗂️ Dataset

**Source:** [Spotify & YouTube Dataset – Kaggle](https://www.kaggle.com/datasets/mohammadanalytics/youtube-spotify)

The dataset combines track-level metadata from both platforms, including:

| Column | Description |
|--------|-------------|
| `Artist` | Artist name |
| `Track` | Track title |
| `Album` | Album name |
| `Album_type` | Album / Single / Compilation |
| `Stream` | Spotify stream count |
| `Views` | YouTube view count |
| `Likes` | YouTube likes |
| `Comments` | YouTube comment count |
| `Channel` | YouTube channel name |
| `Danceability` | Spotify audio feature (0–1) |

> Columns `Unnamed: 0`, `Url_spotify`, and `Url_youtube` are dropped during cleaning.

---

## 🧹 Data Cleaning Steps

- Dropped irrelevant/URL columns
- Filled missing `Likes` and `Comments` with `0`
- Dropped remaining rows with null values
- Verified no nulls remain before analysis

---

## 🛠️ Tech Stack

| Tool | Purpose |
|------|---------|
| `pandas` | Data loading, cleaning, aggregation |
| `numpy` | Numerical operations |
| `seaborn` | Statistical visualisations |
| `matplotlib` | Plotting and customisation |

---


## 📈 Key Insights

- **Streams and views are strongly correlated** with likes, as confirmed by the heatmap.
- **Single** is the dominant album type on Spotify by track count.
- **Like-to-view ratio** reveals tracks with highly engaged audiences that may not top the raw view charts.
- **Danceability** clusters heavily in a few "Greatest Hits"-style albums.

---
