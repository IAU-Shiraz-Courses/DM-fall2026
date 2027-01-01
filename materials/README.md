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

Reserved for the term project: brief, dataset list, and report template.
Currently empty — see the *Projects* tab on the site.

## ❓ `quizzes/`

Reserved for short in-class quizzes and their answer keys. Currently empty —
see the *Quizzes* tab on the site.

## ➕ Adding a new file

1. Drop the PDF into the matching sub-folder (lowercase, `HWnn-Topic.pdf`
   naming keeps the list sorted).
2. Add a card to the corresponding panel in the `#materials` section of
   `index.html`, pointing at `./materials/<part>/<file>.pdf` and keep the
   `download` attribute so a click saves the file.
3. Update the file count on the tab button.
