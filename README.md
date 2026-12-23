# Baseball Data Analysis

An exploratory analysis of historical baseball statistics using Python, pandas, and Matplotlib.

## Project

The notebook explores batting records, career home runs, Babe Ruth’s era, yearly home run trends, and the Colorado Rockies. It also compares on-base percentage to salary for the 2010 season.

## Setup

From the project folder, create and activate a virtual environment:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirement.txt
```

Open `baseballNotebook.ipynb` in VS Code, select the `.venv` Python kernel, and run the cells in order. Open the project folder as the workspace so the relative CSV paths resolve.

## Data

The CSV files are in `Baseball_data/`. The notebook uses `Batting.csv`, `Salaries.csv`, and `People.csv`. The included `readme2025.txt` documents the Lahman baseball database.

## Attribution

Based on the Codédex project “Analyze Baseball Stats with Pandas and Matplotlib.”
