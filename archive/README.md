# Archive

Earlier milestones and side experiments, kept for reference. **None of these files is needed to run the final notebook** ([`../final_model.ipynb`](../final_model.ipynb)). The final notebook cites some of them where it reuses their results.

## `milestone1/`
The first version of the data pipeline, plus the Milestone 1 README.

| File | What it is |
|---|---|
| `README.md` | Milestone 1 README: char n-gram baseline and char-GRU, results table. The M1 notebook it describes is in the older `inthecrowsnest/DeepLearningProject` repo. |
| `xml_to_csv.py` | Converts OpenSubtitles XML files to one CSV per film. |
| `subtitles_to_jsonl.py` | Flattens those CSVs into one JSONL file. |
| `label_subtitles.py` | Lemmatizes subtitle CSVs with HuSpaCy and labels the lemmas from `../../labeled_words.csv`. |
| `clean_labeled_subtitles.py` | Cleans the output of `label_subtitles.py`. |
| `labeled_subtitle_words.csv` | Output of that first pipeline. It was replaced by `tokens_dataset_updated.csv`, which `preprocessing_updated.py` builds. |

## `milestone2/`
The Milestone 2 hand-in and the side experiments that led to the final model.

| File | What it is |
|---|---|
| `teamWinners_milestone2.ipynb`, `teamWinners_milestone2.pdf` | Milestone 2 notebook and report (submitted version). The final notebook is built on it. |
| `m2_hubert_probe.ipynb` | Frozen huBERT probe: which layer and pooling carry the origin signal. |
| `m2_hubert_finetune.ipynb` | Fine-tuning huBERT (12 and 4 layers). |
| `m2_improvements.ipynb` | Small model improvements, including the one-classifier model (I1) that became the final model. |
| `m2_error_analysis.ipynb` | First version of the error analysis and the length-only baseline. |
| `m2_two_class.ipynb`, `m2_two_class_report.pdf` | Two-class versions of the task (native vs loan; old vs recent loans). Compared in section 8 of the final notebook, but not used. |
| `m2_full_report.pdf`, `m2_hubert_summary.pdf` | Write-ups of the Milestone 2 side experiments. |

**Running these notebooks:** each one clones the older `DeepLearningProject` repo when it cannot find `tokens_dataset_updated.csv` in its working directory. In Colab they run as they are. To run one locally against this repo, start Jupyter from the repo root.
