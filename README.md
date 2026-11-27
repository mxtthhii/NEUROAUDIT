# 🧠 NEUROAUDIT

### Reproducibility & Statistical-Rigor Audit of Published Brain-MRI Deep Learning Papers

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white)

[![Live Demo](https://img.shields.io/badge/Live_Demo-Launch_NEUROAUDIT-00C853?style=for-the-badge)](https://neuroaudit-seven.vercel.app/#overview)

## 📌 Project Overview

NEUROAUDIT is an interactive research-audit platform designed to investigate the reproducibility, methodological reliability, and statistical rigor of published deep learning studies in brain MRI.

Rather than developing another neural network architecture, NEUROAUDIT focuses on evaluating the scientific evidence behind existing medical AI research.

The platform provides a structured audit workflow covering data leakage, preprocessing boundaries, statistical inference, metric integrity, computational reproduction, and evidence reporting.

## 🎯 Objectives

- Identify potential data leakage and methodological risks.
- Examine patient-level and longitudinal data-split integrity.
- Assess statistical significance and confidence intervals.
- Evaluate classification and segmentation metrics.
- Support transparent and reproducible medical AI research.
- Organize audit findings into structured evidence dossiers.

## ✨ Key Features

| Module | Description |
|---|---|
| Paper Library | Organize research papers and their metadata |
| Paper Claims & Protocol | Examine published methodologies and performance claims |
| Code & Environment Audit | Review dependencies, configurations, and code provenance |
| Dataset Provenance | Examine dataset origins and cohort information |
| Preprocessing Audit | Investigate preprocessing boundaries |
| Leakage Investigation | Explore patient-level overlap and data contamination risks |
| Statistical Rigor | Explore confidence intervals and hypothesis testing |
| Metric Integrity | Examine classification and segmentation metrics |
| Reproduction Lab | Provide a structured reproduction workflow interface |
| Evidence Dossier | Organize audit findings and supporting evidence |

## 🧬 Target Research Datasets

| Dataset | Research Application |
|---|---|
| ADNI | Alzheimer's disease and cognitive impairment classification |
| OASIS | Dementia staging and longitudinal MRI analysis |
| BraTS | Brain tumour segmentation |
| AIBL | External validation and cross-cohort evaluation |

## 📊 Statistical & Machine Learning Concepts

- Patient-level data splitting
- Data leakage investigation
- Bootstrap confidence intervals
- Paired hypothesis testing
- Bonferroni correction
- Benjamini-Hochberg FDR correction
- Sensitivity and specificity
- Balanced accuracy
- ROC-AUC and F1-score
- Dice similarity coefficient
- SHA-256 evidence integrity

## 🏗️ System Workflow

```mermaid
flowchart TD
    A[Research Paper] --> B[Claim and Protocol Analysis]
    B --> C[Code and Environment Audit]
    C --> D[Dataset Provenance]
    D --> E[Preprocessing Audit]
    E --> F[Split Integrity and Leakage Investigation]
    F --> G[Reproduction Workflow]
    G --> H[Statistical and Metric Analysis]
    H --> I[Evidence Dossier]
    I --> J[Audit Report]
```

## 🛠️ Technology Stack

| Category | Technologies |
|---|---|
| Frontend | HTML5, CSS3, JavaScript |
| Report Generation | Python |
| Browser Storage | Local Storage |
| Deployment | Vercel |
| Version Control | GitHub |
| Research Domain | Machine Learning, Deep Learning, Medical AI, Statistical Analysis |

## 📂 Project Structure

```text
NEUROAUDIT/
├── assets/
│   ├── images/
│   └── logo/
├── index.html
├── style.css
├── script.js
├── generate_project_report.py
├── vercel.json
└── README.md
```

## 🚀 Getting Started

### Clone the repository

```bash
git clone https://github.com/mxtthhii/NEUROAUDIT.git
cd NEUROAUDIT
```

### Run locally

Open `index.html` in a modern web browser.

Alternatively, with Python installed, start a local server:

```bash
python3 -m http.server 8000
```

Open the following URL in your browser:

```text
http://localhost:8000
```

## 🌐 Live Application

Explore the deployed NEUROAUDIT platform:

**https://neuroaudit-seven.vercel.app/#overview**

## 🔬 Current Project Status

NEUROAUDIT is an interactive research-audit prototype demonstrating a structured workflow for evaluating medical AI studies.

The current implementation includes illustrative paper records, interactive analysis interfaces, and evidence-reporting views. Full independent model reproduction, automated dataset-level validation, and scientific verification remain areas for further development.

## 🔮 Future Enhancements

- Automated research paper ingestion
- Backend database integration
- Automated patient-level leakage detection
- PyTorch and MONAI reproduction pipelines
- Validated statistical analysis engine
- External dataset validation
- Secure evidence storage
- Automated audit report generation

## 🎓 Academic Information

- **Institution:** VIT Chennai
- **Programme:** B.Tech Computer Science and Engineering – Artificial Intelligence and Machine Learning
- **Domain:** Machine Learning and Medical AI Research
- **Year:** 2026

## 👨‍💻 Developer

**Mathiyazhagan M**

[![GitHub](https://img.shields.io/badge/GitHub-mxtthhii-181717?style=for-the-badge&logo=github)](https://github.com/mxtthhii)

---

*Promoting transparency, reliability, and reproducibility in medical artificial intelligence.*

⭐ If you find this project interesting, consider starring the repository.
