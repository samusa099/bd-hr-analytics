<p align="center">
  <img src="assets/cover/bd_hr_analytics_cover.svg" width="78%" alt="BD HR Analytics portfolio cover highlighting Musa and the synthetic HR transformation project" />
</p>

# BD HR Analytics — KAS Ltd. Transformation Case

<p align="center">
  <strong>A fully synthetic Bangladesh export-manufacturing HRBP, people-analytics and operating-transformation portfolio.</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Author-Musa-2563EB?style=for-the-badge" alt="Author Musa" />
  <img src="https://img.shields.io/badge/Data-100%25%20Synthetic-F97316?style=for-the-badge" alt="Synthetic data" />
  <img src="https://img.shields.io/badge/Case-KAS%20Ltd.-0F766E?style=for-the-badge" alt="KAS Ltd case" />
  <img src="https://img.shields.io/badge/Role-HRBP%20%26%20People%20Analytics-7C3AED?style=for-the-badge" alt="HRBP and people analytics" />
  <img src="https://img.shields.io/badge/Power%20BI-Decision%20Model-F2C811?style=for-the-badge&logo=powerbi&logoColor=000000" alt="Power BI" />
  <img src="https://img.shields.io/badge/SQLite-DBeaver-003B57?style=for-the-badge&logo=sqlite&logoColor=white" alt="SQLite and DBeaver" />
</p>

> **Built by Musa (Senior HR Associate, YSSE).** I wrote the KAS Ltd. case, built the SQLite model and designed the 7-page Power BI decision model.

---

## Executive Overview

**KAS Ltd.** is a fictional export-oriented manufacturer operating inside the fictional **XYZ Export Processing Zone, Bangladesh**. It produces niche intimate-apparel products such as underwear, shapewear, technical base layers and private-label essentials for a synthetic portfolio of overseas buyers.

Commercial growth has outpaced the maturity of the company’s people and operating systems. Overtime dependence, specialist-skill shortages, machine downtime, inconsistent supervisor capability, buyer changes, data-quality weaknesses and cross-functional accountability gaps now affect delivery reliability, quality, cost, employee trust and reputation.

The case follows a fictional HR professional, written as **Musa** for this case only, who has five years of experience. The character's career is invented and is not the author's own record. The case traces his progress from:

```text
Senior Executive — HR & People Analytics
        ↓
Acting HRBP Portfolio
        ↓
Assistant Manager — HR Business Partnering & People Analytics
        ↓
Long-term CHRO Capability Pathway
```

> **Synthetic-case notice:** KAS Ltd., XYZ Export Processing Zone, all employees, buyers, incidents, awards and performance outcomes in this repository are fictional. The project must not be represented as a real employer case or verified business impact.

---

## Strategic Case Structure

| Quarter | Management context | HRBP requirement |
|---|---|---|
| Q1 | Strategic reset after buyer escalation, overtime pressure and inconsistent delivery | Establish a controlled workforce and operating baseline |
| Q2 | Growth improves, but culture and management practices institutionalise unevenly | Align workforce planning, manager accountability and cross-functional decisions |
| Q3 | External recognition is followed by a coupled machine, planning, skill and workload failure | Reconstruct the incident without individual blame or unsupported causality |
| Q4 | The Board requests AI, automation and automatic dashboard refresh | Build data governance, role-based reporting and mandatory human review |

[Read the professional case study](docs/CASE_STUDY.md)

---

## Integrated Challenge

The professional challenge requires approximately **10–16 focused hours** and combines:

1. data assurance;
2. SQLite and DBeaver modelling;
3. Excel operational review;
4. Power BI decision pages;
5. Looker Studio management reporting;
6. future-data refresh governance;
7. an HRBP decision memo.

[Open the integrated challenge brief](docs/KAS_LTD_INTEGRATED_CHALLENGE_BRIEF.md)

### Power BI Decision Pages

1. Executive Performance and Risk  
2. Workforce Stability  
3. Production People Risk  
4. Talent and Specialist Skill Pipeline  
5. Manager Capability and Culture  
6. Q3 Incident Reconstruction  
7. Q4 Automation and Governance Readiness  

---

## Data and Evidence Boundary

The repository contains a synthetic analytical baseline for workforce, recruitment, learning and HR KPI practice. The professional KAS Ltd. case also proposes manufacturing-oriented datasets such as machine downtime, quality incidents, production-line KPIs and buyer-order changes.

Proposed datasets must not be treated as published evidence unless the corresponding files are available in the repository or the release practice package.

All analysis must:

- preserve canonical raw data;
- document transformations;
- distinguish supported findings from provisional interpretations;
- avoid presenting before-and-after movement as causal proof;
- retain accountable human judgement for employment decisions.

---

## Analytics Workflow

```mermaid
flowchart LR
    SOURCE[Department source files] --> VALIDATE[Schema and period validation]
    VALIDATE -->|Valid| RAW[Immutable SQLite raw layer]
    VALIDATE -->|Invalid| QUARANTINE[Quarantine and issue log]
    RAW --> CLEAN[Documented SQL clean layer]
    CLEAN --> BI[BI-ready views]
    BI --> EXCEL[Excel operational control]
    BI --> PBI[Power BI decision model]
    BI --> LOOKER[Looker Studio leadership view]
    EXCEL --> REVIEW[Management review]
    PBI --> REVIEW
    LOOKER --> REVIEW
    REVIEW --> HUMAN[Role-based access and human approval]
```

