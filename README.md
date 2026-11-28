# Business, Management and Financial Data Analytics: Assignment 2

## Contents
| File / folder | Description |
|---|---|
| `Business_Management_Assignment_2.ipynb` | Full notebook: code, outputs, hypotheses, assumption checks, interpretations |
| `requirements.txt` | Python dependencies |
| `data/` | The seven datasets as CSV files (Datasets 1, 2A, 2B, 3, 4, 5, 6, 7) |
| `figures/` | Figures produced by the notebook (used in the report) |
| `results_summary.csv` | One-line summary of every test |

## How to run
**Locally**
```bash
pip install -r requirements.txt
jupyter notebook Business_Management_Assignment_2.ipynb     # then Kernel > Restart & Run All

GitHub displays the notebook with its saved outputs, so results can be read without running anything.
you can also open codespaces and run the script and it will display results upon installing the requirements.

## Notes
* Significance level 5% throughout. Random seeds are fixed.
* Q7: income perfectly separates defaulters from non-defaulters, so Firth's penalised-likelihood logistic regression is used (implemented in NumPy, no extra package needed).
