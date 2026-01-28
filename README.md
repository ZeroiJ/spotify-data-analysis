# Spotify Music Data Analysis

An exploratory data analysis project investigating audio feature relationships and popularity drivers across 114,000 Spotify tracks.

## Project Structure

```
├── data/
│   └── dataset.csv                       # 114,000 tracks with 20 features
├── notebooks/
│   ├── popularity_analysis/
│   │   └── popularity_analysis.ipynb     # Popularity drivers analysis
│   ├── audio_feature_analysis/
│   │   └── audio_feature_analysis.ipynb  # Audio feature relationships
│   └── genre_comparison/
│       └── genre_comparison.ipynb        # Cross-genre analysis
│   └── special_patterns/
│       └── special_patterns.ipynb        # Special patterns analysis
├── visualizations/
│   ├── popularity_analysis/              # 9 visualizations
│   ├── audio_feature_analysis/           # 9 visualizations
│   ├── genre_comparison/                 # 9 visualizations
│   └── special_patterns/                 # 9 visualizations
├── README.md
└── requirements.txt
```

## Dataset

**114,000 Spotify tracks** with audio features including:
- Danceability, Energy, Loudness, Acousticness, Valence, Tempo
- Popularity scores (0-100)
- Genre classifications, Explicit content flags

## Analysis Overview

### Notebook 1: Popularity Analysis
- Audio feature correlations with popularity
- Explicit vs non-explicit track performance
- Genre distribution in high-popularity tracks

### Notebook 2: Audio Feature Analysis
- Danceability predictors (tempo, energy, valence)
- Energy-loudness relationship
- Acousticness-energy correlation

### Notebook 3: Genre Comparison
- Happiest/saddest genres by valence
- Rock vs Pop vs Hip-Hop audio profiles
- Track duration patterns across genres

### Notebook 4: Special Patterns
- \"Sad song\" profile (low valence + low energy + high acousticness)
- Live track characteristics (liveness > 0.8)
- Speechiness distribution (rap/spoken vs pure music)

## Key Findings

### Popularity Drivers
| Feature | Correlation | Insight |
|---------|-------------|---------|
| Loudness | +0.050 | Louder tracks slightly more popular |
| Instrumentalness | -0.095 | Vocal tracks outperform instrumental |
| Explicit | +3.5 pts | Explicit tracks average higher popularity |

**Top Genres (Popularity ≥70)**: Pop, Dance, Electro, K-pop, House

### Audio Feature Relationships
| Relationship | Correlation | Finding |
|--------------|-------------|---------|
| Energy ↔ Loudness | +0.80 | Strong positive - high energy = louder |
| Acousticness ↔ Energy | -0.66 | Strong negative - acoustic = lower energy |
| Tempo ↔ Danceability | ~0 | No correlation - tempo alone ≠ danceable |

**Danceability Formula**: Valence (positivity) is the strongest predictor, not tempo.

### Genre Comparison
| Finding | Insight |
|---------|---------|
| Happiest Genre | Pop-film, K-pop with highest avg valence |
| Saddest Genre | Classical, ambient with lowest avg valence |
| Longest Tracks | Classical, opera averaging 4+ minutes |
| Hip-Hop Profile | High speechiness, moderate energy |
| Rock Profile | High energy, moderate acousticness |

### Special Patterns
| Pattern | Finding |
|---------|---------|
| Sad Song Profile | Low valence + low energy + high acousticness forms distinct cluster |
| Sad Song Genres | Classical, ambient, acoustic have highest concentration |
| Live Tracks | Small % of catalog, tend to be longer duration |
| Speechiness | Vast majority music-dominant; hip-hop/rap highest speechiness |

## Tech Stack

- **Python 3.10+**
- pandas, numpy, matplotlib, seaborn, scipy
- Jupyter Notebooks

## Quick Start

```bash
pip install -r requirements.txt

# Run notebooks
jupyter notebook notebooks/popularity_analysis/popularity_analysis.ipynb
jupyter notebook notebooks/audio_feature_analysis/audio_feature_analysis.ipynb
jupyter notebook notebooks/genre_comparison/genre_comparison.ipynb
jupyter notebook notebooks/special_patterns/special_patterns.ipynb
```

## Visualizations

36 total visualizations across four notebooks:
- Correlation heatmaps and bar charts
- Scatter plots with regression lines
- Violin plots and box plots
- Hexbin density plots and KDE contours
- Joint plots with marginal distributions
- Radar charts for multi-feature comparison
- 3D scatter plots for multi-dimensional patterns
