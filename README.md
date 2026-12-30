# Gene expression summary

This project asks which genes change in expression after a treatment. It compares read counts for 10 genes between 3 control and 3 treated samples using log2 fold change.

## Data source
Made-up (synthetic) practice data from the [LSMA GitHub practice template](https://github.com/MultiOmics-Intelligence/lsma-github-practice). The files are in the `data` folder.

## How to run
1. Clone this repository and open its top folder.
2. Install the requirements:
```
pip install -r requirements.txt
```
3. Run the script:
```
python python/summary.py
```

## Output
A table of each gene's control mean, treated mean and log2 fold change, also saved as `results_summary.csv`. MYC increased the most and CDKN2A decreased the most.

## Licence
MIT. See the `LICENSE` file.
## Files
- `data/`: the made-up counts and sample groups
- `python/summary.py`: the analysis script in Python
- `r/summary.R`: the same analysis in R
- `MY_ANALYSIS.md`: my findings
- `requirements.txt`: the Python library needed. 