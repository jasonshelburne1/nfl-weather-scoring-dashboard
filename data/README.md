# Data

Raw data files are not included in this repository. To run the notebook, download the files below and place them in this `data/` folder.

## Required Files

| File | Source | Contents |
|---|---|---|
| `games.csv` | [Tom Bliss, NFL game weather and stadium datasets](https://www.kaggle.com/datasets/tombliss/weather-data) | Game ID, season, stadium name, and start and end times (2000–2020) |
| `games_weather.csv` | Same Kaggle dataset | Hourly weather near each stadium: temperature, wind, humidity, pressure, precipitation, and conditions |
| `stadium_coordinates.csv` | Same Kaggle dataset | Stadium latitude, longitude, roof type, and field orientation |

## nflverse Data

Game results and team-level statistics come from [nflverse](https://nflverse.com) (CC-BY 4.0). The notebook downloads them automatically through the `nflreadpy` package, so you don't need to add any files for this part. An internet connection is required the first time you run it.

## Expected Folder Layout

```
data/
├── README.md
├── games.csv
├── games_weather.csv
└── stadium_coordinates.csv
```

## Generated File

Running the notebook also creates `nfl_games_combined.csv` (one row per game, 5,537 games) in the folder you run it from. It is regenerated each time, so it is not included here.

## Licenses

Each dataset keeps its own license. Check the license on the Kaggle page before redistributing any of the Bliss files. nflverse data requires attribution under CC-BY 4.0.
