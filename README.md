# Cascade Health — Snowflake AI Hands-On Lab

> **Lab Guide (GitHub Pages):** `https://YOUR-ORG.github.io/SummtF27HOL_HCLS/`
> Replace `YOUR-ORG` with your GitHub username or org after enabling GitHub Pages.

---

## Sharing This Lab

Participants only need **one link** — the GitHub Pages URL above.

The lab guide opens directly in their browser and includes download buttons for all 8 notebooks. No GitHub account required for participants.

**To enable GitHub Pages:**
1. Go to this repo → **Settings → Pages**
2. Source: **Deploy from a branch** → Branch: `main` → Folder: `/root`
3. Click Save — the URL will be live within 1–2 minutes

---


## Scenario: Cascade Health

**Cascade Health** is a regional health system managing hospitals, urgent care clinics, and outpatient facilities across the Pacific Northwest.

Their challenge: Clinical teams can't get timely data insights, AI tools don't understand healthcare terminology, and when AI finds a quality issue, someone still has to manually create a ticket to track it.

**In this lab, you'll build a Snowflake-native clinical AI application** where AI understands structured patient data, clinical protocols, and can take action in enterprise systems — all within Snowflake's governed environment.

---

## Prerequisites

- Snowflake account with ACCOUNTADMIN access
- Ability to create Agents, Semantic Views, Cortex Search Services, and MCP Servers
- Cross-region inference enabled (or ability to enable it)
- For Module 05: Atlassian account (free tier works)
- For Module 09 (optional): Snowflake Postgres enabled on account

---

## Lab Modules

### Core (Required)

| # | Module | What You'll Build |
|---|--------|-------------------|
| [01](./notebooks/Notebook_01_HOL_Setup.ipynb) | **HOL Setup** | Database, schemas, warehouse, roles + clinical analytics data (15 patients, 30 encounters, 25 procedures, quality metrics, clinical notes) |
| [02](./notebooks/Notebook_02_Semantic_Layer.ipynb) | **Semantic Layer** | Clinical semantic view (dimensions, metrics, verified queries) + Cortex Search service over clinical notes |
| [03](./notebooks/Notebook_03_Cortex_Agent.ipynb) | **Cortex Agent (API)** | Agent wired to semantic view + clinical notes search. Includes optional Agent Evaluations. |
| [04](./notebooks/Notebook_04_CoWork.ipynb) | **CoWork** | CoWork deployment for clinical staff, CoWork-only role, usage tracking |
| [05](./notebooks/Notebook_05_MCP_Connectors.ipynb) | **MCP Connectors** | Atlassian (Jira/Confluence) for quality improvement workflow |
| [06](./notebooks/Notebook_06_AI_Security.ipynb) | **AI Security & Governance** | RBAC, guardrails, PHI redaction (AI_REDACT), trust boundary, audit trail |
| [07](./notebooks/Notebook_07_CoCo.ipynb) | **CoCo** | Debug inefficient queries, validate agent, build CLASSIFY_READMISSION_RISK |
| [08](./notebooks/Notebook_08_Validation.ipynb) | **End-to-End Validation** | Full scenario test + cleanup |

> **Total Core: ~3.0–3.5 hours**

### Optional Extension

| # | Module | What You'll Build |
|---|--------|-------------------|
| [09](./notebooks/Notebook_09_Postgres_ADT.ipynb) | **ADT Feed** | Snowflake Postgres instance + real-time ADT events + census snapshots + extend semantic view |

---

## Data Model

| Table | Rows | Description |
|---|---|---|
| `PATIENTS` | 15 | Demographics, ICD-10 diagnosis, CASCADE risk score 1–10, care team, facility, payer |
| `ENCOUNTERS` | 30 | Inpatient/ED/outpatient visits — DRG, LOS, readmission flag, cost, disposition |
| `PROCEDURES` | 25 | CPT codes, procedure names, costs, complication flags |
| `QUALITY_METRICS` | 30 days × 3 facilities | Daily KPIs: readmission rate, HCAHPS, ED wait time, census, avg LOS |
| `CLINICAL_NOTES` | 10 | Care protocols, quality improvement plans, care gap reports (for RAG) |

---

