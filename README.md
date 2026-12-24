# Online Appendix: Human-in-the-Loop Guardrails in AI Agent Skills

Online appendix and code for the paper "Human-in-the-Loop Guardrails in AI Agent Skills: An Empirical Study of GitSkills."

## Contents

| File | Description |
| --- | --- |
| `appendix.pdf` | Guardrail types, scanning procedure, results per pattern, and BERTopic themes |
| `regex_scan.ipynb` | Keyword scan of all 1,877,981 distinct skills for RQ1 and RQ2, including all regular expressions and stage keywords (Cell 4) |
| `bertopic_analysis.ipynb` | Topic modeling for RQ3 on a 10% random sample (187,798 skills) |

## Data

We use the GitSkills dataset (version 1.0.0), which is not redistributed here. It is available from Zenodo: https://doi.org/10.5281/zenodo.21875637

## Running the notebooks

Both notebooks were written for Google Colab and can be run separately. Run the cells in order. The first cell of each downloads the dataset (about 42 GB) to Google Drive, so check that you have enough space. Outputs were removed from both notebooks. The main results are in the paper and `appendix.pdf`.

- `regex_scan.ipynb` does not need a GPU.
- `bertopic_analysis.ipynb` needs a GPU (we used a T4). Embedding the sentences takes about two hours, and progress is saved to Drive, so an interrupted run can resume. The last cell calculates precision and needs a labelled CSV file. All other cells run without it.

## Notes

- Matches are candidate guardrails. A match shows that a line contains the wording, not that the instruction was verified.
- Two patterns (`human_review` and `review_by_human`) differ between the notebooks, and `bertopic_analysis.ipynb` matches sentences instead of lines. Counts from the two analyses are not directly comparable.
