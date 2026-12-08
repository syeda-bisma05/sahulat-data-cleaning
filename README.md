# Sahulat Data Cleaning 🧹

**Saylani FemHack 2026 — Sahulat Data Track (Data Cleaning)**
Author: Syeda Bisma ([@syeda-bisma05](https://github.com/syeda-bisma05))

## 📌 Project Overview
This project cleans a messy customer dataset (`customers_messy.csv`, 1,225 rows × 9 columns) so that it becomes reliable and ready for analysis. The work follows a simple, clear flow: load → inspect → clean → validate → visualize → export.

## 🎯 Problems Targeted
- Missing email values
- Duplicate rows
- Duplicate `customer_id` values
- Inconsistent spellings in the `area` column

## 🛠️ What the Notebook Does
1. **Load & inspect** the raw data and keep an untouched copy of the original.
2. **Clean the data** in 4+ steps (missing emails, duplicate rows, duplicate customer IDs, area name standardization), printing before/after counts in the notebook for each step.
3. **Visualize** the cleaned data with 3 charts, each with a short insight.
4. **Validate** the result with 3 test cases.
5. **Export** the final cleaned file as a CSV.

All results, counts and charts are shown inside the notebook outputs.

## ⚠️ Error Handling
File loading and key cleaning steps use `try/except`, so the program shows a clear message instead of crashing (for example, when the CSV file is missing).

## 🔄 Workflow
```mermaid
flowchart LR
    A[Load CSV] --> B[Inspect Data]
    B --> C[Clean Data]
    C --> D[Run Test Cases]
    D --> E[Make Charts]
    E --> F[Export Cleaned CSV]
```

## 📁 Repository Structure
```
sahulat-data-cleaning/
├── Sahulat_Data_Cleaning.ipynb   # Main notebook
├── README.md
└── .gitignore
```

## ▶️ How to Run
1. Open the notebook in [Google Colab](https://colab.research.google.com/drive/1JIDHk9Ux6EopBw0H1ZuumFK4RX7ZGB43)
2. Upload `customers_messy.csv`
3. Run all cells from top to bottom
4. The cleaned CSV is exported at the end of the notebook

## 🧰 Tools Used
Python, Pandas, Matplotlib, Google Colab

## 🤖 AI Tools Declaration
I used **Claude (Anthropic)** as a learning assistant to understand concepts and review my work. I understand every line of the code and can explain it myself.
