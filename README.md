# NBA Fantasy Draft Steals & Busts Analyzer

A Python script that identifies the biggest steals and busts in Yahoo Fantasy Basketball by comparing players' Average Draft Position (ADP) against their actual performance.

## What is Yahoo Fantasy Basketball?

Yahoo Fantasy Basketball is a season-long competition where participants draft real NBA players to build their own fantasy team. Throughout the NBA season, your team earns points based on how your players perform in actual games.

**How Drafting Works:**
- Before the season starts, participants take turns selecting players in a snake draft
- Players are typically drafted based on their projected performance (Average Draft Position/ADP)
- Early draft picks are reserved for expected stars, while later rounds target sleepers and role players

**Why This Analysis Matters:**

Identifying steals and busts helps you:
- **Evaluate draft strategy** - See which late-round picks provided elite value
- **Plan for next season** - Identify undervalued players before others catch on
- **Understand player trends** - Spot which highly-drafted players are underperforming
- **Gain competitive edge** - Make smarter draft decisions based on actual performance data vs. hype

## Overview

This tool calculates a "value vs ADP" metric by comparing where players were drafted to how they're actually performing. A high positive value indicates a **steal** (drafted late, performing well), while a negative value indicates a **bust** (drafted early, underperforming).

## How It Works

1. **Loads Data**: Imports NBA player box scores and Yahoo ADP data
2. **Calculates Fantasy Points**: Uses Yahoo's scoring system:
   - Points: 1pt
   - Rebounds: 1.2pts
   - Assists: 1.5pts
   - Steals: 3pts
   - Blocks: 3pts
   - Turnovers: -1pt
3. **Aggregates Season Stats**: Computes total fantasy points and points per game
4. **Ranks Players**: Creates rankings based on both ADP and actual performance
5. **Identifies Value**: Subtracts performance rank from ADP rank to find steals and busts

## Requirements

```python
pandas
numpy
```

## Data Sources

- `PlayerStatistics.csv` - NBA player box scores (filtered for 2025-26 season)
- `nba-adp-All.csv` - Yahoo Fantasy average draft positions

## Usage

Must install the following datasets and place them in the same folder as the script:
1. Kaggle NBA Dataset - Box Scores & Stats, 1947 - Today [https://www.kaggle.com/datasets/eoinamoore/historical-nba-data-and-player-box-scores]
2. Yahoo Average Draft Position Dataset (located within github repository)

Then simply run the script to see:

- **Top 10 Steals**: Players massively outperforming their draft position
- **Top 10 Busts**: Players significantly underperforming their draft position

Filters out players with fewer than 10 games played for statistical reliability.