# Faithful Report Generation with LLMs

## Project Overview

This project investigates the faithfulness of Large Language Models (LLMs) in generating structured reports from official Department of Justice (DOJ) press releases. The goal is to compare a baseline model that generates reports using only titles against a grounded model that uses titles and cleaned release text, and to evaluate whether grounding improves factual accuracy and reduces hallucinations.

The project was conducted as part of the workshop **Faithful Report Generation with LLMs** at the University of Constantine 2, during the 2026–2027 academic year.

The project covers dataset preparation and exploratory data analysis, report generation, automatic claim checking, and evaluation using text-overlap metrics.

### Final Project Report

The complete final report covering Parts 1–4, including dataset preparation, exploratory data analysis, report generation, automatic claim verification, text-overlap metrics, evaluation results, and error analysis, is available here:

[**Read the Final Project Report (PDF)**](docs/Faithful_Report_Generation_Final_Report.pdf)

---

## Project Objectives

- Prepare and analyze a dataset of DOJ press releases.
- Build a title-only baseline report generator.
- Develop a grounded report generator using cleaned source text.
- Evaluate factual consistency through an automatic claim checker.
- Validate the checker using controlled error injection.
- Compare factual faithfulness with BLEU, ROUGE, and BERTScore.
- Analyze the limitations of text-overlap metrics in factual report evaluation.

---

# Part 1 — Dataset Preparation and Exploratory Data Analysis

## Dataset

The dataset was collected from Department of Justice press releases.

The original dataset contained duplicate records and missing or incomplete fields. Dataset preparation involved cleaning, deduplication, handling missing information, and preparing the data for report generation and evaluation.

### Dataset Preparation

- Data cleaning and preprocessing.
- Duplicate detection and removal.
- Missing-value analysis and treatment.
- Text cleaning and preparation.
- Topic analysis and topic imputation.
- Selection of fraud-related releases for the downstream experiments.

### Exploratory Data Analysis

The exploratory analysis examined:

- DOJ press releases over time.
- Monthly distribution of releases.
- Fraud-related releases over time.
- Most frequent DOJ issuing offices.
- Most frequent DOJ topics.
- Distribution of cleaned body-text length.

### Part 1 Deliverables

- Dataset preparation and EDA notebook.
- Cleaned dataset.
- Selected fraud-related dataset.
- Facts sheet.
- EDA figures.
- Data card.

---

# Part 2 — Report Generation

## Objective

Part 2 compares two report-generation approaches to evaluate the impact of grounding an LLM in the source text.

### Baseline Generator

The baseline model receives only the title of a DOJ press release and generates a structured report.

This approach tests how much factual information the model can produce from limited information.

### Grounded Generator

The grounded model receives the title and cleaned body text of the original DOJ press release.

This approach allows the model to use the source document to generate factual reports.

### Generated Fields

The generated reports include the following fields:

- `defendant_name`
- `total_amount`
- `case_stage`
- `sentence`
- `date`
- `summary`

### Model Configuration

| Parameter | Value |
|---|---|
| Provider | Groq |
| Model | `openai/gpt-oss-20b` |
| Temperature | 0 |
| Seed | 42 |
| Maximum tokens | 4096 |
| JSON mode | Enabled |
| Reasoning effort | Low |

### Generation Results

Both generators produced valid JSON outputs for all 30 evaluated examples.

| Metric | Baseline | Grounded |
|---|---:|---:|
| Valid JSON outputs | 30/30 | 30/30 |
| Supported total amount (initial evaluation) | 13.33% | 86.67% |
| Supported defendant name (initial evaluation) | 0% | 100% |

These initial results suggest that providing the source text improves the model's ability to generate supported factual information.

### Part 2 Deliverables

- Baseline report generation notebook.
- Grounded report generation notebook.
- Generated reports.
- Generation comparison results.

---

# Part 3 — Automatic Claim Checker

## Objective

Part 3 introduces an automatic checker that evaluates whether the generated report fields are supported by the facts sheet and the original DOJ release.

Each generated field is assigned a label:

- **Correct:** The generated information is supported and matches the available facts.
- **Wrong:** A supported fact exists, but the report differs from it or omits it.
- **Invented:** The generated report contains unsupported information.
- **Not stated:** The source does not provide the information, and the report correctly indicates its absence.

The checker evaluates the five factual fields:

- `defendant_name`
- `total_amount`
- `case_stage`
- `sentence`
- `date`

## Checker Validation

The checker was validated using controlled error injection.

Artificial errors were introduced into report fields to assess whether the checker could detect them.

| Metric | Result |
|---|---:|
| Injected errors | 150 |
| Errors detected | 150/150 |
| Detection rate | 100% |
| False alarms | 2 |
| Clean fields | 148 |
| False-alarm rate | 1.35% |

The validation demonstrates that the checker detected all injected errors in the validation experiment, although it also incorrectly flagged two clean fields.

## Faithfulness Evaluation

The checker was applied to 150 factual fields for each generator.

### Baseline Generator

| Label | Count | Percentage |
|---|---:|---:|
| Correct | 30 | 20.00% |
| Wrong | 92 | 61.33% |
| Invented | 27 | 18.00% |
| Correctly Not Stated | 1 | 0.67% |

