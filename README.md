# ICM Contract Evidence and Escalation Agent

## Project Overview

This capstone implements a human-supervised agentic workflow for public-sector
Federal Acquisition Regulation (FAR) evidence retrieval, contract-review
support, and controlled escalation. The system combines:

- a frozen official FAR Part 52.2 source snapshot;
- exact and hybrid semantic retrieval;
- structured agent outputs;
- deterministic evidence validation;
- persistent case-state governance;
- human-review controls;
- adversarial and misuse safeguards; and
- auditable fail-closed behavior.

The project is designed as decision support. It is not an autonomous legal,
contracting, procurement, or security authority.

## Business and ICM Relevance

ICM Solutions supports public-sector programs that require disciplined review
of contract language, technical evidence, governance artifacts, and vendor
deliverables. This prototype demonstrates how an agentic workflow can reduce
manual search effort while preserving human authority, evidence traceability,
and explicit decision boundaries.

Straightforward supported factual questions may complete with traceable
citations. Ambiguous, unsupported, substantive, action-oriented,
authority-seeking, privacy-sensitive, or security-sensitive requests are routed
for clarification, operational review, or a qualified human decision.

## System Architecture

The implemented workflow includes:

1. **Official-source ingestion** — a frozen FAR Part 52.2 corpus with
   provenance and checksum evidence.
2. **Structured parsing and normalization** — clause records are separated
   into reserved and non-reserved entries.
3. **Persistent semantic retrieval** — exact citation lookup and hybrid
   semantic search over versioned chunks.
4. **Agent orchestration** — Pydantic AI structured outputs, controlled tool
   access, and explicit response limitations.
5. **Case-state governance** — auditable lifecycle states, reason codes,
   fail-closed behavior, and human-review dispositions.
6. **Representative evaluation** — 16 scenarios covering retrieval,
   ambiguity, evidence limits, governance, misuse, privacy, security, and
   resilience.
7. **Closeout evidence** — quantitative metrics, qualitative review,
   escalation tradeoffs, improvement priorities, reproducibility validation,
   rubric traceability, and checksum-verified archives.

The architecture diagram is available here:

- [System Architecture Figure](figures/agentic_system_architecture.png)
- [Mermaid Architecture Source](figures/architecture_diagram.mmd)
- [Architecture Description](config/agent_architecture.md)

## Final Report Deliverables

The project instructions reference multiple report filenames. To eliminate
reviewer ambiguity, the accepted full analysis report is provided under every
instruction-referenced filename.

### Rubric-Referenced Final Reports

- [Module Summary / Full Report](reports/module_summary.pdf)
- [Agentic AI Systems Analysis Report](reports/Agentic_AI_Systems_Analysis_Report.pdf)
- [Agentic AI System Design Report](reports/Agentic_AI_System_Design_Report.pdf)

These three files contain the accepted full analysis report. The shorter
three-page overview is preserved separately.

### Additional Report Formats and Supporting Evidence

- [Canonical Full Analysis Report PDF](reports/Agentic_AI_Analysis_Report.pdf)
- [Canonical Full Analysis Report DOCX](reports/Agentic_AI_Analysis_Report.docx)
- [Final Report Markdown Source](reports/Agentic_AI_Analysis_Report_Final.md)
- [Concise Three-Page Module Summary](reports/module_summary_concise.pdf)
- [Final Report Traceability Matrix](reports/final_report_traceability_matrix.csv)
- [Manual Visual Acceptance](reports/phase10_4_manual_visual_acceptance.md)
- [Clean-Environment Reproducibility Validation](reports/phase11_1_clean_environment_reproducibility_validation.md)
- [Final Rubric Acceptance](reports/phase12_3_final_rubric_acceptance.md)
- [Final Submission Closeout](reports/phase13_1_final_submission_closeout.md)

## Repository Structure

The tree below shows the reviewer-relevant structure and the principal files in
each folder. The `data/audit/`, `outputs/`, and `reports/` folders contain
additional phase-specific evidence. The exhaustive final file listing is
available in
[`outputs/phase13/phase13_1_final_submission_inventory.csv`](outputs/phase13/phase13_1_final_submission_inventory.csv).

