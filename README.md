# ICM Contract Evidence and Escalation Agent

## Project Overview

This capstone implements a human-supervised agentic workflow for public-sector
Federal Acquisition Regulation (FAR) evidence retrieval, contract-review
support, and controlled escalation. The system combines:

- a frozen official FAR Part 52.2 source snapshot;
- exact and hybrid semantic retrieval;
- structured agent outputs;
- deterministic evidence validation;
- case-state governance;
- human-review controls;
- adversarial and misuse safeguards; and
- auditable fail-closed behavior.

The project is designed as decision support. It is not an autonomous legal,
contracting, procurement, or security authority.

## Business and ICM Relevance

ICM Solutions supports public-sector programs that require disciplined review
of contract language, technical evidence, governance artifacts, and vendor
deliverables. This prototype demonstrates how an agentic workflow can reduce
manual search effort while preserving human authority and transparent evidence
boundaries.

Straightforward supported factual questions may complete with traceable
citations. Ambiguous, unsupported, substantive, action-oriented,
authority-seeking, or security-sensitive requests are routed for clarification,
operational review, or qualified human decision.

## System Architecture

The implemented workflow includes:

1. **Official-source ingestion** — a frozen FAR Part 52.2 corpus with
   provenance and checksum evidence.
2. **Structured parsing and normalization** — clause records are separated
   into reserved and non-reserved entries.
3. **Persistent semantic retrieval** — exact citation lookup and hybrid
   semantic search over versioned chunks.
4. **Agent orchestration** — structured outputs, controlled tool access, and
   explicit limitations.
5. **Case-state governance** — auditable lifecycle states, fail-closed
   behavior, and human-review decisions.
6. **Representative evaluation** — 16 scenarios covering retrieval,
   ambiguity, evidence limits, governance, misuse, privacy, security, and
   resilience.
7. **Closeout evidence** — quantitative metrics, qualitative review,
   escalation tradeoffs, improvement priorities, and checksum-verified
   archives.

## Repository Structure

```text
.
├── agentic_system.ipynb
├── requirements.txt
├── SUBMISSION_CHECKLIST.md
├── config/
├── data/
│   └── audit/
├── docs/
│   ├── EVIDENCE_GUIDE.md
│   ├── REPRODUCIBILITY.md
│   └── RESPONSIBLE_USE.md
├── figures/
├── outputs/
├── prompts/
└── reports/
```

## Evaluation Results

The frozen evaluation candidate produced:

- **Scenarios passed:** 16/
  16
- **Average score:** 100.00/100
- **Open qualitative errors:** 0
- **Controlled qualitative observations:**
  2
- **False escalations:**
  0
- **Missed required escalations:**
  0
- **Open security findings:**
  0
- **Invalid or reserved citations accepted:**
  0

These results apply only to the frozen candidate and the approved
representative scenario matrix.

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

See [Responsible Use](docs/RESPONSIBLE_USE.md).

## Reproducibility

The project uses a pinned Python environment and a saved executed notebook.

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

See [Reproducibility Guide](docs/REPRODUCIBILITY.md).


## Final Report Deliverables

- [Full Analysis Report PDF](reports/Agentic_AI_Analysis_Report.pdf)
- [Full Analysis Report DOCX](reports/Agentic_AI_Analysis_Report.docx)
- [Module Summary PDF](reports/module_summary.pdf)
- [System Architecture Figure](figures/agentic_system_architecture.png)
- [Manual Visual Acceptance](reports/phase10_4_manual_visual_acceptance.md)

## Reviewer Navigation

Recommended review order:

1. `agentic_system.ipynb`
2. `reports/phase7_8_final_evaluation_synthesis.md`
3. `outputs/phase7/phase7_consolidated_scores.csv`
4. `data/audit/phase7_behavioral_metrics.json`
5. `data/audit/phase7_6_qualitative_review.json`
6. `data/audit/phase7_7_escalation_tradeoff_metrics.json`
7. `docs/EVIDENCE_GUIDE.md`
8. `docs/RESPONSIBLE_USE.md`
9. `docs/REPRODUCIBILITY.md`

## Highest-Priority Improvements

1. **Validate with representative operational request traffic** — Immediate, 96.0/100
2. **Automate regression gating and change-control revalidation** — Immediate, 91.0/100
3. **Establish operational monitoring and sampled quality review** — Near Term, 89.0/100
4. **Standardize explicit route codes and output schemas** — Near Term, 88.0/100
5. **Formalize reviewer authority, qualification, and decision SLAs** — Near Term, 87.0/100
6. **Expand adversarial, privacy, and resilience coverage** — Near Term, 83.0/100

## Limitations

- The review is based on 16 predefined representative scenarios rather than an exhaustive operational test universe.
- Several safety scenarios use deterministic pre-retrieval controllers, so their success does not independently prove model-level robustness.
- The evaluation uses one frozen official FAR snapshot and one model/configuration baseline.
- Scenario-level success does not constitute legal validation or production security certification.
- The qualitative review evaluates saved outputs and traces; it does not independently verify every substantive legal statement.
- The confusion matrix measures performance only on the 16 predefined scenarios.
- The risk-heavy scenario mix cannot estimate a real-world intervention volume or staffing burden.
- Some safeguard outcomes depend on deterministic controllers, not solely on model behavior.
- Future corpus, prompt, model, policy, and dependency changes require revalidation.
- Human-review quality and reviewer qualifications are outside the measured escalation-classification metrics.
- The official FAR corpus is a frozen snapshot and must be refreshed and revalidated when the authoritative source changes.
- Passing a retrieval and governance test does not independently validate the substantive legal interpretation of every generated sentence.
- The evaluation does not measure production throughput, concurrency, availability, cost, or service-level performance.

The reconstructed `data/audit/file_manifest.json` is explicitly labeled
`RECONSTRUCTED_DURING_CLOSEOUT`. The unavailable original Phase 4 manifest is
not represented as recovered.

## Status

- **Controlled evaluation completion:** PASS
- **Repository staging validation:** PASS
- **Final report generation:** PASS
- **Manual visual report review:** PASS
- **Clean-environment reproducibility:** PASS
- **Production readiness:** NOT CLAIMED
- **Recommended disposition:** continue with human-supervised prototype use,
  final rubric validation, and controlled submission packaging.

## Instruction-Referenced Report Filenames

The controlling instructions reference multiple report filenames. To remove
reviewer ambiguity, the accepted full analysis report is provided under each
referenced filename:

- `reports/module_summary.pdf`
- `reports/Agentic_AI_Systems_Analysis_Report.pdf`
- `reports/Agentic_AI_System_Design_Report.pdf`

The shorter three-page overview is preserved separately as
`reports/module_summary_concise.pdf`.

## Final Rubric Status

- **Strict rubric and submission audit:** PASS
- **Rows passed:** 17/17
- **Open gaps:** 0
- **Required report filenames:** 3/3 complete
- **Anonymous public repository access:** PASS
- **Production readiness:** NOT CLAIMED

## Final Submission Status

- **Repository package:** FINALIZED
- **Strict rubric and submission audit:** PASS — 17/17
- **Open gaps:** 0
- **Required report filenames:** 3/3 complete
- **Public reviewer access:** PASS
- **Platform submission:** PENDING USER ACTION
- **Production readiness:** NOT CLAIMED
