# Tectora

**Open-source AML/CFT and compliance tools for detecting suspicious financial activity.**

Tectora builds practical, transparent tools for compliance teams at banks, payment and postal operators,
crypto-asset service providers and other obliged entities. Every tool documents its decision logic,
so its results can be explained to an MLRO, an auditor or a regulator.

## Tools

### Screening and customer due diligence

| Repository | What it does |
|---|---|
| [aml-sanctions-toolkit](https://github.com/TectorAML/aml-sanctions-toolkit) | UN Consolidated List: download, diff between versions, fuzzy name screening |
| [hy-ru-en-name-matching](https://github.com/TectorAML/hy-ru-en-name-matching) | Name matching across Armenian, Russian and English spellings for sanctions screening |
| [kyc-risk-scoring](https://github.com/TectorAML/kyc-risk-scoring) | Explainable, configurable customer risk scoring with overrides |

### Transaction monitoring

| Repository | What it does |
|---|---|
| [transaction-monitoring-rules](https://github.com/TectorAML/transaction-monitoring-rules) | Monitoring rules for typologies such as structuring and pass-through, compared with an anomaly model |
| [alert-tuning-lab](https://github.com/TectorAML/alert-tuning-lab) | Threshold sweeps and below-the-line testing for monitoring rules |
| [crypto-exposure-analysis](https://github.com/TectorAML/crypto-exposure-analysis) | Taint propagation, hop distance and typologies on blockchain transfer data |

### Machine learning

| Repository | What it does |
|---|---|
| [aml-alert-triage-ml](https://github.com/TectorAML/aml-alert-triage-ml) | Ranks monitoring alerts by STR likelihood, with reason codes and a recall-constrained threshold |
| [aml-peer-anomaly-detection](https://github.com/TectorAML/aml-peer-anomaly-detection) | Unsupervised peer-group anomaly detection (KMeans + Isolation Forest) with plain-language explanations |
| [aml-mule-network-detection](https://github.com/TectorAML/aml-mule-network-detection) | Graph machine learning for money-mule detection and Louvain-based investigation cases |

### Data and reporting

| Repository | What it does |
|---|---|
| [aml-synthetic-data](https://github.com/TectorAML/aml-synthetic-data) | Synthetic AML data with planted typologies, including postal-operator scenarios |
| [aml-report-generator](https://github.com/TectorAML/aml-report-generator) | Periodic AML/CFT management report in Excel with KPIs and data-quality checks |

## Principles

- **Explainable:** every score and alert comes with its reasons
- **Controlled:** thresholds are set by what the institution can afford to miss, not by accuracy alone
- **Testable:** tests and CI in every repository
- **Safe to try:** synthetic or public data only, no customer data
- **Open:** MIT license

## Getting started

Every repository runs the same way:

```bash
pip install -r requirements.txt
python -m pytest -q
```

The README of each project gives the command for its demo and describes what the output means.

## Contact

[LinkedIn](https://www.linkedin.com/company/110326818) · ara.avetisyan@outlook.com
