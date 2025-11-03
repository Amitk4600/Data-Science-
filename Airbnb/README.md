# Airbnb Data Analysis

Small analysis & notebook exploring the Airbnb dataset included in this folder.

## What this project contains

- `airbnb.ipynb` — Jupyter notebook with data loading, cleaning, exploratory data analysis (EDA), visualizations, and basic modeling examples.
- `data/airbnb_data.csv` — the dataset used by the notebook (already present in the `data` directory).

## Quick start

1. Open the workspace in VS Code or start Jupyter Notebook/Lab in the `Airbnb` folder.

   - To run locally with conda:

     ```bash
     conda create -n airbnb-env python=3.10 -y
     conda activate airbnb-env
     pip install -r requirements.txt  # if provided
     jupyter lab  # or jupyter notebook
     ```

   - Or install packages with pip:
     ```bash
     pip install pandas numpy matplotlib seaborn scikit-learn jupyter
     ```

2. Open `airbnb.ipynb` and run the cells. The notebook reads `data/airbnb_data.csv` relative to the notebook location.

## Dependencies

Common packages used in the notebook:

- pandas
- numpy
- matplotlib
- seaborn
- jupyter

(If you want, I can add a `requirements.txt` listing these packages.)

## Notes & assumptions

- The notebook expects `data/airbnb_data.csv` to be present in the `data` subfolder.
- If dataset columns differ from expected, open the first cells of the notebook to adapt the loading/column names.

## License

MIT License — feel free to reuse or adapt the notebooks and code.

## Contact

For questions, reach out to the project owner.
