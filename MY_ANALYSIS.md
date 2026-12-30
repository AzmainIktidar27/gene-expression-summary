# My first analysis

**Name:** Azmain Iktidar

**Date:** 2026-30-12

## What the script does
The script reads gene read counts from 3 control and 3 treated samples. It calculates the average count for each group and the log2 fold change for each gene. It prints a table and saves it as `results_summary.csv.

## What I found
- The gene with the largest increase in the treated samples is: MYC
- The gene with the largest decrease is: CDKN2A

## How to run it
```
pip install -r requirements.txt
python python/summary.py 
```

## What I learned about GitHub
I learned to commit and push my changes, and that a file must be saved before committing, or the change will not be included.
