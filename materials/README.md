# 📁 Course Materials — Downloads

This folder holds every file the course hands out, split into three parts.
The same structure is mirrored on the website in the **Assignments & downloads**
section (`index.html#materials`), where each file is a direct download.

```text
materials/
├── homework/   # تمرین — assignment sheets (and their advanced sets / solutions)
├── projects/   # پروژه — term project brief, datasets, report templates
└── quizzes/    # کوییز — in-class quizzes and answer keys
```

## 📝 `homework/`

Five homework sets, each published in two versions:

| # | Topic | Chapter | Regular | Advanced (+ solutions) |
|---|-------|---------|---------|------------------------|
| 01 | Data & Measurements | 2 | `HW01-Data-and-Measurements.pdf` | `HW01-...-Advanced-Solutions.pdf` |
| 02 | Frequent Patterns & Association Rules | 4 | `HW02-Pattern-Mining.pdf` | `HW02-...-Advanced-Solutions.pdf` |
| 03 | Classification & Model Evaluation | 6 | `HW03-Classification.pdf` | `HW03-...-Advanced-Solutions.pdf` |
| 04 | Dimensionality Reduction & Clustering | 8–9 | `HW04-Dimensionality-Reduction-and-Clustering.pdf` | `HW04-...-Advanced-Solutions.pdf` |
| 05 | Deep Learning: Autograd Engine | 10 | `HW05-Deep-Learning-Autograd.pdf` | `HW05-...-Advanced-Solutions.pdf` |

- All sheets are in Persian (PDF).
- The **regular** file is the question set; the **advanced** file is the
  harder track followed by worked solutions.
- Submissions are made on [Quera](https://quera.org/course/add_to_course/course/28910/),
  not by email.

## 🚀 `projects/`

The term project is published as one starter package per phase. Each package
is a self-contained ZIP with the dataset, the autograder and the stubs to
complete.

| Phase | Package | Chapters | Focus |
|-------|---------|----------|-------|
| 1 | `F1.zip` (27 MB) | 1–4 | Data understanding, cleaning & transformation, OLAP, frequent / sequential patterns — four missions on *Online Retail* |
| 2 | `F2.zip` (7.5 MB) | 6–8 | "Golden customer": RFM features, feature selection, base & advanced classifiers, Bayesian networks, SVM, ensembles, first k-means pass — nine stations |
| 3 | `F3.zip` (7.4 MB) | 9–10 | Probabilistic, advanced and constrained clustering, cluster validation, and four families of outlier detection — eight stations |

Downloads on the site are served with friendlier names
(`DM-Project-Phase-1.zip`, …) via the `download` attribute.

Phase 1 layout (the others follow the same idea):

```text
F1/
├── autograder/            # conftest.py, helpers.py, outputs/, test_mission1–4.py,
│                          # test_processed_dataset.py — do not modify
├── data/                  # Online Retail.xlsx — raw dataset, do not modify
├── mission1_understanding.py
├── mission2_cleaning.py
├── mission3_olap.py
├── mission4_patterns.py
├── processed_dataset.py
├── pytest.ini · run_autograder.py · requirements.txt · README.md
└── دستورالعمل فاز اول.pdf · متن پروژه فاز اول.pdf
```

## ❓ `quizzes/`

Four in-class quizzes, each with the instructor's answer key.

| Quiz | Chapter | Sheet | Answer key |
|------|---------|-------|------------|
| 01 — Data & Measurements | 2 | `DM-Q1.pdf` | `DM-AQ1.pdf` |
| 02 — OLAP & Data Cubes | 3 | `Q2-DM.pdf` | `DM-AQ2.pdf` |
| 03 — KDD Case Study (smart hospital) | 1–4 | `QS-DM-3.pdf` | `DM-AQ3.pdf` |
| 04 — Feature Selection, SVM, Bayes, k-Means | 6–8 | `DM-Q4.pdf` | `DM-AQ4.pdf` |

## ➕ Adding a new file

1. Drop the file into the matching sub-folder.
2. Add a card to the corresponding panel of the `#materials` section in
   `index.html`, pointing at `./materials/<part>/<file>` with the `download`
   attribute (and a friendly `download="…"` filename when the stored name is
   cryptic).
3. Update the file count on the tab button.
