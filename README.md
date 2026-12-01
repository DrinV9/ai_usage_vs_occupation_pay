# Is AI usage concentrated in higher-paying occupations?

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/DrinV9/ai_usage_vs_occupation_pay/blob/main/ai_usage_vs_occupation_pay.ipynb)

**Question.** Do higher-paying occupations account for more of Claude's usage, and what happens if we exclude computer occupations?

**Findings.** Across 568 occupations, the highest-paid 25% account for about half (51%) of matched Claude usage.
Much of this comes from computer occupations (SOC 15-1). Without them, the top quarter's share falls to 28%.
Usage is then more evenly spread, though the lowest-paid quarter still has the smallest share (12%).
The rank correlation between pay and usage is modest, with or without computer jobs (Spearman 0.33 and 0.30).

The full analysis is in [`ai_usage_vs_occupation_pay.ipynb`](ai_usage_vs_occupation_pay.ipynb).

## Data

| File | Contents | Source |
|---|---|---|
| `task_pct_v2.csv` | Share of Claude usage by task | [Anthropic Economic Index, March 2025 release](https://huggingface.co/datasets/Anthropic/EconomicIndex/tree/main/release_2025_03_27) |
| `onet_task_statements.csv` | O*NET task statements and occupation codes | [Same Anthropic release](https://huggingface.co/datasets/Anthropic/EconomicIndex/tree/main/release_2025_03_27) (originally from O*NET) |
| `national_M2018_dl.xlsx` | Median annual wages by occupation, May 2018 | [BLS OEWS tables](https://www.bls.gov/oes/current/oesar.htm) (May 2018, National) |

## How to run

The data files are not included in this repository. **Download them and upload them to Colab before running the notebook.**

1. Download the three files from the links above. If the BLS download is a zip file, unzip it first.
2. Open the notebook with the Colab badge above.
3. In Colab, open the **Files** panel on the left and upload all three files, keeping the file names exactly as listed.
4. Choose **Runtime and then Run all**.

Colab removes uploaded files when the session ends, so upload them again in a new session.

## Limitations

- Covers Claude conversations only, not all AI use.
- Shows an association between pay and usage, not a cause.
- Uses May 2018 wages, which may not reflect current pay.
- Rests on assumptions about splitting shared tasks and top-coded wages.
- Counts each occupation equally, regardless of how many workers it has.
- Measures task-level usage, not the share of workers who use AI.

See the **Limitation** section at the end of the [notebook](ai_usage_vs_occupation_pay.ipynb) for the full list.

## Credits

- Usage data: [Anthropic Economic Index](https://huggingface.co/datasets/Anthropic/EconomicIndex), by Anthropic.
- Wage data: U.S. Bureau of Labor Statistics (BLS), Occupational Employment Statistics, May 2018.
- Task and occupation information: O*NET, U.S. Department of Labor.
