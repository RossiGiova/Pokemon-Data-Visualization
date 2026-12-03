# 📊 Scientific Visualization — Pokémon

University project for the **Scientific Visualization** course (A.Y. 2024/25): a data-driven exploration of the Pokémon world, from base stats and types to competitive tournaments and the franchise's sales.

📑 Presentation: [`presentazione.pdf`](presentazione.pdf) · [Canva version](https://www.canva.com/design/DAGXqNYa7oA/7nvD5bghTLw4Z_wrOVz9bg/edit?utm_content=DAGXqNYa7oA&utm_campaign=designshare&utm_medium=link2&utm_source=sharebutton)

## What's inside

The project includes more than 30 charts, among them:

- Pokémon distribution by region and types by generation
- Distribution of total base stats
- Spider charts comparing Pokémon and their evolutions
- Chord diagrams and a heatmap of type combinations
- Move types and categories (pie chart, treemap)
- Stats comparisons (attack vs defense, special attack vs special defense…)
- Most used Pokémon in competitive VGC tournaments and usage trends
- Game sales and franchise revenues

## Tech stack

- **Python**
- **Pandas** for data cleaning and analysis
- **Matplotlib**, **Seaborn**, **Plotly** and **Squarify** for the charts
- **NumPy**, **SciPy** and **NetworkX** for computations and graph layouts
- **Requests + BeautifulSoup** to scrape the data

## Data sources

- [Bulbapedia](https://bulbapedia.bulbagarden.net) — Pokémon and moves data
- [Limitless VGC](https://limitlessvgc.com) — competitive tournament results

## Project structure

```
scrapping_scripts/   scripts that download and clean the data
data/                raw (JSON) and processed (CSV) datasets
charts_scripts/      one script per chart, numbered as in the presentation
charts/              the generated charts (PNG)
presentazione.pdf    final presentation (Italian)
```

## Usage

```bash
pip install pandas numpy scipy matplotlib seaborn plotly squarify networkx requests beautifulsoup4
python "charts_scripts/01 - barcharts.py"
```

Run the scripts from the repository root, since they read data from `data/csv/`.
