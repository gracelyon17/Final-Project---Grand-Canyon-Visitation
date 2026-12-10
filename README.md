# Final-Project---Grand-Canyon-Visitation
How many visitors should Xanterra plan for at the Grand Canyon each month? A 12-month forecast using 47 years of NPS data.

## How to run
Open the notebooks from the main repo folder, since the code reads files with paths like `data/...`. Then run them in order:

1. `B_data.ipynb` loads the raw data, explores it, saves `data/merged_raw.csv`, and saves the charts to `Charts/`.
2. `C_prep_regression.ipynb` builds the model features, saves `model_ready.csv`, and compares the regression models to a seasonal baseline.
3. `Xanterra_Visitor_Forecast_Part_D_Final.ipynb` trains and tunes the Random Forest model.
4. `E_knn_eval.ipynb` trains the KNN model and compares all the models to the seasonal baseline.

`Xanterra_Slide_3_Visualization.ipynb` makes the 2024 vs. 2025 Grand Canyon chart and can run any time after step 2.

You'll need Python with pandas, numpy, matplotlib, seaborn and scikit-learn. Google Colab already has all of these. To run in Colab, start with:

```
!git clone https://github.com/gracelyon17/Final-Project---Grand-Canyon-Visitation.git
%cd Final-Project---Grand-Canyon-Visitation
```

## Files
- `FINAL_PROJECT__.ipynb`: business context, problem and objectives
- `B_data.ipynb`: data loading and exploration
- `C_prep_regression.ipynb`: feature prep and regression models
- `Xanterra_Visitor_Forecast_Part_D_Final.ipynb`: Random Forest model
- `E_knn_eval.ipynb`: KNN model and model comparison
- `Xanterra_Slide_3_Visualization.ipynb`: Grand Canyon 2024 vs. 2025 chart
- `.html` files: copies of the notebooks for viewing in a browser
- `data/`: raw NPS and FRED files, plus the merged `merged_raw.csv`
- `Charts/`: saved charts
- `model_ready.csv`: final modeling table saved by `C_prep_regression.ipynb`