- Reported or hallucinated claims: 149/150 fields.
- Hallucination rate among reported claims: 79.87%.
- Supported-field omissions: 0.

### Grounded Generator

| Label | Count | Percentage |
|---|---:|---:|
| Correct | 85 | 56.67% |
| Wrong | 46 | 30.67% |
| Invented | 6 | 4.00% |
| Correctly Not Stated | 13 | 8.67% |

- Reported or hallucinated claims: 120/150 fields.
- Hallucination rate among reported claims: 29.17%.
- Supported-field omissions: 17 (11.33%).

The grounded generator achieved a substantially higher proportion of correct fields and a lower hallucination rate compared with the baseline.

## Part 3 Figures

The Part 3 evaluation includes figures illustrating the checker results and validation performance.

- Checker evaluation results.
- Error-injection validation.
- Generator field-level comparison.
- Faithfulness analysis.

### Part 3 Deliverables

- Automatic claim checker.
- Checker validation notebook.
- Field-level evaluation results.
- Error-injection validation results.
- Evaluation figures.

---

# Part 4 — Faithfulness versus Text-Overlap Metrics

## Objective

Part 4 investigates whether traditional text-overlap metrics can reliably reflect the factual faithfulness of generated reports.

The generated reports were evaluated using:

- **BLEU**
- **ROUGE**
- **BERTScore**

These metrics were compared with the automatic checker results from Part 3.

## Text-Overlap Evaluation

The text-overlap metrics were computed against reference texts, including full-text and teaser references.

The evaluation examines whether higher text similarity corresponds to more factually faithful reports.

### Figure: Text-Overlap Metrics

`week7_plot4_text_metrics.png`

This figure compares BLEU, ROUGE, and BERTScore across the baseline and grounded generators using different reference texts.

The grounded reports generally achieved higher text-overlap scores. However, BERTScore values were relatively high for both generators and did not always clearly distinguish their factual performance.

### Figure: Checker versus ROUGE-L

`week7_plot5_checker_vs_rouge.png`

This figure compares the number of problematic factual fields identified by the checker against ROUGE-L F1 scores for individual reports.

The grounded reports generally contained fewer problematic factual fields than baseline reports.

The baseline reports typically contained 3–5 problematic fields, while the grounded reports generally contained 1–3 problematic fields.

## Error Analysis

The analysis highlights the differences between text similarity and factual faithfulness.

Text-overlap metrics measure linguistic similarity between generated and reference texts. They do not directly verify whether individual factual claims are supported by the original source.

A report may achieve a relatively high ROUGE or BERTScore while still containing incorrect or unsupported information.

The checker provides a complementary evaluation by examining individual factual fields against the available evidence.

## Limitations

- The checker depends on the quality and completeness of the facts sheet.
- The evaluation uses a relatively small sample.
- Experiments were conducted using a limited model configuration.
- Text-overlap metrics do not directly measure factual correctness.
- Reference choice can influence BLEU, ROUGE, and BERTScore.
- Checker validation through synthetic error injection does not guarantee performance on every type of real-world hallucination.
- The automatic checker may itself introduce errors.

## Future Work

- Improve date extraction and normalization.
- Further audit and improve facts-sheet quality.
- Expand the evaluation dataset.
- Test additional LLMs.
- Investigate NLI-based and paraphrase-aware verification.
- Improve automatic detection of unsupported factual claims.

### Part 4 Deliverables

- Text-overlap evaluation notebook.
- BLEU, ROUGE, and BERTScore results.
- Checker versus ROUGE-L comparison.
- Error analysis.
- Evaluation figures.

---

# Repository Structure

```text
faithful-report-generation-llms/
│
├── docs/
│   ├── Faithful_Report_Generation_Final_Report.pdf
│   └── data_card.md
│
├── notebooks/
│   ├── dataset_preparation_and_eda.ipynb
│   ├── ...
│   └── Faithfulness_versus_Text-Overlap_Metrics.ipynb
│
├── figures/
│   ├── Distribution_of_Cleaned_Body_Length.png
│   ├── DOJ_Per_Month.png
│   ├── Monthly_Fraud_Related.png
│   ├── Top_15_DOJ_Issuing_Offices.png
│   ├── Top_15_DOJ_Topic.png
│   ├── week7_plot4_text_metrics.png
│   └── week7_plot5_checker_vs_rouge.png
│
├── results/
│   ├── part3_generator_field_metrics.csv
│   ├── part3_field_labels.csv
│   └── ...
│
├── data/
│   └── ...
│
└── README.md
```

---

# Technologies

- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- NLP
- LLMs
- Groq API
- JSON
- BLEU
- ROUGE
- BERTScore

---

# Conclusion

This project investigates the factual faithfulness of LLM-generated reports using a comparison between title-only and source-grounded generation.

The results indicate that grounding the generation process in the original source text improves factual performance and reduces hallucinations compared with title-only generation.

The automatic checker provides a field-level evaluation of factual claims, while BLEU, ROUGE, and BERTScore provide complementary measures of textual similarity.

The findings highlight the importance of evidence-grounded generation and the limitations of relying exclusively on text-overlap metrics when evaluating the factual reliability of LLM-generated reports.

