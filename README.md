# What Makes a Song Popular on Spotify? A Power BI Dashboard

![Dashboard overview](dashboard/overview.png)

An interactive five-page **Power BI** report that asks one question: **what makes a song popular on Spotify?** It combines a catalogue of about 114,000 tracks (genre, audio features, popularity) with the most-streamed songs of 2023 (streams, artists), and looks at genre, audio features, artists, explicit lyrics, featured artists and hit songs.

I built this project with a team of four for the Data Visualization course at the Faculty of Computer and Data Sciences, Alexandria University.

## Contents
- [Main question](#main-question)
- [Dashboard pages](#dashboard-pages)
- [Key findings](#key-findings)
- [Data sources](#data-sources)
- [Data cleaning (Power Query)](#data-cleaning-power-query)
- [Data model](#data-model)
- [DAX measures](#dax-measures)
- [Interactivity](#interactivity)
- [Repository structure](#repository-structure)
- [How to open the report](#how-to-open-the-report)
- [Limitations](#limitations)

## Main question

Which things (genre, audio features, artist, explicit lyrics, featured artists) go together with higher popularity and more streams? Success is measured two ways:

- **Popularity**: Spotify's score from 0 to 100 for each track.
- **Streams**: the total number of plays, available for the most-streamed songs only.

## Dashboard pages

| Page | Question it answers | Main visuals |
|---|---|---|
| **1. Overview and Genres** | Which genres have the most songs and the highest average popularity? | KPI cards, treemap, bar chart, ranking table, Genre and Lyrics Type slicers |
| **2. Audio Features** | How are danceability, energy, valence, tempo and acousticness linked to popularity? | Correlation bars, popularity-band chart, genre scatter plot, matrix, feature selector |
| **3. Artists** | Who are the top 10 artists by streams and by hits? Do a few artists get most streams? | Top-10 bar charts, Pareto line, solo vs featured pie, track table, Artist and Release Year slicers |
| **4. Explicit and Featured** | Do explicit songs or songs with featured artists do better? | Column charts, gauge, decomposition tree, comparison table |
| **5. Hit Songs** | How is a typical top-100 song different from an average song? | Top-N What-If slider, comparison bars, release-year chart, scatter plot, ranked table |

The report uses one dark theme with Spotify-green accents, a navigation rail on every page, and chart titles that state the finding.

## Key findings

1. **Genre matters, genre size does not.** The 114 genres all hold about 1,000 songs, yet average popularity ranges widely: pop-film (59.3), k-pop (57.0), chill (53.7), sad (52.4) and grunge (49.6) lead, against a catalogue average of 33.2.
2. **Audio features barely explain popularity.** All five correlations with popularity are below 0.05 in absolute value (danceability +0.035, tempo +0.013, energy +0.001, acousticness -0.025, valence -0.041).
3. **A few artists take a large share of streams.** The 952 streamed songs total 489 billion streams. The Weeknd (22 bn), Bad Bunny (15 bn) and Ed Sheeran (15 bn) lead; the top 10 artists hold about 24% of all streams. Taylor Swift has the most songs in the list (36).
4. **Explicit lyrics help a little.** Explicit songs (8.6% of unique songs) average about 3.5 popularity points more than clean songs. Featured and solo songs have almost the same popularity (33.7 vs 33.1), and featured songs get about 24.8% fewer streams per song.
5. **A hit sounds much like an average song.** For the top 100 most-streamed songs, danceability is slightly lower (0.63 vs 0.67); energy, valence and acousticness match the average. 72 of the top 100 were released between 2012 and 2021.

**Answer:** in this data, what a song sounds like explains almost nothing about its popularity. Genre, the artist behind it and, mildly, explicit lyrics show more.

## Data sources

| Source | What it provides | Rows | Link |
|---|---|---|---|
| **Spotify Tracks Dataset** (Kaggle) | Track, artists, genre, popularity, explicit flag, duration, audio features | 114,000 (113,999 after cleaning); 89,740 unique tracks; 114 genres | https://www.kaggle.com/datasets/maharshipandya/-spotify-tracks-dataset |
| **Most Streamed Spotify Songs 2023** (Kaggle) | Streams, artist count, release year, playlist and chart counts, audio features | 953 in the file; 952 with a valid stream count; 489,458,828,542 streams | https://www.kaggle.com/datasets/nelgiriyewithana/top-spotify-songs-2023 |

Download both CSV files into the [`data/`](data) folder (see [`data/README.md`](data/README.md)). The two datasets share no ID, so they are joined by cleaned song title and main artist. **306 of 952 streamed songs (32.1%) match.**

## Data cleaning (Power Query)

1. **Tracks file:** removed the unnamed index column and the one row with a missing track name (114,000 to 113,999 rows); set data types.
2. **Genre rows kept on purpose:** 16,641 tracks appear in more than one genre. One row per track-in-genre is kept so genre analysis stays correct, and unique songs are counted with a distinct count on `track_id`.
3. **Streams file:** opened with Windows-1252 encoding; `streams` converted to a whole number; one corrupted row with text in the streams column has no valid stream count (952 usable songs).
4. **Same scale:** audio features in the streams file (0 to 100) divided by 100 to match the tracks file (0 to 1).
5. **Text keys:** trimmed, lowercased, removed punctuation and "feat." suffixes, and took the first listed artist as the main artist (`ArtistKey`).
6. **Calculated columns:** `ExplicitLabel` (Explicit / Clean), `FeatureLabel` (Solo / Featured), `PopularityBand` (0-20 to 81-100, with sort order) and a danceability band.
7. **Dimension tables:** `Dim_Artist`, `Dim_Genre`, `Dim_Year`, `Dim_PopularityBand`.
8. **Join:** left outer merge of the streams file with a de-duplicated list of tracks, so no streaming row is lost.

Known issues kept and disclosed: 157 tracks with tempo or duration of zero were not removed, and one song title keeps an encoding glitch from the source file.

## Data model

A star schema with two fact tables sharing conformed dimensions.

![Data model](dashboard/data_model.png)

| Table | Type | Role |
|---|---|---|
| `Fact_Tracks` | Fact | One row per track in a genre (113,999 rows): popularity, explicit flag, audio features |
| `Fact_Streams` | Fact | Most-streamed songs: streams, artist count, release year, plus popularity, explicit flag and genre for matched songs |
| `Dim_Artist`, `Dim_Genre`, `Dim_Year`, `Dim_PopularityBand` | Dimensions | Shared filters for both fact tables |
| `HitThreshold`, `FeatureSelector`, `HitFeatureList` | Parameters | Top-N What-If slider and feature pickers |
| `_Measures` | Measures | All DAX measures, organised by page |

Every dimension-to-fact relationship is one-to-many with a single filter direction.

## DAX measures

All 49 measures live in the `_Measures` table. Click a page to see them. The correlation measures compute Pearson's r by hand, because DAX has no built-in correlation function. `Genre Popularity Rank`, `Artist Rank` and `Song Stream Rank` are the ranking measures; `Cumulative Artist Streams` is the running total behind the Pareto chart.

<details>
<summary><b>Page 1: Overview and Genres</b> (9 measures)</summary>

**Unique Songs**: Counts each song once, even if listed under several genres.

```dax
Unique Songs = DISTINCTCOUNT(Fact_Tracks[track_id])
```

**Track-Genre Entries**: Number of track-in-genre rows (songs per genre).

```dax
Track-Genre Entries = COUNTROWS(Fact_Tracks)
```

**Number of Genres**: KPI card.

```dax
Number of Genres = DISTINCTCOUNT(Dim_Genre[track_genre])
```

**Avg Popularity**: Main success measure, reused on most pages.

```dax
Avg Popularity = AVERAGE(Fact_Tracks[popularity])
```

**Overall Avg Popularity**: Catalogue-wide average, ignoring the genre filter.

```dax
Overall Avg Popularity = CALCULATE([Avg Popularity], ALL(Dim_Genre))
```

**Vs Overall Avg**: Genre average minus catalogue average (green or red in the table).

```dax
Vs Overall Avg = [Avg Popularity] - [Overall Avg Popularity]
```

**Genre Popularity Rank**: Ranks genres by average popularity (ranking measure).

```dax
Genre Popularity Rank = RANKX(ALL(Dim_Genre[track_genre]), [Avg Popularity], , DESC, Dense)
```

**Share of Songs %**: Each genre's share of all entries.

```dax
Share of Songs % = DIVIDE([Track-Genre Entries], CALCULATE([Track-Genre Entries], ALL(Dim_Genre)))
```

**Zero-Popularity %**: Share of tracks with popularity 0 (a data-quality indicator).

```dax
Zero-Popularity % = DIVIDE(CALCULATE(COUNTROWS(Fact_Tracks), Fact_Tracks[popularity] = 0), COUNTROWS(Fact_Tracks))
```

</details>

<details>
<summary><b>Page 2: Audio Features and Correlation</b> (8 measures)</summary>

**Danceability Corr**: Correlation between danceability and popularity.

```dax
Danceability Corr = VAR T = FILTER(Fact_Tracks, NOT ISBLANK(Fact_Tracks[danceability]) && NOT ISBLANK(Fact_Tracks[popularity]))
VAR N = COUNTROWS(T)
VAR MeanX = AVERAGEX(T, Fact_Tracks[danceability])
VAR MeanY = AVERAGEX(T, Fact_Tracks[popularity])
RETURN DIVIDE(SUMX(T, (Fact_Tracks[danceability] - MeanX) * (Fact_Tracks[popularity] - MeanY)),
  SQRT(SUMX(T, (Fact_Tracks[danceability] - MeanX)^2) * SUMX(T, (Fact_Tracks[popularity] - MeanY)^2)))
```

**Energy Corr**: Same logic for energy.

```dax
Energy Corr = VAR T = FILTER(Fact_Tracks, NOT ISBLANK(Fact_Tracks[energy]) && NOT ISBLANK(Fact_Tracks[popularity]))
VAR MeanX = AVERAGEX(T, Fact_Tracks[energy])
VAR MeanY = AVERAGEX(T, Fact_Tracks[popularity])
RETURN DIVIDE(SUMX(T, (Fact_Tracks[energy] - MeanX) * (Fact_Tracks[popularity] - MeanY)),
  SQRT(SUMX(T, (Fact_Tracks[energy] - MeanX)^2) * SUMX(T, (Fact_Tracks[popularity] - MeanY)^2)))
```

**Valence Corr**: Same logic for valence.

```dax
Valence Corr = VAR T = FILTER(Fact_Tracks, NOT ISBLANK(Fact_Tracks[valence]) && NOT ISBLANK(Fact_Tracks[popularity]))
VAR MeanX = AVERAGEX(T, Fact_Tracks[valence])
VAR MeanY = AVERAGEX(T, Fact_Tracks[popularity])
RETURN DIVIDE(SUMX(T, (Fact_Tracks[valence] - MeanX) * (Fact_Tracks[popularity] - MeanY)),
  SQRT(SUMX(T, (Fact_Tracks[valence] - MeanX)^2) * SUMX(T, (Fact_Tracks[popularity] - MeanY)^2)))
```

**Acousticness Corr**: Same logic for acousticness.

```dax
Acousticness Corr = VAR T = FILTER(Fact_Tracks, NOT ISBLANK(Fact_Tracks[acousticness]) && NOT ISBLANK(Fact_Tracks[popularity]))
VAR MeanX = AVERAGEX(T, Fact_Tracks[acousticness])
VAR MeanY = AVERAGEX(T, Fact_Tracks[popularity])
RETURN DIVIDE(SUMX(T, (Fact_Tracks[acousticness] - MeanX) * (Fact_Tracks[popularity] - MeanY)),
  SQRT(SUMX(T, (Fact_Tracks[acousticness] - MeanX)^2) * SUMX(T, (Fact_Tracks[popularity] - MeanY)^2)))
```

**Tempo Corr**: Same logic for tempo.

```dax
Tempo Corr = VAR T = FILTER(Fact_Tracks, NOT ISBLANK(Fact_Tracks[tempo]) && NOT ISBLANK(Fact_Tracks[popularity]))
VAR MeanX = AVERAGEX(T, Fact_Tracks[tempo])
VAR MeanY = AVERAGEX(T, Fact_Tracks[popularity])
RETURN DIVIDE(SUMX(T, (Fact_Tracks[tempo] - MeanX) * (Fact_Tracks[popularity] - MeanY)),
  SQRT(SUMX(T, (Fact_Tracks[tempo] - MeanX)^2) * SUMX(T, (Fact_Tracks[popularity] - MeanY)^2)))
```

**Selected Feature Value**: Average of the feature chosen in the slicer.

```dax
Selected Feature Value = SWITCH(SELECTEDVALUE(FeatureSelector[FeatureName], "Danceability"),
  "Danceability", AVERAGE(Fact_Tracks[danceability]), "Energy", AVERAGE(Fact_Tracks[energy]),
  "Valence", AVERAGE(Fact_Tracks[valence]), "Acousticness", AVERAGE(Fact_Tracks[acousticness]),
  "Tempo", AVERAGE(Fact_Tracks[tempo]))
```

**Selected Feature Corr**: Correlation of the feature chosen in the slicer.

```dax
Selected Feature Corr = SWITCH(SELECTEDVALUE(FeatureSelector[FeatureName], "Danceability"),
  "Danceability", [Danceability Corr], "Energy", [Energy Corr], "Valence", [Valence Corr],
  "Acousticness", [Acousticness Corr], "Tempo", [Tempo Corr])
```

**Correlation Strength**: Turns r into plain words for the reader.

```dax
Correlation Strength = VAR R = ABS([Selected Feature Corr])
RETURN IF(R < 0.1, "Negligible / Very Weak", IF(R < 0.3, "Weak", IF(R < 0.5, "Moderate", "Strong")))
```

</details>

<details>
<summary><b>Page 3: Artist Performance, Pareto and Track Detail</b> (6 measures)</summary>

**Total Streams**: Base measure for all stream totals.

```dax
Total Streams = SUM(Fact_Streams[streams])
```

**Artist Song Count**: Number of hits (songs in the list) per artist.

```dax
Artist Song Count = COUNTROWS(Fact_Streams)
```

**Artist Rank**: Ranks artists by total streams (ranking measure).

```dax
Artist Rank = RANKX(ALL(Dim_Artist[ArtistName]), [Total Streams], , DESC, Dense)
```

**Cumulative Artist Streams**: Running total: streams of this artist plus every artist ranked above.

```dax
Cumulative Artist Streams = VAR CurrentStreams = [Total Streams]
RETURN CALCULATE([Total Streams], FILTER(ALL(Dim_Artist[ArtistName]), [Total Streams] >= CurrentStreams))
```

**Pareto Cumulative %**: Running total as a share of all streams (the Pareto line).

```dax
Pareto Cumulative % = DIVIDE([Cumulative Artist Streams], CALCULATE([Total Streams], ALL(Dim_Artist)))
```

**Top 10 Share of Streams**: Share of all streams held by the 10 biggest artists.

```dax
Top 10 Share of Streams = DIVIDE(CALCULATE([Total Streams], TOPN(10, ALL(Dim_Artist[ArtistName]), [Total Streams], DESC)),
  CALCULATE([Total Streams], ALL(Dim_Artist)))
```

</details>

<details>
<summary><b>Page 4: Explicit Content and Featured Collaborations</b> (8 measures)</summary>

**Explicit Share %**: Share of unique songs that are explicit.

```dax
Explicit Share % = DIVIDE(CALCULATE([Unique Songs], Fact_Tracks[ExplicitLabel] = "Explicit"), [Unique Songs])
```

**Avg Popularity Explicit**: Average popularity of explicit songs.

```dax
Avg Popularity Explicit = CALCULATE([Avg Popularity], Fact_Tracks[ExplicitLabel] = "Explicit")
```

**Avg Popularity Clean**: Average popularity of clean songs.

```dax
Avg Popularity Clean = CALCULATE([Avg Popularity], Fact_Tracks[ExplicitLabel] = "Clean")
```

**Popularity Gap (Explicit vs Clean)**: Difference in points.

```dax
Popularity Gap (Explicit vs Clean) = [Avg Popularity Explicit] - [Avg Popularity Clean]
```

**Avg Popularity Featured**: Average popularity of featured songs.

```dax
Avg Popularity Featured = CALCULATE([Avg Popularity], Fact_Tracks[FeatureLabel] = "Featured")
```

**Avg Popularity Solo**: Average popularity of solo songs.

```dax
Avg Popularity Solo = CALCULATE([Avg Popularity], Fact_Tracks[FeatureLabel] = "Solo")
```

**Avg Streams per Track**: Average streams per streamed song.

```dax
Avg Streams per Track = AVERAGE(Fact_Streams[streams])
```

**Streams Gap % (Featured vs Solo)**: How much more or fewer streams featured songs get than solo songs.

```dax
Streams Gap % (Featured vs Solo) = DIVIDE(CALCULATE([Avg Streams per Track], Fact_Streams[FeatureLabel] = "Featured")
  - CALCULATE([Avg Streams per Track], Fact_Streams[FeatureLabel] = "Solo"),
  CALCULATE([Avg Streams per Track], Fact_Streams[FeatureLabel] = "Solo"))
```

</details>

<details>
<summary><b>Page 5: What-If Hit Threshold and Audio Comparison</b> (18 measures)</summary>

**HitThreshold Value**: Reads the Top-N slider (default 100).

```dax
HitThreshold Value = SELECTEDVALUE(HitThreshold[HitThreshold], 100)
```

**Song Stream Rank**: Ranks every song by streams (ranking measure).

```dax
Song Stream Rank = RANKX(ALL(Fact_Streams), Fact_Streams[streams], , DESC, Dense)
```

**Hit Songs Included**: How many songs fall inside the threshold.

```dax
Hit Songs Included = CALCULATE(COUNTROWS(Fact_Streams), FILTER(ALL(Fact_Streams), [Song Stream Rank] <= [HitThreshold Value]))
```

**TopN Hit Count**: Hit count within the current filter.

```dax
TopN Hit Count = CALCULATE(COUNTROWS(Fact_Streams), FILTER(Fact_Streams, [Song Stream Rank] <= [HitThreshold Value]))
```

**TopN Danceability**: Average danceability of the Top-N most-streamed songs.

```dax
TopN Danceability = CALCULATE(AVERAGE(Fact_Streams[danceability]), FILTER(ALL(Fact_Streams), [Song Stream Rank] <= [HitThreshold Value]))
```

**All Danceability (Streams)**: Baseline: average across all streamed songs.

```dax
All Danceability (Streams) = CALCULATE(AVERAGE(Fact_Streams[danceability]), ALL(Fact_Streams))
```

**Diff Danceability**: Top-N minus baseline.

```dax
Diff Danceability = [TopN Danceability] - [All Danceability (Streams)]
```

**TopN Energy**: Average energy of the Top-N most-streamed songs.

```dax
TopN Energy = CALCULATE(AVERAGE(Fact_Streams[energy]), FILTER(ALL(Fact_Streams), [Song Stream Rank] <= [HitThreshold Value]))
```

**All Energy (Streams)**: Baseline: average across all streamed songs.

```dax
All Energy (Streams) = CALCULATE(AVERAGE(Fact_Streams[energy]), ALL(Fact_Streams))
```

**Diff Energy**: Top-N minus baseline.

```dax
Diff Energy = [TopN Energy] - [All Energy (Streams)]
```

**TopN Valence**: Average valence of the Top-N most-streamed songs.

```dax
TopN Valence = CALCULATE(AVERAGE(Fact_Streams[valence]), FILTER(ALL(Fact_Streams), [Song Stream Rank] <= [HitThreshold Value]))
```

**All Valence (Streams)**: Baseline: average across all streamed songs.

```dax
All Valence (Streams) = CALCULATE(AVERAGE(Fact_Streams[valence]), ALL(Fact_Streams))
```

**Diff Valence**: Top-N minus baseline.

```dax
Diff Valence = [TopN Valence] - [All Valence (Streams)]
```

**TopN Acousticness**: Average acousticness of the Top-N most-streamed songs.

```dax
TopN Acousticness = CALCULATE(AVERAGE(Fact_Streams[acousticness]), FILTER(ALL(Fact_Streams), [Song Stream Rank] <= [HitThreshold Value]))
```

**All Acousticness (Streams)**: Baseline: average across all streamed songs.

```dax
All Acousticness (Streams) = CALCULATE(AVERAGE(Fact_Streams[acousticness]), ALL(Fact_Streams))
```

**Diff Acousticness**: Top-N minus baseline.

```dax
Diff Acousticness = [TopN Acousticness] - [All Acousticness (Streams)]
```

**TopN Feature Avg**: Top-N average of the feature chosen in the slicer.

```dax
TopN Feature Avg = SWITCH(SELECTEDVALUE(HitFeatureList[Feature]), "Danceability", [TopN Danceability], "Energy", [TopN Energy],
  "Valence", [TopN Valence], "Acousticness", [TopN Acousticness])
```

**All Songs Feature Avg**: Baseline average of the feature chosen in the slicer.

```dax
All Songs Feature Avg = SWITCH(SELECTEDVALUE(HitFeatureList[Feature]), "Danceability", [All Danceability (Streams)], "Energy", [All Energy (Streams)],
  "Valence", [All Valence (Streams)], "Acousticness", [All Acousticness (Streams)])
```

</details>


## Interactivity

- **Slicers:** Genre, Lyrics Type, Audio Feature, Popularity Band, Artist, Release Year, Track Type and a Top-N What-If slider.
- **Drill-through:** a hidden *Track Detail* page, opened from the Artists page.
- **Custom tooltip:** a *Genre Tooltip* page shown when hovering over genre visuals.
- **Navigation buttons and bookmarks** for moving between pages and views.

## Repository structure

```
.
├── README.md
├── data/
│   ├── README.md               download instructions for the two datasets
│   ├── dataset.csv             add: Spotify Tracks Dataset
│   └── spotify-2023.csv        add: Most Streamed Spotify Songs 2023
└── dashboard/
    ├── Spotify_PowerBI.pbix    add: the Power BI report
    ├── Spotify_Dashboard.pdf   export of all dashboard pages
    ├── data_model.png          star schema (model view)
    └── overview.png            screenshot of the Overview page
```

## How to open the report

1. Install [Power BI Desktop](https://www.microsoft.com/power-platform/products/power-bi/desktop) (Windows).
2. Download the two datasets into `data/` (see above).
3. Open `dashboard/Spotify_PowerBI.pbix`.
4. If Power BI cannot find the files, go to **Home → Transform data → Data source settings**, point both sources to your local `data/` folder, then **Refresh**.
5. Don't forget to import the theme file from the folder dashboard if needed (View - import theme - select the spotify theme json file)

## Limitations

- **Only 32.1% of streamed songs match the tracks file**, because the tracks file is a sample and not all of Spotify. Stream totals and rankings use the streams file directly, so unmatched songs are never dropped, but explicit-vs-streams comparisons that rely on the join rest on 306 songs.
- **The genre sample is artificial:** every genre has about 1,000 songs by construction, so counts say nothing about real genre size.
- **Popularity is a snapshot** that favours recent plays, so older classics can score low despite billions of streams; 14.1% of entries score zero.
- **Survivorship bias:** the streams file lists only the most-streamed songs of 2023.
- **Songs in several genres** appear once per genre, so genre averages count a song in each of its genres.
- **Artist credit:** each song is credited to its first listed artist, and "featured" is defined slightly differently in the two files.
- **Correlation is not causation.**

## Data credits

Both datasets come from Kaggle (links above). Please check each dataset's Kaggle page for its licence and terms.
