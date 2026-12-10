# TWICE Album Tracks: A Data Science Project

An R-based data science investigation exploring the characteristics associated with the Spotify streaming performance of tracks across all 11 TWICE full-length albums.

## Overview

TWICE (트와이스) is a South Korean girl group formed by JYP Entertainment in 2015. With releases across Korean and Japanese markets and songs in Korean, Japanese and English, their discography provides an interesting subject for exploring the relationship between musical characteristics and streaming performance.

This project applies Mathematics, Statistics and Data Science using R to investigate the characteristics associated with the streaming performance of TWICE's album tracks.

### Research Question

**What characteristics of TWICE's album tracks are associated with their streaming performance?**

## Dataset

The dataset comprises **124 tracks from all 11 TWICE full-length albums**, covering both Korean and Japanese releases.

The collected variables describe several aspects of each track, including:

- **Release characteristics:** Market, album release date, track position and track classification.

- **Musical characteristics:** Language and duration.

- **Performance characteristics:** Performing arrangement and number of members performing.

- **Songwriting characteristics:** Overall songwriter count and member songwriting contributions.

- **Streaming performance:** Cumulative streams and daily streams.

Streaming figures were manually compiled from [Kworb's Spotify statistics](https://kworb.net/spotify/artist/7n2Ycct7Beij7Dj7meI4X0_songs.html), with observations recorded on **12 November 2026**.

Additional variables were derived using R to facilitate statistical analysis, including album age, album-age-adjusted streaming rates and measures of performer and songwriting participation.

**Data availability:** The underlying manually compiled dataset is not distributed in this public repository. Further information about its source and collection is available in [`data/README.md`](data/README.md).

## Methodology

The investigation was conducted using R, incorporating data preparation, exploratory data analysis, statistical analysis and regression modelling.

The analysis examined relationships between track characteristics and streaming performance, with particular attention to track duration, track classification and release market.

Simple linear regression and multiple linear regression models were also compared to examine how different model specifications accounted for variation in streaming performance.

## Key Findings

The analysis identified several associations between track characteristics and streaming performance:

- **Track duration:** Shorter tracks had higher fitted streaming rates after accounting for track classification and release market.

- **Track classification:** Title tracks and singles generally exhibited higher streaming rates.

- **Release market:** Streaming performance differed between Korean and Japanese releases.

- **Regression modelling:** The multiple linear regression model explained a greater proportion of variation in streaming rates than the simple linear regression model.

These findings represent statistical associations and should not be interpreted as evidence of causal relationships.

## Limitations and Future Directions

The investigation was limited to selected full-length albums and a single streaming observation date. The use of album release dates as the reference for calculating streaming rates also does not fully account for individual tracks that were released as singles before their inclusion in an album.

Other limitations include overlapping track characteristics, potential dependencies between tracks from the same album, and imperfect model assumptions.

Future research could expand the dataset to include TWICE's EPs, mini-albums and standalone singles, collect streaming observations over multiple time points, incorporate additional explanatory variables, and use statistical models that account for album-level differences. Extending the investigation to other artists could also help determine whether the observed patterns are specific to TWICE or are shared more widely.

## Repository Structure

``` text
twice-album-tracks/
│
├── README.md
├── .gitignore
│
├── data/
│   └── README.md
│
├── report/
│   ├── twice-album-tracks.Rmd
│   └── twice-album-tracks.html
│
└── presentation/
    ├── twice-album-tracks-presentation.Rmd
    ├── twice-album-tracks-presentation.html
    ├── xaringan-themer.css
    └── presentation_files/
        └── Study of Love - All Members.jpg
```

## Reproducibility

The project uses R and R Markdown.

The R Markdown source files and rendered outputs are provided in this repository. However, the underlying dataset is not distributed publicly. Consequently, reproducing the complete analysis requires access to the original manually compiled dataset.

Relative file paths are used to facilitate reproduction across different environments once the required data are available.

## Acknowledgements

This project originated as a group project for the *Introduction to Data Science* course at The University of Edinburgh.

The dataset was manually compiled for this investigation. The project was completed collaboratively, with four group contributors anonymised at their request.

TWICE and their discography provided the subject of this investigation.

**Oliver Amadeus (Mathematics-ONCE)**

*Mathematics × TWICE × Data Science*
