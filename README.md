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

## 🚀 Getting Started

### 1. Clone the repository
```bash
git clone https://github.com/your-username/spotify-youtube-eda.git
cd spotify-youtube-eda
```

### 2. Install dependencies
```bash
pip install pandas numpy seaborn matplotlib
```

### 3. Download the dataset
Download the dataset from [Kaggle](https://www.kaggle.com/datasets/mohammadanalytics/youtube-spotify) and place the CSV at:
```
data/Spotify_Youtube Dataset.csv
```
Then update the path in the notebook's loading cell accordingly.

### 4. Run the notebook
```bash
jupyter notebook spotify-youtube.ipynb
```

---

## 📁 Project Structure

```
spotify-youtube-eda/
│
├── spotify-youtube.ipynb     # Main analysis notebook
├── data/
│   └── Spotify_Youtube Dataset.csv
└── README.md
```

---

## 📈 Key Insights

- **Streams and views are strongly correlated** with likes, as confirmed by the heatmap.
- **Single** is the dominant album type on Spotify by track count.
- **Like-to-view ratio** reveals tracks with highly engaged audiences that may not top the raw view charts.
- **Danceability** clusters heavily in a few "Greatest Hits"-style albums.

---

## 📄 License

This project is for educational and portfolio purposes. Dataset credit goes to the original uploader on Kaggle.
