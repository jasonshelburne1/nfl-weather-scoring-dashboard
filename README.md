# NFL Stadiums, Weather, and Scoring

An interactive dashboard and regression analysis of how wind, rain, and snow
relate to NFL scoring and offensive play style across 5,537 games (2000–2020).

<img width="778" height="723" alt="image" src="https://github.com/user-attachments/assets/38385983-fea0-43b4-a39a-3439d8457c6d" />

## Key Findings

- **Scoring:** Indoor games averaged about 47.0 total points, compared with
  43.6 in clear weather, 42.4 in snow, and 41.1 in rain.
- **Wind:** Controlling for team and season, each additional 10 mph of wind
  was associated with about 14.09 fewer passing yards and about 4.04 more
  rushing yards per team (*p* < .001).
- **Rain and snow:** Rain was associated with about 15.46 fewer passing yards
  per team (*p* < .001). Rain and snow were both associated with more rushing
  yards.
- **Caveat:** These are associations, not proof that weather causes the
  changes. Snow estimates rest on only 70 games and are imprecise.

## The Dashboard

Built with Dash and Plotly. It has four interactive components:

1. **Stadium map:** average game-time temperature by stadium, with a season
   range slider (2000–2020).
2. **Results by game conditions:** Indoor, Clear, Rain, and Snow games, with a
   dropdown for total points, passing yards, rushing yards, or pass rate.
3. **Play style by wind speed:** passing vs. rushing yards or pass rate across
   five wind-speed categories.
4. **Team explorer:** compare any team's pass rate, passing yards, or rushing
   yards with the league average across wind speeds.

Charts show group means with approximate 95% confidence intervals and sample
sizes.

## Data

| Source | Used for |
|---|---|
| [nflverse](https://nflverse.com) (CC-BY 4.0), via `nflreadpy` | Game results and team-level statistics |
| [Tom Bliss, NFL game weather and stadium datasets](https://www.kaggle.com/datasets/tombliss/weather-data) | Hourly weather, stadium coordinates, roof types |

- 5,593 games merged; 5,537 matched to stadium and weather data (99.0%)
- 22,187 hourly weather observations aggregated to the game level
- 11,054 team-game observations from 5,535 games

Raw data files are not included in this repo. Download the Bliss files from
Kaggle and place them in a `data/` folder (see
[Run It Locally](#run-it-locally)). Each dataset keeps its own license.

## Method

- Merged game, weather, and stadium data using game IDs, stadium names, and
  seasons.
- Treated dome and closed-roof games as "Indoor," since outdoor weather does
  not describe conditions inside.
- Estimated OLS regressions for pass rate, passing yards, rushing yards, and
  turnovers using wind, temperature, and precipitation type, with team and
  season fixed effects and standard errors clustered by game.
- The dashboard shows descriptive averages. The regressions, which use
  outdoor games only, are reported in the write-up.

## Limitations

- Findings are associations. Team quality, opponent, and game situation also
  affect scoring.
- Weather is aggregated from hourly observations and may differ from
  conditions at kickoff.
- Regressions cover only outdoor games with recorded weather (4,236 games).
- Snow results rest on few games (70 games, or 140 team-games).
- Confidence intervals treat each team-game as independent, which is only
  approximately true because both teams share the same weather.

## Run It Locally

**Requirements:** Python [3.x], Jupyter

```bash
git clone https://github.com/[your-username]/nfl-weather-scoring-dashboard.git
cd nfl-weather-scoring-dashboard
pip install -r requirements.txt
```

1. Download `games.csv`, `games_weather.csv`, and `stadium_coordinates.csv`
   from the Kaggle dataset above and place them in a `data/` folder.
2. Open `NFL_Playing_Conditions.ipynb` in Jupyter and run all cells. The final
   cell launches the dashboard in a new browser tab.

## Full Write-Up

[Read the full report (PDF)](docs/NFL_Weather_Analysis_Report.pdf) for the
complete methodology, regression results, and discussion.

## Tech Stack

Python · Dash · Plotly · pandas · NumPy · statsmodels · nflreadpy · Jupyter

## Acknowledgments

Game and team data from [nflverse](https://nflverse.com) (CC-BY 4.0). Weather
and stadium data compiled by Tom Bliss.