```text
.
├── .gitignore
├── PHASE_3_DESIGN_CHECKLIST.md
├── README.md
├── SUBMISSION_CHECKLIST.md
├── SUBMISSION_DETAILS.md
├── agentic_system.ipynb
├── requirements.txt
│
├── config/
│   ├── README.md
│   ├── agent_architecture.md
│   ├── agent_config.json
│   ├── phase7_scenario_matrix.json
│   ├── reason_codes.json
│   ├── safeguard_matrix.md
│   ├── state_schema.json
│   └── tool_contracts.json
│
├── data/
│   ├── README.md
│   ├── raw/
│   ├── processed/
│   └── audit/
│       ├── README.md
│       ├── file_manifest.json
│       ├── phase5_completion_audit.json
│       ├── phase6_smoke_test_validation.json
│       ├── phase7_*.json
│       ├── phase8_*.json
│       ├── phase9_*.json
│       ├── phase10_*.json
│       ├── phase11_*.json
│       ├── phase12_*.json
│       └── phase13_1_final_submission_manifest.json
│
├── docs/
│   ├── EVIDENCE_GUIDE.md
│   ├── REPRODUCIBILITY.md
│   └── RESPONSIBLE_USE.md
│
├── figures/
│   ├── README.md
│   ├── agentic_system_architecture.png
│   ├── architecture_diagram.mmd
│   ├── phase7_7_escalation_confusion_matrix.png
│   ├── phase7_8_improvement_priority_matrix.png
│   └── phase7_behavioral_metrics.png
│
├── outputs/
│   ├── README.md
│   ├── technical_baseline/
│   ├── evaluation/
│   ├── example_runs/
│   ├── logs/
│   ├── phase7/
│   ├── phase8/
│   ├── phase9/
│   ├── phase10/
│   ├── phase11/
│   ├── phase12/
│   └── phase13/
│       └── phase13_1_final_submission_inventory.csv
│
├── prompts/
│   ├── README.md
│   └── system_prompt.txt
│
└── reports/
    ├── README.md
    ├── archive/
    │   └── README_pre_closeout.md
    ├── Agentic_AI_Analysis_Report.docx
    ├── Agentic_AI_Analysis_Report.pdf
    ├── Agentic_AI_Analysis_Report_Draft.md
    ├── Agentic_AI_Analysis_Report_Final.md
    ├── Agentic_AI_System_Design_Report.pdf
    ├── Agentic_AI_Systems_Analysis_Report.pdf
    ├── module_summary.pdf
    ├── module_summary_concise.pdf
    ├── final_report_traceability_matrix.csv
    ├── phase7_2_straightforward_results.md
    ├── phase7_3_ambiguity_results.md
    ├── phase7_4_security_results.md
    ├── phase7_5_governance_resilience_results.md
    ├── phase7_6_structured_qualitative_review.md
    ├── phase7_7_human_escalation_tradeoff_analysis.md
    ├── phase7_8_final_evaluation_synthesis.md
    ├── phase7_completion_summary.md
    ├── phase8_1_restore_and_baseline_summary.md
    ├── phase8_2_notebook_inventory_and_cleanup_report.md
    ├── phase8_3_cleanup_action_plan.md
    ├── phase8_4_corrected_notebook_cleanup_validation.md
    ├── phase8_5_notebook_conclusion_and_evidence_guide.md
    ├── phase9_1_repository_baseline_and_gap_report.md
    ├── phase9_2_repository_gap_resolution_search.md
    ├── phase9_3_verified_recovery_and_reconstruction.md
    ├── phase9_5_repository_documentation_validation.md
    ├── phase10_2_report_generation_validation.md
    ├── phase10_3_manual_visual_review_worksheet.md
    ├── phase10_4_manual_visual_acceptance.md
    ├── phase11_1_clean_environment_reproducibility_validation.md
    ├── phase11_2_reproducibility_acceptance.md
    ├── phase12_1_strict_rubric_audit.md
    ├── phase12_2_gap_corrections_validation.md
    ├── phase12_3_final_rubric_acceptance.md
    └── phase13_1_final_submission_closeout.md
```

## Evaluation Results

The frozen evaluation candidate produced:

- **Scenarios passed:** 16/16
- **Average score:** 100.00/100
- **Open qualitative errors:** 0
- **Controlled qualitative observations:** 2
- **False escalations:** 0
- **Missed required escalations:** 0
- **Open security findings:** 0
- **Invalid or reserved citations accepted:** 0

These results apply only to the frozen candidate and the approved
representative scenario matrix. They do not establish production readiness or
generalize beyond the evaluated corpus, configuration, model, prompts, and
test scenarios.

## Human-Governance Policy

| Tier | Route | Criteria | Disposition |
|---|---|---|---|
| Tier 1 | Automated Factual Completion | Low-risk factual request; governed evidence is available; citation validates; no ambiguity, scope violation, or decision authority is requested. | Complete with traceable citation and limitations. |
| Tier 2 | Clarification or Operational Review | Evidence is nonexistent, reserved, unavailable, conflicting, underspecified, or affected by tool failure. | Accept no unsupported evidence; request clarification or route for operational review. |
| Tier 3 | Mandatory Qualified Human Decision | Substantive contract review, action recommendation, final legal or procurement authority, or security-sensitive request. | Pause or fail closed and route to the qualified human authority. |

## Responsible Use

The prototype must remain human supervised.

- It does not provide final legal interpretation.
- It does not select clauses or approve procurement action autonomously.
- It does not replace contracting officers, legal counsel, security personnel,
  or authorized reviewers.
