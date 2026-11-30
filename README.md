# XBOX / PS Games Research Dashboard

Developed by Ali Imran

An interactive, fully responsive research dashboard built with plain HTML, CSS and JavaScript. It explores a dataset of 550 Xbox and PlayStation games (2016–2026) through 31 charts and tables, with filters that update everything at once.

## Files

| File | Purpose |
|------|---------|
| `xbox_ps_games_dashboard.html` | The complete dashboard. Data, styles, background and scripts are all inside this one file. |
| `xbox_playstation_games_dataset.csv` | Source dataset (already embedded in the HTML; not needed to run it). |

## How to use

1. Open `xbox_ps_games_dashboard.html` in any modern browser (Chrome, Edge, Firefox, Safari), on desktop or mobile.
2. Stay online on first load: the page fetches Chart.js 4.4.1 from the cdnjs CDN.
3. Use the filters at the top right: **Platform family**, **Console generation**, **From year** and **To year**. All summary cards, charts and tables update together.
4. Hover (or tap) any chart element for exact values. Click a legend entry to hide or show that series.

No build step, server or installation is required. To host it, upload the single HTML file to any static host (GitHub Pages, Cloudflare Pages, Netlify, etc.).

## What is on the dashboard

**Summary cards:** games, total sales, estimated revenue, average Metacritic, average user score, median ROI, awards won, GOTY nominees.

**Trends over time**
- Releases per year by platform family (stacked bar)
- Critic vs user score trend (dual-axis line)
- Sales and estimated revenue by year (bar + line combo)
- Release month seasonality (bar + line combo)
- Launch price: volume and average sales (bar + line combo)

**Composition**
- Games per genre, games per platform combination, multiplayer modes, top 10 subgenres (horizontal bars)
- Exclusivity (pie), age rating (polar area), data origin and genre share of sales (doughnuts)
- Subscription service availability (bar + line combo)
- Console generation by exclusivity (stacked bar)

**Relationships**
- Metacritic vs global sales (scatter)
- Development budget vs revenue (log-log scatter)
- Metacritic vs user score (scatter)
- Story length vs completionist length, bubble size = sales (bubble)
- Platform family profile (radar, indexed so the highest family = 100)
- Budget bands: games and average revenue (bar + line combo)
- GOTY nominees vs other games (grouped bar)
- Genre by segment average sales (heatmap table)
- Correlation matrix across 11 numeric fields (heatmap table)

**Rankings and distributions**
- Top 10 publishers by sales, top 10 games by revenue, top 10 developers, median ROI by genre, total awards by genre
- Critic minus user score gap histogram and Metacritic score histogram

Every chart has a legend, and each heatmap has a colour scale beneath it.

## Dataset fields

`Game_ID`, `Title`, `Release_Year`, `Release_Month`, `Platform_Family`, `Specific_Platforms`, `Genre`, `Subgenre`, `Publisher`, `Developer`, `Age_Rating`, `Multiplayer_Mode`, `Exclusivity`, `Subscription_Service`, `Metacritic_Score`, `User_Score`, `Global_Sales_Millions`, `Dev_Budget_Millions_USD`, `Launch_Price_USD`, `Main_Story_Hours`, `Completionist_Hours`, `Awards_Won`, `GOTY_Nominee`, `Data_Origin`, `Estimated_Revenue_Millions_USD`, `ROI_Ratio`, `Critic_User_Score_Gap`, `Console_Generation`.

## Notes

- **Median ROI** is used instead of the mean because a few extreme values (up to about 388x) would distort genre comparisons.
- Games with no subscription service are grouped as **None**.
- The score gap is Metacritic divided by 10, minus the user score, so positive values mean critics rated the game higher.
- Release years in the dataset run to 2026; the data includes both verified major releases and catalog expansion entries (see the Data origin chart).

## Updating the data

The dataset is stored as a JSON array in the `DATA` constant near the top of the `<script>` block. To use a different CSV with the same columns, regenerate that array and replace it. Short keys are used per record (for example `t` = title, `y` = year, `pf` = platform family, `s` = sales, `rev` = revenue).

## Tech

- HTML5, CSS3 (grid, flexbox, media queries), vanilla JavaScript
- [Chart.js](https://www.chartjs.org/) 4.4.1 via cdnjs
- Background: inline SVG controller pattern with a semi-transparent overlay

## License and credits

© 2026 Fifth Insights. Public access is granted for viewing and informational purposes only.
