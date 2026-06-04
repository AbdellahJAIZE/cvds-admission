# Master Computer Vision & Data Science — Admission Assignments

Solutions to the admission programming assignments for the **Master Computer Vision & Data Science (2026-2027)** at NHL Stenden.

Assignment source: https://www.cvds-nhlstenden.com/admission/

## What to assess (evidence for submission)

> **`debugging_exercises_solutions.ipynb`** — the single notebook in this repository. It contains my worked solutions to the four debugging exercises, submitted in an executed state with all outputs included.

View it rendered in the browser via nbviewer if GitHub is slow to preview:
https://nbviewer.org/github/AbdellahJAIZE/cvds-admission/blob/main/debugging_exercises_solutions.ipynb

## Contents

The notebook covers a series of debugging exercises. Each method contained a bug that had to be found and fixed.

| # | Exercise | Bug | Fix |
|---|----------|-----|-----|
| 1 | `id_to_fruit` | Input was a `Set`, which is unordered, so index lookup returned the wrong element. | Use an ordered `list` so position maps to index. |
| 2 | `swap` (bounding-box coords) | A typo duplicated column 1 on the right-hand side, and the tuple assignment aliased numpy views so later columns read already-overwritten values. | Correct the columns and assign from independent `.copy()` arrays. |
| 3 | `plot_data` (precision-recall curve) | CSV rows were kept as strings, so matplotlib plotted them as categories and the curve did not match the coordinates. | Cast each value to `float` when reading the rows. |
| 4 | `train_gan` (GAN on MNIST) | A structural bug used a hardcoded batch size, which crashed when `batch_size` changed to 64, plus a cosmetic bug. | Use the actual `current_batch_size` for the label and latent tensors so any batch size works. |

## Running

```bash
pip install -r requirements.txt
jupyter notebook debugging_exercises_solutions.ipynb
```

The notebook was executed on a GPU runtime. Exercise 4 trains a GAN on MNIST and is slow on CPU. The committed outputs are included so the results can be reviewed without re-running.

## Author

Abdellah Jaize
