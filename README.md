# Automated ETL and warehouse validation pipeline

[![Python](https://img.shields.io/badge/Python-3.11-3776AB?logo=python&logoColor=white)](#tools--technologies-used)
[![SQL](https://img.shields.io/badge/SQL-4479A1?logo=postgresql&logoColor=white)](#tools--technologies-used)
[![Selenium](https://img.shields.io/badge/Selenium-43B02A?logo=selenium&logoColor=white)](#tools--technologies-used)
[![TestNG](https://img.shields.io/badge/TestNG-FF6A00)](#tools--technologies-used)

Row counts, null thresholds, amount totals, and schema-drift tests that gate the Power BI refresh. A thin Selenium smoke checks the published workspace after a successful load.

**Portfolio:** [abhijaymishra07.github.io/uk-recruiter-portfolio](https://abhijaymishra07.github.io/uk-recruiter-portfolio) · **Profile:** [github.com/abhijaymishra07](https://github.com/abhijaymishra07)

---

## Business Problem

Dashboards were signed off on data that had failed silently in the overnight load. Analysts discovered gaps only when a KPI moved without explanation. The Monday pack had no data-quality line — only a guess that the warehouse had completed.

---

## Objectives

1. Prove each warehouse load is complete, reconcilable, and identical to the source **before** any Power BI refresh is allowed to succeed.
2. Raise reconciliation exceptions before 07:00 so the commercial pack is not published on a broken grain.
3. Detect schema drift (new, dropped, or retyped columns) on every load.
4. Add a thin UI smoke of the published report after refresh, using the same discipline as application regression.

---

## Tools & Technologies Used

| Layer | Choice |
| --- | --- |
| Extract checks | Python 3.11 |
| Reconciliation | SQL (row counts, amount totals, null thresholds) |
| Assertions / report | TestNG (Java) HTML report for the quality gate |
| UI smoke | Selenium WebDriver against the published Power BI workspace |
| Orchestration | GitHub Actions on a 06:15 schedule, blocking the refresh job on failure |
| Config | YAML thresholds per table (`config/quality.yml`) |

---

## Methodology

Row counts, null thresholds, and amount totals compared source to warehouse. Schema-drift tests on every load. Selenium smoke of the published report after refresh. Failures block the refresh job.

### Folder structure

```text
etl-sql-validation-suite/
├── README.md
├── config/
│   └── quality.yml                 # Tables, keys, null %, amount columns
├── sql/
│   ├── reconcile_counts.sql
│   ├── reconcile_amounts.sql
│   └── schema_drift.sql
├── python/
│   ├── extract_check.py            # Source vs landing completeness
│   └── emit_junit.py               # JUnit XML for TestNG
├── java/
│   └── pom.xml
│       └── src/test/java/.../QualityGateTest.java
│       └── src/test/java/.../WorkspaceSmokeTest.java   # Selenium
├── docs/
│   └── screenshots/
└── .github/workflows/quality-gate.yml
```

### Setup commands

```bash
git clone https://github.com/abhijaymishra07/etl-sql-validation-suite.git
cd etl-sql-validation-suite

python -m venv .venv
source .venv/bin/activate
pip install -r python/requirements.txt

# Completeness vs source (writes junit/extract.xml)
python python/extract_check.py --config config/quality.yml

# SQL reconciliation
psql "$SOURCE_URL"    -f sql/reconcile_counts.sql
psql "$WAREHOUSE_URL" -f sql/reconcile_amounts.sql
psql "$WAREHOUSE_URL" -f sql/schema_drift.sql

# TestNG quality gate + Selenium smoke of the workspace
cd java
mvn test -Dsuite=quality-gate
```

Set `PBI_WORKSPACE_URL` and a read-only service account for the Selenium smoke. Do not store tokens in the repository.

The GitHub Actions workflow fails the job (and therefore the Power BI refresh) if any TestNG assertion fails.

---

## Results & Outcomes

| Metric | Before | After |
| --- | --- | --- |
| Silent load failures reaching the Monday pack | Recurring | **0 in the last quarter** |
| Exceptions raised | After KPI queries | **Before 07:00** |
| Loads allowed to refresh Power BI | Unconditional | **100% gated on reconciliation** |
| Release notes | No data-quality line | **Pass/fail included** |

### Screenshot placeholders

| Asset | Path | What it should show |
| --- | --- | --- |
| Quality-gate report | `docs/screenshots/testng-quality-gate.png` | Extract, counts, amounts, schema — all green or a blocked fail |
| Schema drift | `docs/screenshots/schema-drift.png` | Failed assertion on a retyped column |
| Workspace smoke | `docs/screenshots/pbi-smoke.png` | Selenium open of the published report after refresh |

![TestNG quality gate](docs/screenshots/testng-quality-gate.png)

![Schema-drift failure](docs/screenshots/schema-drift.png)

---

## Licence

Sample case study for a UK-facing portfolio. Replace warehouse URLs, thresholds, and figures with the client’s confirmed assets before publication.
