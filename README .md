# Review Sentiment Analysis – TF-IDF vs. Sentence-BERT on Negated Reviews

ARTI 404 – Natural Language Processing · Group 9 · 2026–2027, first semester

| Name | Role | Student ID |
|---|---|---|
| Anas Alhamzi | Team Leader | 2240003869 |
| Faris Alshahrani | Member 2 | 2240005572 |
| Abdulaziz Alobaidi | Member 3 | 2240005588 |

## What it does
A notebook that reads one short English review and labels it **Positive** or **Negative**. Two methods are compared:

| | Method 1 (traditional) | Method 2 (pretrained) |
|---|---|---|
| Features | TF-IDF word n-grams (scikit-learn) | Sentence-BERT embeddings, `all-MiniLM-L6-v2` (sentence-transformers) |
| Classifier | Logistic regression | Logistic regression |
| Tuned on dev | n-gram range, C | C |

**Experimental question:** which method classifies *negated* reviews (`not`, `n't`, `never`, `no`, `without`) more reliably?

## Dataset
UCI Sentiment Labelled Sentences (Amazon, IMDb, Yelp; 1,000 sentences each). The notebook downloads it automatically from
https://archive.ics.uci.edu/dataset/331/sentiment+labelled+sentences. If the download fails it asks you to upload the zip.

Cleaning: remove empty rows → lowercase → remove exact duplicates (and texts that appear with both labels) **before** splitting. Split: 70 / 15 / 15, stratified by label, seed 42.

## How to run
1. Open `ARTI404_Group9_Sentiment_Analysis.ipynb` in Google Colab.
2. *Runtime → Run all.* (A GPU is optional; CPU takes a minute or two for the embeddings.)
3. The last cell (**Try it**) asks for a review. Empty input is rejected; type `quit` to stop.

Locally: `pip install -r requirements.txt` (versions pinned to the final Colab run), then run the notebook in Jupyter.

## Notebook sections
1. Setup · 2. Load data · 3. Explore · 4. Clean · 5. Split · 6. Negation subset · 7. Method 1 · 8. Method 2 ·
9. Test evaluation (full vs. negated vs. not negated) · 10. Significance (McNemar + bootstrap CI) · 11. Error analysis ·
12. Additional labelled reviews · 13. Answer to the experimental question, limitations · 14. Try it

## Repository contents
| Path | Content |
|---|---|
| `ARTI404_Group9_Sentiment_Analysis.ipynb` | the notebook, with the outputs of our final Colab run |
| `outputs/` | tables and figures written by the notebook (listed below) |
| `docs/Group9_Project_Report.docx` | project report |
| `docs/Group9_Presentation.pptx` | presentation slides |
| `requirements.txt` | library versions from the final run |

## Outputs (for the report and slides)
Running the notebook writes these to `outputs/`:

| File | Content |
|---|---|
| `data_overview.png` | class balance and sentence lengths |
| `method1_dev_tuning.csv`, `method2_dev_tuning.csv`, `tuning_summary.csv` | development-set tuning |
| `test_results.csv`, `test_results.png` | accuracy and macro F1 on full / negated / not-negated test |
| `confusion_matrices.png` | both methods, full test and negated subset |
| `negated_by_label.csv` | negated accuracy split by true label (`not good` vs. `not bad` type) |
| `significance.csv` | McNemar p-values and bootstrap CIs |
| `test_predictions.csv` | every test sentence with both predictions and probabilities |
| `member_reviews.csv` | results on the six additional labelled reviews |

## Responsibilities
| Member | Main tasks |
|---|---|
| Anas Alhamzi | Data loading, cleaning and split (§2–5); Method 1 (§7); Try it cell (§14); repository and submission |
| Faris Alshahrani | Method 2 (§8); dev tuning of both methods; negation subset (§6) |
| Abdulaziz Alobaidi | Evaluation (§9–10); error analysis of ≥3 wrong predictions (§11); report and slides |

Every member commits their part with dated commits and presents part of the demo. The six additional reviews in §12 were drafted with AI assistance and checked by the team.

## AI assistance
The notebook code and parts of the report were drafted with AI assistance (Claude, Anthropic). The team defined the project, ran the notebook in Google Colab, checked all results and reviewed the final text.

## References
1. B. Pang, L. Lee and S. Vaithyanathan, "Thumbs up? Sentiment classification using machine learning techniques," *Proc. EMNLP*, 2002.
2. N. Reimers and I. Gurevych, "Sentence-BERT: Sentence embeddings using Siamese BERT-networks," *Proc. EMNLP-IJCNLP*, 2019.
3. D. Kotzias, M. Denil, N. de Freitas and P. Smyth, "From group to individual labels using deep features," *Proc. ACM SIGKDD*, 2015.
