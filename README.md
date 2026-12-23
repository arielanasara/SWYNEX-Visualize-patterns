# Task 03: Visualize patterns (simulated gene expression)

## How to run

    pip install pandas numpy matplotlib jupyter
    jupyter nbconvert --to notebook --execute --inplace visualize_patterns.ipynb

Run from this folder. Built with pandas 3.0.6, numpy 2.5.4, matplotlib 3.11.2.

## Workflow

input/practice-data3.csv + input/normalized_counts.csv (Task 02) → checks → log2(CPM + 1) → 3 plots, summary table, validation

## Provenance

- 160 rows, 160 samples, 8 genes. Synthetic data supplied by the course; no licence text came with it.
- practice-data3.csv is byte-identical to the Task 02 input. SHA-256: 9d2e5ee3c655d258f3e030ef04359aa374d06d8130924bfdba613a755d16c9b8
- normalized_counts.csv is copied from the Task 02 repository; the notebook recomputes CPM and checks that it matches.

## Decisions

| Decision | Reason |
|---|---|
| log2(CPM + 1) on the y-axis | Comparable across library sizes, and the spread stays readable. |
| Show every point plus the median | Groups are small; bars or boxes alone would hide that. |
| One pair of groups per gene | Pooling genes can hide opposite directions. |
| No heatmap, PCA or clustering | Each sample has only one gene, so there is no sample × gene matrix. |
| No p-values | The task is descriptive and the data are simulated. |
| Blue circles and orange triangles | Readable with colour blindness and in grayscale. |

## What the plots show

- Pooled, the comparison median is slightly higher (13.10 vs 12.89 in log2 CPM+1).
- By gene, comparison is higher in 5 genes and lower in 3. The largest gap is GENE-004 (-1.29).
- The two groups overlap widely in every gene.
- Raw-count medians are higher in control, CPM medians are higher in comparison.

These are descriptions of this file only. They do not show that `condition` causes a change in expression.

## Summary by gene

Medians are log2(CPM + 1). Difference is comparison minus control.

| Gene | n control | n comparison | Median control | Median comparison | Difference |
|---|---|---|---|---|---|
| GENE-001 | 9 | 11 | 12.80 | 13.19 | +0.39 |
| GENE-002 | 10 | 10 | 12.61 | 13.09 | +0.48 |
| GENE-003 | 15 | 5 | 12.34 | 12.56 | +0.22 |
| GENE-004 | 11 | 9 | 13.84 | 12.55 | -1.29 |
| GENE-005 | 11 | 9 | 12.89 | 13.41 | +0.52 |
| GENE-006 | 9 | 11 | 13.50 | 13.10 | -0.39 |
| GENE-007 | 11 | 9 | 13.46 | 13.06 | -0.40 |
| GENE-008 | 9 | 11 | 12.70 | 13.07 | +0.37 |

## Plots

![Expression by condition, all genes pooled](output/01_by_condition.png)

![Expression by gene and condition](output/02_by_gene.png)

![Raw count and CPM by condition](output/03_raw_vs_cpm.png)

## Limitations

- Synthetic data; no biological conclusion can be drawn.
- Group sizes are small and uneven (GENE-003: 15 control, 5 comparison).
- Task 02 found that raw counts do not grow with library size, so CPM may inflate small libraries.
- CPM does not correct for gene length or composition bias.

## Validation

Five checks in output/validation.csv: normal, empty, missing value, constraint violation, group sizes.
The observed results are also visible in the executed notebook.
