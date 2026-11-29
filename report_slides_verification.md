[report_slides_verification.md](https://github.com/user-attachments/files/35579312/report_slides_verification.md)
# Report and slides verification – Abdulaziz Alobaidi (Member 3, 2240005588)

ARTI 404 · Group 9 · Role: evaluation (§9–10), error analysis (§11), report and slides
Check date: 28 Nov 2026 ·  every value below was compared by script against `outputs/test_results.csv`, `significance.csv`, `negated_by_label.csv`, `tuning_summary.csv`, `member_reviews.csv` and `test_predictions.csv`, and searched for in `Group9_Project_Report` (.docx) and `Group9_Presentation.pptx`.

The brief requires that "the report and slides show the same results" as the notebook.

## A. Numbers: notebook vs. report vs. slides

| Item | Value (from notebook CSVs) | Report | Slides | Checked |
|---|---|---|---|---|
| Full test accuracy / macro F1, TF-IDF | 0.821 / 0.821 | Table IV | Slide 6 | [x] |
| Full test accuracy / macro F1, SBERT | 0.884 / 0.884 | Table IV | Slide 6 | [x] |
| Negated accuracy / macro F1, TF-IDF (n = 87) | 0.851 / 0.715 | Table IV | Slide 6 | [x] |
| Negated accuracy / macro F1, SBERT (n = 87) | 0.839 / 0.744 | Table IV | Slide 6 | [x] |
| Not-negated accuracy / macro F1, TF-IDF (n = 360) | 0.814 / 0.810 | Table IV | Slide 6 | [x] |
| Not-negated accuracy / macro F1, SBERT (n = 360) | 0.894 / 0.893 | Table IV | Slide 6 | [x] |
| McNemar p, negated | 1.000 (8 vs 7) | Table V | Slide 7 | [x] |
| Bootstrap 95% CI, negated | [−0.124, +0.192] | Table V | Slide 7 | [x] |
| McNemar p, full test | 0.002 | Table V | – | [x] |
| Negated accuracy by label, TF-IDF | 0.971 / 0.389 | Table VI | Slide 7 | [x] |
| Negated accuracy by label, SBERT | 0.913 / 0.556 | Table VI | Slide 7 | [x] |
| Split sizes | 2,085 / 447 / 447 | Table II | Slide 4 | [x] |
| Raw dataset size | 3,000 | Table I | Slide 4 | [x] |
| Exact duplicates removed | 21 | Table I | Slide 4 | [x] |
| Clean dataset size | 2,979 | Table I | Slide 3 | [x] |
| Own reviews: TF-IDF / SBERT correct | 5 / 6 and 6 / 6 | Table VIII | Slide 9 | [x] |

## B. Report format (brief: 7 sections, max 8 pages)

- [x] Sections I–VII present, in order, with a reference list
- [x] Title, course/section, group number, names and IDs on the first page
- [x] Every table (I–IX) and figure (1–2) has a label
- [x] Page count: 7 (limit 8)



## C. Findings from the check (28 Nov 2026)

- No numeric mismatch found between notebook outputs, report and slides.
- ~~Open item: dataset counts "3,000 raw" and "21 removed" were derived from the split sizes (2,085 + 447 + 447 = 2,979) and should be compared with the notebook's Section 4 printout.~~ Closed on 29 Nov 2026 (see below).

## D. Follow-up check (29 Nov 2026)

- [x] Notebook Section 4 printout: `Start: 3000`, `Empty rows removed: 0`, `Rows with conflicting labels: 0`, `Exact duplicates removed: 21`, `Clean sentences: 2979`.
- [x] Report Table I shows the same values: raw 3,000, exact duplicates removed 21, clean dataset 2,979.
- [x] Slide 4 shows the same values: "Removed: 21 (exact duplicates; no empty rows or conflicting labels)", "Kept: 2,979 of 3,000".
- No open items remain.
