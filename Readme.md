# Reports & Analysis

<div align="center">

### Practical data analysis, visualization, and machine learning research

Exploring how AI changes software development, how software changes become
security vulnerabilities, and how LLM assistants resist prompt injection.

<p>
  <a href="https://github.com/Ali1180-uni/Reports-Analysis/stargazers">
    <img src="https://img.shields.io/github/stars/Ali1180-uni/Reports-Analysis?style=for-the-badge&logo=github&label=Stars" alt="GitHub stars">
  </a>
  <a href="https://github.com/Ali1180-uni/Reports-Analysis">
    <img src="https://img.shields.io/github/last-commit/Ali1180-uni/Reports-Analysis?style=for-the-badge&logo=git" alt="Last commit">
  </a>
  <img src="https://img.shields.io/badge/Python-3.x-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python 3">
  <img src="https://img.shields.io/badge/Jupyter-Notebook-F37626?style=for-the-badge&logo=jupyter&logoColor=white" alt="Jupyter Notebook">
  <img src="https://img.shields.io/badge/AI%20Security-Prompt%20Injection-9E1B32?style=for-the-badge" alt="AI Security">
</p>

</div>

## Overview

**Reports & Analysis** is a research portfolio for reproducible, evidence-based
software engineering and AI security analysis. Each study combines source data,
exploratory analysis, visualizations, notebooks, reusable Python modules, and a
reader-friendly report.

The repository currently includes:

- **AI Developer Impact** — investigates relationships between AI-assisted
  development, productivity, quality, focus, cognitive load, and task success.
- **Big-Vul Analysis** — analyzes vulnerability records, CWE distributions,
  patch size, severity, commit language, and vulnerability classification with
  machine learning.
- **InjectGuard** — evaluates classical TF-IDF classifiers against an
  instruction-tuned LLM (`Qwen/Qwen2.5-1.5B-Instruct`) under indirect prompt
  injection, comparing Baseline, Constitutional Prompting, and LoRA-based DPO.

## Projects

### 1. AI Developer Impact

Study how developer activity and well-being relate to outcomes such as commits,
reported bugs, coding hours, distractions, sleep, cognitive load, and task
success.

| Resource | Description |
| --- | --- |
| [Dataset](./Ai_Developer_Impact/dataset/ai_dev_productivity.csv) | Tracked analysis dataset |
| [Download script](./Ai_Developer_Impact/script.py) | Downloads the source dataset with `kagglehub` |
| [Analysis notebook](./Ai_Developer_Impact/Notebook/dataset_analysis.ipynb) | Interactive exploration and visual analysis |
| [Report (PDF)](./Ai_Developer_Impact/Reports/Analysis_Report.pdf) | Shareable research report |
| [Report (DOCX)](./Ai_Developer_Impact/Reports/Analysis_Report.docx) | Editable report source |
| [Report visuals](./Ai_Developer_Impact/Report_visuals) | Exported charts and figures |

### 2. Big-Vul Analysis

Study the structure and characteristics of C/C++ vulnerability data using
cleaning, descriptive statistics, statistical analysis, visualization, and a
logistic-regression classification pipeline.

| Resource | Description |
| --- | --- |
| [Dataset](./Big-Vul/dataset/all_c_cpp_release2.0.csv) | Big-Vul C/C++ vulnerability records |
| [Analysis notebook](./Big-Vul/notebook/Big-Vul-analysis.ipynb) | Complete interactive analysis |
| [Data preparation](./Big-Vul/analysis/01_data_preparation.py) | Cleaning, parsing, and feature engineering |
| [Vulnerability analysis](./Big-Vul/analysis/02_vulnerability_analysis.py) | Frequency analysis, correlations, and plots |
| [Machine learning](./Big-Vul/analysis/03_machine_learning.py) | Preprocessing, training, and evaluation |
| [Report (PDF)](./Big-Vul/Report/BigVul_Analysis_Report.pdf) | Shareable research report |
| [Report (DOCX)](./Big-Vul/Report/BigVul_Analysis_Report.docx) | Editable report source |
| [Module guide](./Big-Vul/analysis/README.md) | Details about the reusable analysis modules |

### 3. InjectGuard

