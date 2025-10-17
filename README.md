# Upper Confidence Bound (UCB) - Ads CTR Optimization

A minimal, beginner-friendly walkthrough of the Upper Confidence Bound (UCB) algorithm applied to the classic Ads Click-Through-Rate (CTR) optimization problem.

## Project contents
- `upper_confidence_bound.ipynb` — main notebook with explanations, clean UCB implementation, and modern visualizations
- `Ads_CTR_Optimisation.csv` — dataset of simulated impressions and clicks (1 = click, 0 = no click)
- `test.py` — optional Python script placeholder

## What you will learn
- Why multi-armed bandits balance exploration vs. exploitation
- How UCB estimates optimistic rewards to guide decisions
- How to interpret selections, cumulative reward, and cumulative CTR plots

## Requirements
- Python 3.9+
- Recommended packages:
  - numpy
  - pandas
  - matplotlib
  - jupyter (to run the notebook)

Install dependencies (user-level):
```bash
pip install --user numpy pandas matplotlib jupyter
```

## Quickstart
1. Ensure the dataset file `Ads_CTR_Optimisation.csv` is in the same folder as the notebook.
2. Launch Jupyter and open the notebook:
```bash
jupyter notebook upper_confidence_bound.ipynb
```
3. Run the notebook cells top-to-bottom.

## Notebook structure
- Intro and learning goals — a short guide to what you will see
- Data and setup — loads `Ads_CTR_Optimisation.csv` and reports shape `(N, d)`
- UCB implementation — clear state variables and per-round selection logic
- Visualizations — three compact plots:
  - Selections per ad (bar chart)
  - Cumulative reward over rounds
  - Cumulative CTR over rounds
- Takeaways & next steps — ideas to tweak confidence multipliers and compare with Thompson Sampling

## Tips
- Try changing the confidence multiplier inside the UCB formula (e.g., 1.0, 1.5, 2.0) and re-run.
- Compare with Thompson Sampling to see different exploration dynamics.
- For reproducibility, consider fixing a random seed if you extend to stochastic simulators.

## Troubleshooting
- If plots are empty or variables are missing, ensure you ran the cells in order without skipping.
- If the CSV is not found, verify the path and filename match exactly: `Ads_CTR_Optimisation.csv`.

## License
This project is for learning and demonstration purposes. Use freely with attribution.
