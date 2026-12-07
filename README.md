# AI Workflow Enablement Platform

A shipped, production AI automation platform that turns hospital discharge documents, including scanned faxes, into structured clinical summaries. Built to demonstrate how high-friction internal workflows can be discovered, scoped, automated, and operationalized quickly - in a regulated environment, with measurable impact.

The initial workflow automates inpatient discharge summarization, but the architecture is intentionally reusable: the same ingestion, redaction, prompt, output, and observability patterns apply to any document-heavy internal workflow.

## Operational Impact

| Workflow | Before | After | Impact |
|---|---:|---:|---:|
| Inpatient discharge abstraction | Manual abstraction, estimated at 15–20 min/chart | ~11–12 seconds pipeline processing in one validated run | Processing time only; clinician review time and net effort saved not yet measured |
| Scanned/faxed document handling | Manual review or separate OCR step | Single automated ingestion path | Eliminated manual routing |
| EMR-ready formatting | Manual restructuring by staff | Structured Markdown/RTF output | No manual restructuring step in the pipeline |
| PHI handling safeguards | Ad hoc/manual process risk | Boundary redaction + transient processing | Repeatable, auditable control |
| Operational visibility | Limited run-level traceability | Structured run metadata: model, version, tokens, cost | Full per-run audit trail |

### Live Production Data - July 19 to October 20, 2026

From July 19 through October 20, 2026, the pipeline processed 4,003 OCR submissions and 87,187 pages. Azure charges totaled $371.22, about $0.09 per submission, including reprocessing. A submission is not a unique chart or document.

Billed Azure actuals for 2026-07-19 to 2026-10-20 from Azure Cost Management, generated 2026-10-20:

| Period | Azure OpenAI | Document Intelligence | Total billed | Avg per day |
|---|---:|---:|---:|---:|
| Jul 19 to Aug 31 | $113.62 | $76.46 | $190.09 | $4.32 |
| Sep 1 to Sep 30 | $68.97 | $44.92 | $113.90 | $3.80 |
| Oct 1 to Oct 20 | $41.63 | $25.59 | $67.23 | $3.36 |
| **93-day total** | **$224.22** | **$146.97** | **$371.22** | **$3.99** |

*Totals include $0.03 of Key Vault charges.*

| Metric | Value |
|---|---:|
| OCR submissions processed | 4,003 |
| Pages processed | 87,187 |
| Total billed | $371.22 |
| **Blended cost per submission** | **~$0.09** |

Daily spend fell in each period, and the split between summarization (Azure OpenAI) and OCR (Document Intelligence) held steady at roughly 60/40. Submissions are counted from Azure Monitor as Document Intelligence analyze calls, one per document submitted; a document reprocessed counts again, so the count is not a count of unique charts. Submissions in this window average about 22 pages, and cost per page is about $0.004. These figures come from the published reconciliation of 2026-10-20 and have not been rechecked against Azure billing since.

Cost is logged per run and queryable. As volume grows, provisioned throughput (PTU) becomes an option for the model side: it replaces per-token billing with a fixed hourly reservation, which lowers unit cost once sustained utilization passes break-even.

Volume is planned to scale approximately 8x over the next three months.

**First validated production run** - 11-page scanned fax (GFI FaxMaker, no native text layer):
- Full summary produced, no truncation, ~11–12 seconds of pipeline processing for this run (machine time, not a measure of human effort saved)
- Clinical complexity: ICU admission, nonconvulsive status epilepticus, multi-substance withdrawal, 5 active consults, complex discharge medication regimen

