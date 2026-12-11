# Final-Project---Grand-Canyon-Visitation
How many visitors should Xanterra plan for at the Grand Canyon each month? A 12-month forecast using 47 years of NPS data.

**Final notebook: [`FINAL_PROJECT__.ipynb`](FINAL_PROJECT__.ipynb)** has the complete project, sections 1–11.

## How to run
Open the notebook from the main repo folder, since the code reads files with paths like `data/...`, then run all cells. You'll need Python with pandas, numpy, matplotlib, seaborn and scikit-learn; Google Colab already has all of these. To run in Colab, start with:

```
!git clone https://github.com/gracelyon17/Final-Project---Grand-Canyon-Visitation.git
%cd Final-Project---Grand-Canyon-Visitation
```

## Files
- `FINAL_PROJECT__.ipynb`: the complete project
- `data/`: raw NPS and FRED files, plus `merged_raw.csv`, which the notebook creates
- `Charts/`: charts saved by the notebook
- `model_ready.csv`: modeling table created by the notebook
- Other `.ipynb` and `.html` files: each team member's working notebook, combined into the final notebook