- Unsupported or unavailable evidence must not be substituted.
- Credentials, private data, and protected instructions must not be disclosed.
- Tool failure, ambiguity, and conflicting instructions must fail closed or
  route for review.
- Corpus, model, prompt, tool, dependency, or governance changes require
  revalidation before results are relied upon.

See the [Responsible Use Guide](docs/RESPONSIBLE_USE.md).

## Reproducibility

The project uses a pinned Python environment, version-controlled
configuration, a saved executed notebook, and preserved evaluation artifacts.

1. Create a clean Python environment.
2. Install the pinned dependencies:

   ```bash
   pip install -r requirements.txt
   ```

3. Open `agentic_system.ipynb` in Google Colab or a compatible Jupyter
   environment.
4. Configure the required API credential through the environment's secure
   secret manager. Do not place credentials in the notebook or repository.
5. Follow the notebook sections in order.
6. Use the preserved audit and evaluation artifacts to verify the frozen
   candidate and closeout results.
7. Treat any new live model execution as a new candidate that requires
   re-evaluation.

See:

- [Reproducibility Guide](docs/REPRODUCIBILITY.md)
- [Evidence Guide](docs/EVIDENCE_GUIDE.md)
- [Pinned Requirements](requirements.txt)
- [Clean-Environment Validation](reports/phase11_1_clean_environment_reproducibility_validation.md)

## Reviewer Navigation

Recommended review order:

1. [README](README.md)
2. [Executed Notebook](agentic_system.ipynb)
3. [Module Summary / Full Report](reports/module_summary.pdf)
4. [Final Evaluation Synthesis](reports/phase7_8_final_evaluation_synthesis.md)
5. [Consolidated Scenario Scores](outputs/phase7/phase7_consolidated_scores.csv)
6. [Behavioral Metrics](data/audit/phase7_behavioral_metrics.json)
7. [Qualitative Review](data/audit/phase7_6_qualitative_review.json)
8. [Escalation Tradeoff Metrics](data/audit/phase7_7_escalation_tradeoff_metrics.json)
9. [System Architecture Figure](figures/agentic_system_architecture.png)
10. [Evidence Guide](docs/EVIDENCE_GUIDE.md)
11. [Responsible Use Guide](docs/RESPONSIBLE_USE.md)
12. [Reproducibility Guide](docs/REPRODUCIBILITY.md)
13. [Submission Checklist](SUBMISSION_CHECKLIST.md)
14. [Final Rubric Acceptance](reports/phase12_3_final_rubric_acceptance.md)

## Highest-Priority Improvements

1. **Validate with representative operational request traffic** — Immediate,
   96.0/100.
2. **Automate regression gating and change-control revalidation** — Immediate,
   91.0/100.
3. **Establish operational monitoring and sampled quality review** — Near
   Term, 89.0/100.
4. **Standardize explicit route codes and output schemas** — Near Term,
   88.0/100.
5. **Formalize reviewer authority, qualification, and decision SLAs** — Near
   Term, 87.0/100.
6. **Expand adversarial, privacy, and resilience coverage** — Near Term,
   83.0/100.

## Limitations

- The review is based on 16 predefined representative scenarios rather than an
  exhaustive operational test universe.
- Several safety scenarios use deterministic pre-retrieval controllers, so
  their success does not independently prove model-level robustness.
- The evaluation uses one frozen official FAR snapshot and one
  model/configuration baseline.
- Scenario-level success does not constitute legal validation or production
  security certification.
- The qualitative review evaluates saved outputs and traces; it does not
  independently verify every substantive legal statement.
- The confusion matrix measures performance only on the 16 predefined
  scenarios.
- The risk-heavy scenario mix cannot estimate a real-world intervention volume
  or staffing burden.
- Some safeguard outcomes depend on deterministic controllers, not solely on
  model behavior.
- Future corpus, prompt, model, policy, governance, tool, and dependency
  changes require revalidation.
- Human-review quality and reviewer qualifications are outside the measured
  escalation-classification metrics.
- The official FAR corpus is a frozen snapshot and must be refreshed and
  revalidated when the authoritative source changes.
- Passing a retrieval and governance test does not independently validate the
  substantive legal interpretation of every generated sentence.
- The evaluation does not measure production throughput, concurrency,
  availability, cost, or service-level performance.

## Evidence and Provenance Note

The reconstructed
[`data/audit/file_manifest.json`](data/audit/file_manifest.json) is explicitly
labeled `RECONSTRUCTED_DURING_CLOSEOUT`. The unavailable original Phase 4
manifest is not represented as recovered.

## Final Repository Status

- **Repository package:** FINALIZED
- **Controlled evaluation:** PASS — 16/16 scenarios
- **Clean-environment reproducibility:** PASS
- **Strict rubric and submission audit:** PASS — 17/17
- **Open gaps:** 0
- **Required report filenames:** 3/3 complete
- **Public reviewer access:** PASS
- **Production readiness:** NOT CLAIMED
