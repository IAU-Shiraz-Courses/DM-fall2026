# 📊 Data Mining Course Website — Fall 2026

Official web repository for the **Data Mining** undergraduate course at **Islamic Azad University (IAU), Shiraz Branch**, taught by **Dr. Amin Eskandari**.

---

## 📌 Overview

This repository contains the source code for the official course website. The platform serves as the central hub for students to access syllabus details, lecture materials, assignments, dataset links, and course announcements throughout the term.

- **Course Title:** Data Mining
- **Instructor:** Dr. Amin Eskandari
- **Term:** Fall 2026 (16 Weeks)
- **Credits:** 3 Units
- **Primary Reference:** _Data Mining: Concepts and Techniques (DMCT)_ — Jiawei Han, Micheline Kamber & Jian Pei

---

## 🗺️ Course Topics

The syllabus is organised as **ten chapters** (the twelve-chapter structure of
*DMCT*, with the classification and clustering halves each split into a basic
and an advanced chapter). All ten were taught this term:

| # | Chapter | Focus |
|---|---------|-------|
| 1 | Introduction | KDD process, data mining tasks, data types, challenges |
| 2 | Data, measurements, and data preprocessing | Attribute types, similarity measures, cleaning, reduction (PCA), normalization |
| 3 | Data warehousing and online analytical processing | Warehouse architecture, star/snowflake schemas, OLAP operations |
| 4 | Pattern mining: basic concepts and methods | Frequent itemsets, Apriori, FP-Growth, association rules |
| 5 | Pattern mining: advanced methods | Sequential and graph patterns, subspace mining, interestingness |
| 6 | Classification: basic concepts and methods | Decision trees, Naive Bayes, k-NN, evaluation metrics |
| 7 | Classification: advanced methods | Bayesian networks, SVM, ensembles, class imbalance |
| 8 | Cluster analysis: basic concepts and methods | k-means, k-medoids, hierarchical, DBSCAN, cluster validity |
| 9 | Cluster analysis: advanced methods | EM / mixture models, semi-supervised clustering, subspace & biclustering |
| 10 | Deep learning | Perceptron, backpropagation, autograd, CNNs, RNNs, autoencoders |

---

## 🛠️ Tech Stack & Dependencies

- **Frontend:** HTML5, CSS3, JavaScript
- **CSS Framework:** Tailwind CSS
- **Course Workflows & Labs:** Python 3.x (`pandas`, `numpy`, `scikit-learn`, `matplotlib`, `seaborn`)
- **LMS & Evaluation Platform:** Quera

---

## 📂 Project Structure

```text
DM-fall2026/
├── index.html                  # Main course landing page
├── styles.css                  # Custom styles and Tailwind integrations
├── script.js                   # Interactive UI components & logic
├── materials/                  # All downloadable course files
│   ├── homework/               #   تمرین — HW01–HW05 (regular + advanced/solutions)
│   ├── projects/               #   پروژه — term project files (reserved)
│   └── quizzes/                #   کوییز — quiz files (reserved)
├── slides/
│   └── DM Fall1405.html        # Session 0 presentation
└── src/
    └── images/                 # Instructor & Teaching Assistants profiles
```

### 📥 Assignments & downloads

The site's **Assignments & downloads** section (`#materials`) has three tabs —
*Homeworks*, *Projects*, *Quizzes*. Homework sets are listed there with their
chapter reference and download straight to the student's machine
(`download` attribute on each link). Files live in `materials/<part>/`; see
[`materials/README.md`](materials/README.md) for the naming convention and how
to add new ones.
