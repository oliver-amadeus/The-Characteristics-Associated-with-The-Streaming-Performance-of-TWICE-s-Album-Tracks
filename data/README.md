# Data Documentation

## Data Source

The dataset used in this project was manually compiled from [Kworb's Spotify statistics for TWICE](https://kworb.net/spotify/artist/7n2Ycct7Beij7Dj7meI4X0_songs.html).

Streaming observations were collected on **12 November 2026**, covering 124 tracks from all 11 TWICE full-length albums.

## Data Description

The manually compiled dataset contains information on:

- Track titles and associated albums.

- Release markets and album release dates.

- Track positions and classifications.

- Languages and song durations.

- Performer arrangements and member participation.

- Songwriting credits and member contributions.

- Cumulative and daily Spotify streaming figures.

Additional variables were created through data manipulation in R for the statistical analysis.

## Streaming Data Considerations

The streaming figures represent Kworb-reported Spotify statistics rather than independently verified, complete lifetime play counts provided directly by Spotify.

According to [Kworb's FAQ](https://kworb.net/faq.html), its Spotify streaming totals are derived from chart data. Consequently, the figures should be interpreted in accordance with Kworb's methodology when evaluating streaming performance.

All streaming observations were collected using the same reference date to maintain consistency across the dataset.

## Data Availability

The original CSV and XLSX files are intentionally excluded from this public repository.

The report and presentation contain the analysis, visualisations and findings derived from the manually compiled dataset.

For further information about the source, please refer to [Kworb](https://kworb.net/) and its [FAQ](https://kworb.net/faq.html).
