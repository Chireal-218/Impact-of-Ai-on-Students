# Impact of Generative AI on Students — Academic & Mental Health Analysis

[![Python](https://img.shields.io/badge/Python-3.10+-blue.svg)](https://www.python.org/)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange.svg)](https://jupyter.org/)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

A comprehensive data analysis project exploring how generative AI tool usage affects 50,000 students' academic performance, skill development, mental health, and burnout risk.

## Preview

![Inverted U-Curve](charts/04_inverted_u_curve.png)

> **Key Finding**: GenAI usage exhibits a pronounced inverted U-shaped relationship with GPA improvement — peaking at 5-15 hours per week — while strict institutional bans fail to reduce actual usage but elevate exam anxiety by 18.7%.

## Quick Links

- [Full Analysis Report (English)](EN_AI_Student_Impact_Analysis_Report.md) — Consulting-grade report with embedded charts
- [Jupyter Notebook](ai_student_impact_analysis.ipynb) — Complete data analysis pipeline

## Dataset

The dataset contains 50,000 records across 15 original fields, covering:

| Dimension | Fields |
|-----------|--------|
| **Academic** | Pre-Semester GPA, Post-Semester GPA |
| **AI Behavior** | Weekly GenAI Hours, Primary Use Case, Tool Diversity, Prompt Engineering Skill |
| **Mental Health** | Exam Anxiety Level, Burnout Risk Level, Perceived AI Dependency |
| **Context** | Major Category, Year of Study, Institutional Policy, Paid Subscription |

## Key Findings

### 🎓 Academic Performance
- **87.5%** of students improved their GPA post-semester (mean: **+0.203**)
- Pre-Post GPA correlation: **r = 0.927** — strong path dependency
- Traditional study hours are the strongest actionable predictor of GPA improvement (r = 0.376)

### 📈 The Inverted U-Curve
- Optimal GenAI usage: **5-15 hours/week** (GPA change: **+0.227**)
- Beyond 25 h/week, marginal benefit drops to near zero
- High-usage students (>20 h/week) represent 10.0% of the sample and show elevated anxiety (5.62/10) and reduced skill retention (70.25)

### 🛠️ Use Case Quality Matters
- **Debugging/Troubleshooting**: Best outcomes — +0.249 GPA change, 78.07 skill retention
- **Direct Answer Generation**: Worst outcomes — +0.133 GPA change, 73.72 skill retention
- Prompt Engineering Skill (Advanced vs Beginner): **+0.063 GPA advantage**, **+11 points** skill retention

### 🧠 Mental Health
- High-burnout students use AI **3.28× more** than low-burnout peers (15.22 vs 4.64 h/week)
- AI dependency acts as a mirror: as self-rated dependency rises from 1→10, anxiety increases 102% while skill retention drops 16.4%
- Dependency level **6-7** is the critical threshold for multi-metric deterioration

### 📋 Policy Impact

| Policy | GPA Change | Anxiety | GenAI Hours |
|--------|------------|---------|-------------|
| Allowed With Citation | **+0.208** | 4.12 | 8.42 |
| Actively Encouraged | +0.206 | 4.12 | 8.48 |
| Strict Ban | +0.187 | **4.89** | 8.37 |

**Bans do not reduce actual usage** — but they significantly increase exam anxiety.

## Project Structure

```
├── README.md                                    # You are here
├── EN_AI_Student_Impact_Analysis_Report.md       # Full English analysis report with charts
├── ai_student_impact_analysis.ipynb              # Jupyter notebook analysis pipeline
└── charts/                                       # Generated chart images (12 charts)
    ├── 01_gpa_genai_distributions.png
    ├── 02_gpa_by_major.png
    ├── 03_gpa_by_year.png
    ├── 04_inverted_u_curve.png
    ├── 05_use_case_comparison.png
    ├── 06_burnout_analysis.png
    ├── 07_policy_impact.png
    ├── 08_prompt_skill.png
    ├── 09_correlation_heatmap.png
    ├── 10_dependency_trends.png
    ├── 11_burnout_paid.png
    └── 12_mirror_effect.png
```

## Getting Started

### Prerequisites

```bash
pip install pandas numpy matplotlib seaborn jupyter
```

### Run the Analysis

1. Clone the repository
2. Open `ai_student_impact_analysis.ipynb` in Jupyter Notebook / JupyterLab / VS Code
3. Run all cells sequentially

The notebook uses `seaborn`'s `darkgrid` style for all visualizations.

## Analytical Methods

- **Difference-in-Differences (DID)**: GPA change as the primary outcome metric
- **Group Aggregation**: Stratified analysis by major, year, use case, policy regime, and burnout level
- **Correlation Matrix**: 9×9 heatmap of key variable relationships
- **Non-linear Trend Analysis**: Inverted U-curve across GenAI hour ranges
- **Interaction Effects**: Cross-analysis of policy × use case, dependency × anxiety, and more

## License

MIT

---

*Dataset source: [Kaggle — Impact of AI on Students: Academic & Mental Health Dataset](https://www.kaggle.com/)*
