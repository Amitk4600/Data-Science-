# Zomato Data Analysis

This repository contains a Jupyter notebook and dataset for exploratory data analysis (EDA) of Zomato restaurant data.

## Project structure

- `zomato_project.ipynb` — Main Jupyter notebook with data cleaning, EDA, visualizations, and basic modeling experiments.
- `data/` — Directory containing the dataset:
  - `Zomato data .csv` — Raw CSV file with restaurant and review information.
- `README.md` — This file.

## Overview
## Screenshots

![alt text](image-1.png)
![alt text](image-2.png)
![alt text](image-3.png)


This project performs data cleaning and exploratory analysis on Zomato restaurant data to uncover patterns in ratings, cuisines, pricing, and popular locations.

Primary goals:

- Clean and normalize the raw data.
- Visualize distribution of ratings, costs, and cuisines.
- Identify top cuisines and cities by restaurant count.
- Build a small baseline model or heuristics (optional) to predict rating/category.

# install recommended packages
pip install pandas numpy matplotlib seaborn scikit-learn jupyter

# start Jupyter lab or notebook
jupyter lab
# or
jupyter notebook
```

2. In Jupyter, open `zomato_project.ipynb` and run cells from the top. The notebook contains step-by-step sections for data loading, cleaning, and EDA.

## Data

The dataset is located at `data/Zomato data .csv`. Inspect and back up the original file before modifying it. If you use a saved cleaned copy, keep it under `data/cleaned/` to avoid overwriting raw data.

## Recommended environment / requirements

Minimal packages used in this project:

- pandas
- numpy
- matplotlib
- seaborn
- jupyter

Optionally create `requirements.txt` with pinned versions if you want reproducibility.

## Notes / assumptions

- Column names or formats in `Zomato data .csv` may vary; the notebook contains normalization steps but may need small adjustments for alternate CSV formats.
- Numeric columns with commas or currency symbols are cleaned in the notebook; if you add new data, follow the same cleaning pipeline.

## Next steps (suggested)

- Add a `requirements.txt` and a small `environment.yml` (for conda users).
- Add automated tests that validate schema assumptions (e.g., required columns exist).
- Add an example cleaned CSV under `data/cleaned/` and update the notebook to read that by default.

## License & contact

This repository doesn't include a formal license. If you plan to publish, add a license file (e.g., MIT).

For questions, open an issue or contact the project owner.
