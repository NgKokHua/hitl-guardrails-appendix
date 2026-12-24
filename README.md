# Online Appendix: Human-in-the-Loop Guardrails in AI Agent Skills

Online appendix and code for the paper "Human-in-the-Loop Guardrails in AI Agent Skills: An Empirical Study of GitSkills."

## Contents

| File | Description |
| --- | --- |
| `appendix.pdf` | Regular expressions, guardrail types, scanning procedure, stage keywords, and results per pattern |
| `bertopic_analysis.ipynb` | Topic modeling for RQ3 on a 10% random sample (187,798 skills) |

## Data

We use the GitSkills dataset (version 1.0.0), which is not redistributed here. It is available from Zenodo: https://doi.org/10.5281/zenodo.21875637

## Running the notebook

The notebook was written for Google Colab with a T4 GPU.

1. Open `bertopic_analysis.ipynb` in Colab and select a GPU runtime.
2. Run the cells in order. The first cell downloads the dataset (about 42 GB) to Google Drive, so check that you have enough space.
3. Embedding the sentences takes about two hours. Progress is saved to Drive, so an interrupted run can resume.

The last cell calculates precision and needs a labelled CSV file. All other cells run without it.

## Notes

- Matches are candidate guardrails. A match shows that a line contains the wording, not that the instruction was verified.
- Two patterns in the notebook (`human_review` and `review_by_human`) differ from the full-dataset scan, and the notebook matches sentences instead of lines. Counts from the two analyses are not directly comparable.
