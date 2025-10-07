# IMDb Top 1000 Movies Dashboard

## Overview
This project contains an interactive Power BI dashboard analyzing the IMDb Top 1000 movies dataset (`cleaned_movies.csv`). It includes visualizations like rating distributions, box plots, top movies/directors, and trends over time, spread across four pages: Introduction, Overview, Details, and Trends.

## Project Structure
- `data/processed/cleaned_movies.csv`: Cleaned dataset used in the dashboard.
- `reports/dashboard.pbix`: Power BI file with the dashboard.
- `notebooks/`: Jupyter notebooks for data cleaning and analysis (optional).

## How to Use
1. **Install Power BI Desktop**: Download from [Microsoft Power BI Desktop](https://powerbi.microsoft.com/desktop/) (free).
2. **Open Dashboard**: Open `reports/dashboard.pbix` in Power BI Desktop.
3. **Navigate**: Start at the **Introduction** page for instructions and buttons to access Overview, Details, and Trends pages.
4. **Interact**: Use slicers (e.g., Genre filter) and click visuals for dynamic filtering.
5. **Optional**: View online by publishing to Power BI Service (File > Publish, requires free Microsoft account).

## Dashboard Features
- **Introduction**: Welcome page with navigation buttons.
- **Overview**: Key stats (avg rating, runtime), histograms, and genre distribution.
- **Details**: Top movies, directors, and stars by ratings/appearances.
- **Trends**: Ratings and gross earnings over time, by genre.

## Requirements
- Power BI Desktop (Windows or macOS via Parallels/VM).
- Dataset: `cleaned_movies.csv` (included).

## Notes
- Ensure `cleaned_movies.csv` is in `data/processed/` for data refresh.
- For issues, check Power BI’s [Guided Learning](https://docs.microsoft.com/en-us/power-bi/guided-learning/).