---

## Tools and Platforms

```text
Excel • Power BI • Looker Studio • Python • SQL • SQLite • DBeaver • GitHub • Kaggle
```

---

## Repository Structure

```text
bd-hr-analytics/
├── .github/
│   ├── workflows/
│   ├── ISSUE_TEMPLATE/
│   ├── CODEOWNERS
│   └── PULL_REQUEST_TEMPLATE.md
├── assets/
├── data/
│   ├── raw/
│   ├── processed/
│   ├── dictionary/
│   └── csv/
├── dashboards/
│   ├── excel/
│   ├── power-bi/
│   └── looker-studio/
├── analysis/notebooks/
├── sql/sqlite/
├── scripts/
├── database/
├── metadata/
├── docs/
├── participant-submissions/
│   ├── templates/
│   └── solutions/
├── README.md
├── DATA_PROVENANCE.md
├── CITATION.cff
├── CHANGELOG.md
└── RELEASE_NOTES.md
```

Release ZIP files and private repository ruleset packages are intentionally not stored in the `main` branch.

---

## Quick Start

1. Read [`docs/CASE_STUDY.md`](docs/CASE_STUDY.md).
2. Select a workstream from [`docs/KAS_LTD_INTEGRATED_CHALLENGE_BRIEF.md`](docs/KAS_LTD_INTEGRATED_CHALLENGE_BRIEF.md).
3. Review CSV files in [`data/csv/`](data/csv/).
4. Open the Excel dashboard in [`dashboards/excel/`](dashboards/excel/).
5. Review Power BI guidance in [`dashboards/power-bi/README.md`](dashboards/power-bi/README.md).

### Build the SQLite Database

```bash
python scripts/build_sqlite_database.py
```

Open `database/bd_hr_analytics.sqlite` in DBeaver or another SQLite client. Full instructions are in [`sql/README.md`](sql/README.md).

---

## Participant Submissions

Participants may contribute original solutions through [`participant-submissions/`](participant-submissions/).

Required path:

```text
participant-submissions/solutions/<github-username>/<challenge-id>/
```

Required pull-request target:

```text
participant-review
```

Participant submissions must **not** target or merge directly into `main`. Promotion to `main` requires a separate maintainer-controlled pull request after validation.

- [Participant workspace](participant-submissions/README.md)
- [Submission governance](docs/PARTICIPANT_SUBMISSION_GOVERNANCE.md)
- [Review rubric](participant-submissions/REVIEW_RUBRIC.md)
- [Solution template](participant-submissions/templates/SOLUTION_README_TEMPLATE.md)

---

## Documentation

| Guide | Purpose |
|---|---|
| [`docs/CASE_STUDY.md`](docs/CASE_STUDY.md) | Professional Q1–Q4 KAS Ltd. case narrative |
| [`docs/KAS_LTD_INTEGRATED_CHALLENGE_BRIEF.md`](docs/KAS_LTD_INTEGRATED_CHALLENGE_BRIEF.md) | Tool-integrated participant assignment |
| [`docs/PARTICIPANT_SUBMISSION_GOVERNANCE.md`](docs/PARTICIPANT_SUBMISSION_GOVERNANCE.md) | Contribution and review rules |
| [`docs/PROJECT_USAGE_GUIDE.md`](docs/PROJECT_USAGE_GUIDE.md) | Complete project workflow |
| [`docs/ETHICS_AND_LIMITATIONS.md`](docs/ETHICS_AND_LIMITATIONS.md) | Responsible people-analytics safeguards |
| [`DATA_PROVENANCE.md`](DATA_PROVENANCE.md) | Synthetic source, generation and limitations |
| [`sql/README.md`](sql/README.md) | DBeaver, SQLite and data-cleaning workflow |
| [`RELEASE_NOTES.md`](RELEASE_NOTES.md) | Current release publication notes |

---

## Ethics and Responsible Use

- No real personal or confidential employee data is included.
- Synthetic status must remain visible in every public output.
- Employee-risk scores are discussion prompts, not decisions.
- Do not use the project to automate hiring, termination, promotion, discipline or medical decisions.
- Before-and-after movement is descriptive and does not establish causality.
- Any production adaptation requires lawful collection, privacy controls, bias testing, validation and accountable human oversight.

---

## Practice Package

The clean practice package is distributed only through **GitHub Releases**. It contains practice-oriented CSV, JSON, SQLite, Excel, notebook, SQL and Power BI support files. Governance rulesets, changelogs, release notes, repository workflows and Git metadata are excluded.

[View Releases and download the latest practice package](https://github.com/samusa099/bd-hr-analytics/releases)

---

## Citation

```text
Musa. (2026). BD HR Analytics: KAS Ltd. HR Business Partnership and Operating Transformation Case (Version 0.4.0) [Synthetic data and analytics portfolio].
```

Machine-readable citation metadata: [`CITATION.cff`](CITATION.cff)

---

## Author

**Musa**  
HR Business Partnering • People Analytics • Strategic HR Transformation

## Licence

- Code and scripts: MIT
- Synthetic dataset and documentation: CC BY 4.0

See [`DATA_PROVENANCE.md`](DATA_PROVENANCE.md) for scope and attribution guidance.