[Full executive brief and cost breakdown →](https://github.com/Aptica-Solutions/a-portfolio-clinical-summary/wiki/Executive-Brief)

## Why This Matches AI Enablement Work

This is not a single-purpose clinical app. It is a repeatable pattern for turning manual, time-intensive workflows into usable AI-powered internal tools - built and shipped to production standards.

The full AI enablement loop is demonstrated end-to-end:

1. **Discover** a high-friction process with measurable manual cost
2. **Scope** the first valuable workflow
3. **Build** a working solution quickly with production-quality execution
4. **Operationalize** it with CI/CD, IaC, telemetry, and secret management
5. **Support adoption** with runbooks, leadership briefs, and demo artifacts
6. **Generalize** the pattern for reuse across adjacent workflows

## Reusable AI Workflow Patterns

Each component was built as a standalone, reusable pattern - not glued together for a single use case:

| Pattern | What It Does |
|---|---|
| Document ingestion | Handles PDF, scanned image, and faxed document formats via a single pipeline |
| Boundary sanitization | Redacts PHI/PII at the envelope before LLM submission - reusable for any sensitive domain |
| Configurable domain prompt | Prompt template externalized per workflow - swap in a new use case without code changes |
| Structured output generation | Generates Markdown and RTF output with consistent, parseable structure |
| Run metadata capture | Records model, version, tokens, finish reason, cost, and timestamp per run |
| Token/cost observability | Surface usage and cost signals per run for operational monitoring |
| CI/CD deployment | GitHub Actions pipeline: lint, test, package, deploy to Azure Functions |
| Managed identity security | Zero-credential architecture using Azure Managed Identity + Key Vault references |
| Infrastructure as code | Full environment provisioned via Azure Bicep - repeatable, reviewable, auditable |
| Runbook and handoff | Operational documentation shipped alongside the code |

## Adaptable to Additional Internal Workflows

The same architecture ships value in adjacent use cases without rebuilding from scratch:

- Prior authorization summarization
- Referral packet processing
- Clinical intake documentation
- Claims and document triage
- Customer success case summarization
- Sales and support call note transformation
- Compliance evidence packaging
- Executive reporting from operational documents

## Operational Adoption

Operationalizing AI workflows requires more than working code. This project includes the full adoption surface:

- **Leadership brief** - one-page summary of workflow value, risk controls, and operational requirements for non-technical stakeholders
- **Demo walkthrough** - guided script showing end-to-end automation for live review
- **Runbooks** - step-by-step operator documentation for deployment, configuration, and recovery
- **Troubleshooting guide** - symptom-based diagnostics with CLI commands and Log Analytics queries
- **Smoke test procedure** - post-deploy validation steps to confirm the pipeline is live

## AI Enablement Builder: Capability Evidence

| Capability | Evidence In This Portfolio |
|---|---|
| Rapidly ship useful AI workflows | Fully automated discharge summarization workflow built and operationalized |
| Automate manual abstraction | ~11–12 seconds of pipeline processing in one validated run, against an estimated 15–20 min/chart of manual abstraction; net effort saved not yet measured |
| Build secure internal tools | Azure Managed Identity, Key Vault, PHI-aware redaction, audit logging |
| Operate in regulated environments | HIPAA-conscious controls, data residency discipline, structured audit trail |
| Build reusable patterns | Modular ingestion, redaction, prompt, output, observability, and deployment components |
| Drive adoption | Demo script, leadership brief, runbooks, handoff documentation |
| Measure and report impact | Per-run metadata: processing time, token usage, model version, finish reason, cost |
| Infrastructure and deployment maturity | Azure Bicep IaC, GitHub Actions CI/CD, Key Vault secret management, Application Insights telemetry |

---

**[View full documentation in the Wiki →](https://github.com/Aptica-Solutions/a-portfolio-clinical-summary/wiki)**

| Wiki Page | Description |
|-----------|-------------|
| [Home](https://github.com/Aptica-Solutions/a-portfolio-clinical-summary/wiki) | Architecture, PHI redaction pipeline, summarization output, infrastructure overview |
| [Infrastructure](https://github.com/Aptica-Solutions/a-portfolio-clinical-summary/wiki/Infrastructure) | Azure Bicep modules, blob handoff contract, HIPAA controls, monitoring |
| [Deployment Runbook](https://github.com/Aptica-Solutions/a-portfolio-clinical-summary/wiki/Deployment-Runbook) | Prerequisites, Bicep deploy, Function package deploy, smoke test |
| [Azure Function Settings](https://github.com/Aptica-Solutions/a-portfolio-clinical-summary/wiki/Azure-Function-Settings) | Runtime settings, Key Vault references, environment config |
| [Troubleshooting](https://github.com/Aptica-Solutions/a-portfolio-clinical-summary/wiki/Troubleshooting) | Common symptoms, CLI checks, Log Analytics queries |
| [Demo](https://github.com/Aptica-Solutions/a-portfolio-clinical-summary/wiki/Demo) | Guided walkthrough, output reference, reset steps |
| [Reusable AI Workflow Patterns](https://github.com/Aptica-Solutions/a-portfolio-clinical-summary/wiki/Reusable-AI-Workflow-Patterns) | Pattern library, component map, and adaptation guide |
| [Operational Adoption and Impact](https://github.com/Aptica-Solutions/a-portfolio-clinical-summary/wiki/Operational-Adoption-And-Impact) | Metrics, adoption artifacts, and enablement approach |
| [Executive Brief](https://github.com/Aptica-Solutions/a-portfolio-clinical-summary/wiki/Executive-Brief) | Full production data, cost breakdown, first validated run, and strategic value |
