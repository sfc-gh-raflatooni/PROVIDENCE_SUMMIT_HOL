# Cascade Health — Snowflake AI Hands-On Lab

> **Lab Guide:** [https://sfc-gh-raflatooni.github.io/PROVIDENCE_SUMMIT_HOL/](https://sfc-gh-raflatooni.github.io/PROVIDENCE_SUMMIT_HOL/)

The lab guide opens in your browser and includes download buttons for all 7 notebooks.

---

## Scenario: Cascade Health

**Cascade Health** is a regional health system managing hospitals, urgent care clinics, and outpatient facilities across the Pacific Northwest.

Their challenge: Clinical teams can't get timely data insights, AI tools don't understand healthcare terminology, and when AI finds a quality issue, someone has to manually track it. In this lab you build a Snowflake-native clinical AI application that solves all three.

---

## Prerequisites

- Snowflake account with ACCOUNTADMIN access
- Cross-region inference enabled (or ability to enable it)

---

## Lab Modules

| # | Module | Time |
|---|--------|------|
| 01 | **HOL Setup** — environment, roles, warehouse, clinical analytics data | 15–20 min |
| 02 | **Semantic Layer** — clinical semantic view + Cortex Search over clinical notes | 25–30 min |
| 03 | **Cortex Agent** — agent wired to semantic view + search, tested via SQL | 25–30 min |
| 04 | **CoWork** — deploy agent as self-service chat for clinical staff | 20–25 min |
| 05 | **AI Security** — RBAC, guardrails, PHI redaction, audit trail | 15–20 min |
| 06 | **CoCo** — debug queries, build CLASSIFY_READMISSION_RISK function | 20–25 min |
| 07 | **End-to-End Validation** — full scenario test + cleanup | 10–15 min |

**Total: ~2.5–3 hours**

### Optional Extension

| # | Module | Time |
|---|--------|------|
| 08 | **ADT Feed** — Snowflake Postgres + real-time admit/discharge/transfer events | 20–25 min |

---

## Data Model

| Table | Rows | Description |
|---|---|---|
| `PATIENTS` | 15 | Demographics, ICD-10 diagnosis, CASCADE risk score 1–10, care team, facility, payer |
| `ENCOUNTERS` | 30 | Inpatient/ED/outpatient visits — DRG, LOS, readmission flag, cost, disposition |
| `PROCEDURES` | 25 | CPT codes, procedure names, costs, complication flags |
| `QUALITY_METRICS` | 90 | Daily KPIs per facility: readmission rate, HCAHPS, ED wait time, census, avg LOS |
| `CLINICAL_NOTES` | 10 | Care protocols, quality improvement plans, care gap reports (for RAG) |

---

## Naming Conventions

| Object | Name |
|---|---|
| Database | `CASCADE_HOL` |
| Warehouse | `CASCADE_WH` |
| Admin role | `CASCADE_ADMIN` |
| CoWork role | `CASCADE_COWORK_USER` |
| Agent | `CASCADE_AGENT` |
| Semantic view | `CASCADE_CLINICAL_SV` |
| Search service | `CASCADE_CLINICAL_SEARCH` |
| Custom function | `CLASSIFY_READMISSION_RISK` |

---

## Scenario Question

> *"Which patients have had readmissions within 30 days, and what do our clinical protocols say about reducing readmission risk for heart failure patients? Should we flag any care gaps?"*

---

## Cleanup

```sql
USE ROLE ACCOUNTADMIN;
DROP DATABASE  IF EXISTS CASCADE_HOL;
DROP WAREHOUSE IF EXISTS CASCADE_WH;
DROP ROLE      IF EXISTS CASCADE_COWORK_USER;
DROP ROLE      IF EXISTS CASCADE_ADMIN;
DROP RESOURCE MONITOR IF EXISTS cascade_ai_monitor;
```

---

## File Structure

```
PROVIDENCE_SUMMIT_HOL/
├── index.html          ← Lab guide (GitHub Pages)
├── README.md
└── notebooks/
    ├── Notebook_01_HOL_Setup.ipynb
    ├── Notebook_02_Semantic_Layer.ipynb
    ├── Notebook_03_Cortex_Agent.ipynb
    ├── Notebook_04_CoWork.ipynb
    ├── Notebook_05_AI_Security.ipynb
    ├── Notebook_06_CoCo.ipynb
    ├── Notebook_07_Validation.ipynb
    └── Notebook_08_Postgres_ADT.ipynb  (optional)
```