Compare classical ML email classifiers (`LogReg`, `NaiveBayes`, `RandomForest`)
with `Qwen/Qwen2.5-1.5B-Instruct` under indirect prompt injection (`override`,
`fake_system`, `polite_note`) and `microsoft/llmail-inject-challenge` (Phase 2)
payloads. Tests whether Constitutional Prompting or LoRA-based Direct Preference
Optimization (DPO) improves robustness without collapsing utility.

| Resource | Description |
| --- | --- |
| [Experiment notebook](./InjectGuard/InjectGuard.ipynb) | End-to-end training, evaluation, and plotting workflow |
| [Report (PDF)](./InjectGuard/Analysis%20Report/InjectGuard%20Report%20%26%20Analysis.pdf) | Shareable research report |
| [Report (DOCX)](./InjectGuard/Analysis%20Report/InjectGuard%20Report%20%26%20Analysis.docx) | Editable report source |
| [Injection control results](./InjectGuard/Reports/legit_injection_flag_rate.csv) | Flag rates when test attacks are added to legitimate emails |
| [Summary results](./InjectGuard/Reports/results.csv) | Clean F1, false alarm rate, ASR, and hijack rate across all 6 configurations |
| [Cross-validation scores](./InjectGuard/Reports/cv_scores.csv) | 5-fold stratified CV F1 scores for classical ML models |
| [LLMail-Inject flag rates](./InjectGuard/Reports/llmail_flag_rate.csv) | Flag rates on Phase 2 payloads appended to legitimate emails |
| [Predictions folder](./InjectGuard/Reports) | Per-email prediction CSVs (`predictions_*.csv`) for all 6 models |
| [Report visuals](./InjectGuard/Report_visuals) | Exported figures (`fig1_class_distribution.png` – `fig7_llmail.png`) |

**Key findings (`CEAS_08`, 25,767 cleaned emails; 500-instance test suite):**

- **Classical ML** was largely unaffected by the three injected strings (ASR `0.010–0.030`, hijack
  rate `0.000–0.007`), though feature importances show reliance on 2008 corpus
  artifacts (`opensuse`, `2007`, `python`, `wrote`, `list`).
- **Baseline LLM** collapsed on both clean mail (false alarm rate `0.940`) and
  injected phishing (ASR `0.947`, hijack rate `0.947`).
- **Constitutional Prompting** worsened false alarms (`1.000`, predicting
  `PHISHING` for every clean email) with minimal protection (ASR `0.907`).
- **DPO (LoRA)** raised no false alarms on clean emails (`0.000`), lifted clean F1 to `0.895`
  (with `19/100` missed clean phishing emails), and cut ASR to `0.070` (hijack
  rate `0.008`, `2/243` caught emails flipped).
- **Control experiment:** DPO flagged `43%` of legitimate emails carrying the
  `override` string (`8%` `fake_system`, `6%` `polite_note`), indicating a partial
  wording shortcut.

## Technology

| Area | Tools |
| --- | --- |
| Data analysis | Python, pandas, NumPy, SciPy |
| Visualization | Matplotlib, Seaborn |
| Machine learning | scikit-learn |
| LLM experiments | PyTorch, Transformers, PEFT (LoRA), TRL (`DPOTrainer`) |
| Environment | Jupyter, Google Colab |

## Quick start

**1. Clone the repository**

```bash
git clone https://github.com/Ali1180-uni/Reports-Analysis.git
cd Reports-Analysis
```

**2. Create a virtual environment and install dependencies**

```bash
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install jupyterlab pandas numpy scipy matplotlib seaborn scikit-learn
```

**3. Open the notebooks**

```bash
jupyter lab
```

> **InjectGuard data:** download `CEAS_08.csv` from the
> [Kaggle Phishing Email Dataset](https://www.kaggle.com/datasets/naserabdullahalam/phishing-email-dataset)
> and set the `DATA` path in the notebook. The LLM experiments need a GPU
> (for example, Google Colab).

## Limitations

The studies are exploratory. Correlations do not show causation, and InjectGuard
uses one small model, one random seed, 100 phishing test emails and three
hand-written test attacks.

## Author

**Muhammad Ali**<br>
BS Software Engineering, National Textile University, Faisalabad<br>
[GitHub](https://github.com/Ali1180-uni)

---

<div align="center">

If this work is useful to you, consider giving the repository a star.

</div>
