# Final-Project---Grand-Canyon-Visitation
How many visitors should Xanterra plan for at the Grand Canyon each month? A 12-month forecast using 47 years of NPS data.

## How to run
Open the notebooks from the main repo folder, since the code reads files with paths like `data/...`. Then run them in order:

1. `B_data.ipynb` loads the raw data, explores it, saves `data/merged_raw.csv`, and saves the charts to `Charts/`.
2. `C_prep_regression.ipynb` builds the model features, saves `model_ready.csv`, and compares the regression models to a seasonal baseline.

You'll need Python with pandas, numpy, matplotlib, seaborn and scikit-learn. Google Colab already has all of these. To run in Colab, start with:

```
!git clone https://github.com/gracelyon17/Final-Project---Grand-Canyon-Visitation.git
%cd Final-Project---Grand-Canyon-Visitation
```

## Files
- `B_data.ipynb`: data loading and exploration
- `C_prep_regression.ipynb`: feature prep and regression models (`C_prep_regression.html` is a copy for viewing in a browser)
- `data/`: raw NPS and FRED files, plus the merged `merged_raw.csv`
- `Charts/`: charts saved by `B_data.ipynb`
- `model_ready.csv`: final modeling table saved by `C_prep_regression.ipynb`
