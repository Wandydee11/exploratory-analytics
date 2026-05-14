# HR Performance Analysis — Quarto Document (Yewande dataset)

This bundle contains a **reproducible Quarto document** that follows
the required submission rubric (Executive Summary → Professional
Disclosure → Data Collection & Sampling → Data Description → five
technique sections → Integrated Findings → Limitations → References →
AI Usage Statement) and answers the research question specified in
the workbook's `Instructions` sheet:

> **Which workforce factors most strongly influence employee
> performance in a digital technology company?**

## Files

| File | Purpose |
|---|---|
| `HR_Yewande_Performance_Analysis.qmd` | The reproducible Quarto source — open and render this |
| `hr_team_survey_data- Yewande.xlsx` | The 103-row × 12-column performance-appraisal dataset (sheet `Performance Appraisal`) |
| `HR_Yewande_Quarto_README.md` | This file — render instructions |

## Five techniques applied

The dataset is small (n = 103, 8 departments) and the brief is the
**Exploratory & Inferential Analytics** family:

1. **EDA** — distributions, missingness, outlier checks
2. **Data Visualisation** — five required visuals (performance
   distribution, training by department, attendance distribution,
   training × performance scatter, attendance × performance scatter)
3. **Hypothesis Testing** — H1: training ↔ performance (Pearson
   correlation test); H2: performance differs by department (one-way
   ANOVA)
4. **Correlation Analysis** — correlation matrix and heatmap on
   Tenure, Training Hours, Attendance, FY 24/25 Score, FY 25/26 Score,
   YOY Comparison
5. **Regression** — simple OLS (Score_2526 ~ Training + Attendance +
   Tenure) plus an extended model that adds Department dummies

## Render

```bash
# install once
pip install pandas numpy scipy statsmodels scikit-learn openpyxl matplotlib jupyter

# render
quarto render HR_Yewande_Performance_Analysis.qmd            # HTML
quarto render HR_Yewande_Performance_Analysis.qmd --to docx  # Word
quarto render HR_Yewande_Performance_Analysis.qmd --to pdf   # PDF (needs TinyTeX)
```

## Reference values (cross-check after first render)

| Quantity | Expected |
|---|---|
| Sample size | n = 103 |
| Departments | 8 |
| Mean FY 25/26 score | 3.21 / 5 |
| H1 — Pearson r (Training ↔ Score_2526) | **−0.195, p = 0.048** |
| H2 — ANOVA F (Score by Department) | **5.77, p < 0.001** |
| Strongest non-mechanical correlation | Score_2526 ↔ Score_2425  r = +0.23 |
| Simple-model R² (Training + Attendance + Tenure) | 0.048 (n.s.) |
| Extended-model R² (+ Department dummies) | **0.348** |

## Headline finding

**Department membership explains far more performance variance than
training, attendance or tenure combined** (R² lifts from 5 % to 35 %
purely by adding department dummies). The negative training–
performance correlation is most likely a *selection* artefact —
training assigned reactively to weaker performers — and should be
investigated rather than treated as a causal claim.

## Notes

- The historic-year score columns contain `'-'` placeholders for
  employees who weren't yet on the books; the loader coerces them to
  `NaN` and ignores them in the regressions.
- The `Biannual VS End of Year` column is essentially empty (1 of 103)
  and is dropped on load.
- All random draws and bootstrap procedures are seeded for byte-
  identical reruns.
- Treat employee identifiers as confidential under NDPA 2023; do not
  circulate the rendered output outside the People Committee without
  redaction review.