## Naming Conventions

| Object Type | Name |
|---|---|
| **Database** | `CASCADE_HOL` |
| **Schemas** | `ANALYTICS`, `SEMANTIC`, `AGENTS`, `DOCUMENTS` |
| **Warehouse** | `CASCADE_WH` |
| **Role** | `CASCADE_ADMIN` |
| **CoWork Role** | `CASCADE_COWORK_USER` |
| **Agent** | `CASCADE_AGENT` |
| **Semantic View** | `CASCADE_CLINICAL_SV` |
| **Search Service** | `CASCADE_CLINICAL_SEARCH` |
| **MCP Server** | `CASCADE_ATLASSIAN_MCP` |
| **Custom Function** | `CLASSIFY_READMISSION_RISK` |

---

## Fill-in-the-Blank (XXX) Guide

| Module | XXX → | Why |
|---|---|---|
| 02 — relationships | `PATIENT_ID` | FK joining encounters and procedures to patients |
| 02 — Cortex Search ON | `CONTENT` | Column holding the clinical note body text |
| 03 — semantic_view | `CASCADE_HOL.SEMANTIC.CASCADE_CLINICAL_SV` | Connects agent to semantic layer |
| 03 — warehouse | `CASCADE_WH` | Agent SQL execution compute |
| 05 — MCP URL | `https://mcp.atlassian.com/v1/mcp` | Atlassian MCP endpoint |
| 06 — guardrail | `advanced_prompt_injection` | Prompt injection protection type |
| 06 — AI_REDACT | `NAME` | Patient names are PHI — redact at data layer |
| 07 — model | `claude-haiku-4-5` | Cost-efficient model for classification |

---

## The Scenario Question

> *"Which patients have had readmissions within 30 days, and what do our clinical protocols say about reducing readmission risk for heart failure patients? Should we flag any care gaps?"*

This question spans structured data (ENCOUNTERS + PATIENTS via Cortex Analyst) and unstructured protocols (CLINICAL_NOTES via Cortex Search) — requiring full multi-tool orchestration.

---

## Key Resources

| Resource | Link |
|----------|------|
| CoWork Documentation | [Docs](https://docs.snowflake.com/en/user-guide/snowflake-cortex/snowflake-intelligence) |
| Cortex Agents | [Docs](https://docs.snowflake.com/en/user-guide/snowflake-cortex/cortex-agents) |
| Semantic Views | [Docs](https://docs.snowflake.com/en/user-guide/snowflake-cortex/cortex-analyst/semantic-view) |
| MCP Connectors | [Docs](https://docs.snowflake.com/en/user-guide/snowflake-cortex/cortex-agents-mcp-connectors) |
| Cortex Code (CoCo) | [Docs](https://docs.snowflake.com/en/user-guide/cortex-code/cortex-code) |
| AI_REDACT | [Docs](https://docs.snowflake.com/en/user-guide/snowflake-cortex/redact-pii) |
| Cortex AI Guardrails | [Docs](https://docs.snowflake.com/en/user-guide/snowflake-cortex/cortex-ai-guardrails) |

---

## Cleanup

```sql
ALTER WAREHOUSE CASCADE_WH SUSPEND;

-- Full removal:
DROP DATABASE IF EXISTS CASCADE_HOL;
DROP WAREHOUSE IF EXISTS CASCADE_WH;
DROP ROLE IF EXISTS CASCADE_ADMIN;
DROP ROLE IF EXISTS CASCADE_COWORK_USER;
DROP INTEGRATION IF EXISTS cascade_atlassian_integration;
```

---

## File Structure

```
SummtF27HOL_HCLS/
├── README.md
└── notebooks/
    ├── Notebook_01_HOL_Setup.ipynb
    ├── Notebook_02_Semantic_Layer.ipynb
    ├── Notebook_03_Cortex_Agent.ipynb
    ├── Notebook_04_CoWork.ipynb
    ├── Notebook_05_MCP_Connectors.ipynb
    ├── Notebook_06_AI_Security.ipynb
    ├── Notebook_07_CoCo.ipynb
    ├── Notebook_08_Validation.ipynb
    └── Notebook_09_Postgres_ADT.ipynb  (optional)
```
