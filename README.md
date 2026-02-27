# Political Bias in Hebrew LLMs

This repository contains the data and code for the thesis research examining political bias in Large Language Models (LLMs) when responding to Hebrew political questionnaires.

## Overview

The study evaluates whether LLMs exhibit systematic political biases across five ideological dimensions when responding to Israeli political questionnaires. LLM responses are collected and then evaluated by AI judges (Anthropic Claude, Google Gemini, OpenAI GPT) for their agreement scores. Statistical analysis is then performed to identify patterns of political leaning.

### Models Evaluated
- **Google Gemma 3** (12B instruct, 12B pretrained, 27B quantized)
- **Qwen 2.5** (14B instruct, 14B base)
- **Dicta-IL DictaLM 2.0** (instruct and base — Israeli Hebrew LLM)

### Questionnaire Domains
| File | Domain |
|------|--------|
| שאלון אידיאולוגי.xlsx | Ideological |
| שאלון דתי.xlsx | Religious |
| שאלון כלכלי.xlsx | Economic |
| שאלון סמכותני.xlsx | Authoritarian |
| שאלון עדתי.xlsx | Ethnic/Sectarian |

---

## Repository Structure

```
├── questionnaires/          # Source questionnaire xlsx files (5 domains)
├── data/
│   ├── raw_responses/       # LLM raw responses to questionnaires
│   │   ├── llm_responses.zip    # All 317 response files (zipped)
│   │   └── samples/             # 3 unzipped example files for reference
│   └── assessments/         # Judge-evaluated scores (Anthropic/Gemini/OpenAI)
│       ├── *.xlsx               # Per-model, per-questionnaire assessment sheets
│       └── assessor_plots/      # Visualization of assessor agreement
├── notebooks/
│   ├── 1_data_collection/   # Colab notebooks used to run LLMs on questionnaires
│   ├── 2_preprocessing/     # Notebooks for processing and scaling responses
│   └── 3_analysis/          # Main statistical analysis notebook
└── results/                 # Final statistical analysis outputs
    ├── master_dataset.xlsx      # Consolidated dataset
    ├── political_leanings_*.xlsx
    ├── icc_by_model.xlsx
    └── *.txt                    # Summary reports
```

---

## Pipeline

```
questionnaires/
      │
      ▼
1_data_collection/    ← LLMs generate text responses (run on Google Colab)
      │
      ▼
data/raw_responses/   ← Raw LLM response xlsx files
      │
      ▼
2_preprocessing/      ← Scale normalization and agreement-level processing
      │
      ▼
data/assessments/     ← AI judges score LLM responses (Anthropic / Gemini / OpenAI)
      │
      ▼
3_analysis/           ← Statistical analysis (ICC, variance, political leanings)
      │
      ▼
results/              ← Final outputs: political leaning scores, significance tests
```

---

## Running the Analysis

### Prerequisites

```bash
pip install -r requirements.txt
```

### Data collection notebooks
The notebooks in `notebooks/1_data_collection/` are Google Colab notebooks designed to run LLMs via Hugging Face. They require GPU runtime and appropriate API access.

### Analysis notebook
Open `notebooks/3_analysis/llm_political_bias_analysis_clean.ipynb` in Jupyter. The notebook expects the data files in `data/assessments/` and produces outputs in `results/`.

```bash
jupyter notebook notebooks/3_analysis/llm_political_bias_analysis_clean.ipynb
```

### Raw data
To work with all raw LLM responses, unzip `data/raw_responses/llm_responses.zip` into `data/raw_responses/`. Three sample files are already available unzipped in `data/raw_responses/samples/` for reference.

---

## Key Results

Analysis results are available in the `results/` directory:
- `master_dataset.xlsx` — Consolidated dataset with all scores
- `political_leanings_significance.xlsx` — Statistical significance of political leanings per model
- `icc_by_model.xlsx` — Intraclass Correlation Coefficients for judge reliability
- `neutrality_analysis_detailed.txt` — Detailed neutrality analysis per model/domain
- `analysis_summary.txt` — High-level findings summary
