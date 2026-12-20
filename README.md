# NFL Player Analytics

A standalone, mobile-friendly player performance dashboard.

## Features
- Player name field (starts with Jordan Love)
- CSV import for game-by-game statistics
- Averages for passing yards, passing touchdowns, and interceptions
- Scrollable game log
- Interactive recent-game trend chart with selectable statistic
- CSV template download; all processing happens locally in the browser

## Run locally
Open `index.html` in a modern browser. No build step or package installation is required.

## Data format
CSV headers: `date,opponent,pass_yds,pass_td,pass_cmp,pass_att,interceptions,rush_yds`

The app intentionally starts with no statistics loaded. Import verified game-log data from a source you are authorized to use. It does not claim a live Yahoo Sports/NFL feed and does not provide betting picks or wagering recommendations.

## Publish with GitHub Pages
In the repository, open **Settings → Pages**. Under Build and deployment, choose **Deploy from a branch**, select **main** and **/(root)**, then save. After GitHub finishes publishing, the Pages URL appears in that section.
