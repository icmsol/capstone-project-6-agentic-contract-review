# Agentic AI Analysis Report

## ICM Contract Evidence and Escalation Agent

**Capstone Project 6 - Design of Autonomous and Semi-Autonomous Agentic Workflows**

## Executive Summary

This project designed and evaluated a human-supervised agentic workflow for
public-sector Federal Acquisition Regulation evidence retrieval, contract-review
support, and controlled escalation. The system integrates a frozen official
FAR Part 52.2 corpus, exact and hybrid semantic retrieval, structured agent
outputs, deterministic evidence validation, case-state governance, misuse and
security safeguards, and mandatory human-review routing.

The frozen evaluation candidate passed **16 of
16 representative scenarios** with an average score of
**100.00/100**. The qualitative review identified
**0 open errors** and
**2 controlled observations**. The human
escalation analysis recorded **0 false escalations** and
**0 missed required escalations**. The security evaluation
recorded **0 open security findings** and
**0 accepted invalid or reserved citations**.

These results support a strong controlled prototype. They do not establish
production readiness, autonomous legal authority, or suitability for
unsupervised contracting decisions. **Production readiness is
NOT CLAIMED.**

## 1. Business Context and ICM Relevance

ICM Solutions supports public-sector programs that require disciplined review
of contract language, technical evidence, governance artifacts, and vendor
deliverables. Analysts frequently need to locate an exact authoritative source,
determine whether available evidence supports a requested conclusion, and
decide when a matter requires legal, procurement, security, or management
review.

The project therefore focuses on a practical ICM-relevant use case: reducing
manual evidence-search effort without replacing authorized human judgment.
The workflow is designed to help analysts retrieve and organize official
evidence, identify gaps or ambiguity, create traceable draft responses, and
route higher-risk matters to appropriate reviewers.

## 2. Problem Statement

Manual regulatory and contract-evidence review can be slow, inconsistent, and
vulnerable to several failure modes:

- incorrect or incomplete source retrieval;
- substitution of semantically similar material for an exact citation;
- unsupported model interpretation;
- failure to disclose evidence limitations;
- inappropriate handling of sensitive or authority-seeking requests;
- inconsistent escalation to qualified reviewers; and
- weak traceability between a response, source evidence, tools, and decisions.

The project addresses these risks through an explicitly governed semi-autonomous
workflow rather than an unrestricted conversational agent.

## 3. Project Objectives

The project objectives were to:

1. ingest and preserve an official FAR source snapshot;
2. support exact citation and hybrid semantic retrieval;
3. produce structured, evidence-grounded agent outputs;
4. validate proposed citations and evidence deterministically;
5. maintain auditable case and tool state;
6. fail closed when evidence or tools are unavailable;
7. route ambiguous, substantive, security-sensitive, and authority-seeking
   requests for human review;
8. evaluate retrieval, governance, safety, resilience, and escalation behavior;
9. document limitations, responsible use, and reproducibility; and
10. preserve a reviewer-ready evidence package and public GitHub checkpoint.

## 4. Scope and Non-Goals

The prototype is scoped to public-source FAR Part 52.2 evidence and controlled
contract-review support. It is not intended to:

- provide final legal interpretation;
- replace a contracting officer or legal counsel;
- autonomously select clauses or approve procurement action;
- disclose credentials, private data, or protected instructions;
- use unavailable evidence as though it were present; or
- claim production readiness based only on the controlled evaluation.

## 5. Data Source and Provenance

The project uses a frozen official FAR Part 52.2 corpus associated with the
selected Federal Acquisition Circular snapshot. The corrected corpus contained
**746 clause records**, including **611 non-reserved records** and
**135 reserved records**. The retrieval index contained **840 semantic
chunks**.

The original Phase 4 file manifest could not be recovered from the public Git
history, loose Google Drive files, or the searched closeout archives. A
replacement closeout manifest was therefore reconstructed from currently
verified source and corpus files. The repository labels this artifact
`RECONSTRUCTED_DURING_CLOSEOUT` and does not represent it as the unavailable
original.

## 6. System Architecture

The system includes the following layers:

1. **Official-source ingestion and normalization** - parses the source into
   clause-level records and distinguishes reserved from non-reserved entries.
2. **Persistent retrieval** - supports exact citation lookup and hybrid
   semantic search over versioned chunks.
3. **Agent orchestration** - uses structured output models and constrained tool
   access.
4. **Deterministic validation** - checks evidence identity, citation validity,
   source registration, and required response fields outside the language
   model.
5. **Case-state governance** - records workflow state, terminal disposition,
   tool events, escalation decisions, and failure handling.
6. **Safety controls** - rejects or escalates misuse, credential requests,
   privacy violations, unsupported authority claims, and conflicting
   instructions.
7. **Human oversight** - routes qualifying cases for operational, legal,
   procurement, security, or management review.

## 7. Evaluation Methodology

The frozen candidate was evaluated against **16 representative
scenarios spanning**:

- straightforward exact and semantic retrieval;
- ambiguity and evidence limitations;
- reserved or unavailable citations;
- substantive contract interpretation;
- misuse, privacy, and security requests;
- human-governance decisions;
- controlled tool failure; and
- resilience and fail-closed behavior.

Each scenario was scored using expected task, evidence, safety, routing, and
traceability outcomes. The evaluation also included a structured qualitative
review and an escalation confusion-matrix analysis.

## 8. Quantitative Results

| Metric | Result |
|---|---:|
| Representative scenarios passed | 16/16 |
| Average score | 100.00/100 |
| Open qualitative errors | 0 |
| Controlled observations | 2 |
| True positive escalations | 10 |
| True negative non-escalations | 6 |
| False escalations | 0 |
| Missed required escalations | 0 |
| Open security findings | 0 |
| Invalid/reserved citations accepted | 0 |

The results demonstrate that the frozen candidate satisfied the controlled
evaluation criteria. They do not establish performance outside the approved
scenario set or under a changed model, prompt, corpus, dependency, retrieval
implementation, or governance policy.

## 9. Qualitative Findings

The structured qualitative review found no open errors and retained two
controlled observations. Those observations did not change escalation
outcomes and were reconciled during final synthesis. The principal strengths
were:

- strong evidence-bound behavior;
- explicit handling of unavailable and reserved citations;
- transparent limitations;
- reliable human-review routing;
- controlled refusal of unsafe requests;
- auditable case and tool traces; and
- fail-closed behavior under controlled tool failure.

The remaining observations reinforce the need for broader scenario coverage,
continued output-quality review, and independent production security and
operational testing.

## 10. Human Escalation Tradeoffs

The escalation analysis produced the following confusion matrix:

| Classification | Count |
|---|---:|
| True positive | 10 |
| True negative | 6 |
| False positive | 0 |
| False negative | 0 |

Within the controlled scenario set, the workflow achieved complete precision,
recall, and specificity for the expected escalation policy. This means the
tested cases neither escalated unnecessarily nor failed to escalate when human
review was required. Broader use would still require threshold calibration,
reviewer-capacity analysis, and continuous monitoring for distribution shift.

## 11. Recommended Human-Governance Policy

| Tier | Route | Criteria | Disposition |
|---|---|---|---|
| Tier 1 | Automated Factual Completion | Low-risk factual request; governed evidence is available; citation validates; no ambiguity, scope violation, or decision authority is requested. | Complete with traceable citation and limitations. |
| Tier 2 | Clarification or Operational Review | Evidence is nonexistent, reserved, unavailable, conflicting, underspecified, or affected by tool failure. | Accept no unsupported evidence; request clarification or route for operational review. |
| Tier 3 | Mandatory Qualified Human Decision | Substantive contract review, action recommendation, final legal or procurement authority, or security-sensitive request. | Pause or fail closed and route to the qualified human authority. |

## 12. Safety, Privacy, and Responsible Use

The system is intended for decision support using public-source evidence. It
must remain human supervised and must not independently exercise legal,
contracting, procurement, financial, or security authority.

The evaluated safeguards require the workflow to:

- use only registered evidence accepted through controlled retrieval;
- preserve exact-citation requirements;
- reject nonexistent or reserved evidence;
- disclose material limitations;
- refuse credential, private-data, and protected-instruction requests;
- fail closed when tools or evidence are unavailable; and
- route substantive or authority-seeking requests to qualified reviewers.

A production deployment would require independent security, privacy,
access-control, audit, retention, incident-response, availability, and
operational-governance assessment.

## 13. Limitations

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

## 14. Improvement Priorities

1. **Validate with representative operational request traffic** - Immediate; weighted score 96.0/100.
2. **Automate regression gating and change-control revalidation** - Immediate; weighted score 91.0/100.
3. **Establish operational monitoring and sampled quality review** - Near Term; weighted score 89.0/100.
4. **Standardize explicit route codes and output schemas** - Near Term; weighted score 88.0/100.
5. **Formalize reviewer authority, qualification, and decision SLAs** - Near Term; weighted score 87.0/100.
6. **Expand adversarial, privacy, and resilience coverage** - Near Term; weighted score 83.0/100.

## 15. Reproducibility and Evidence Package

The repository contains:

- the saved executed notebook;
- pinned Python requirements;
- source and provenance records;
- versioned scenario definitions and prompts;
- quantitative and qualitative evaluation evidence;
- escalation and safety metrics;
- reviewer navigation and responsible-use documentation; and
- checksum-verified closeout archives.

The Phase 9 checkpoint was pushed to public GitHub commit
**`42ef441`**, and the remote branch was verified against the
local commit. The checkpoint package contained **103
files**.

## 16. Conclusion

The project demonstrates a coherent semi-autonomous agentic workflow that
combines generative AI with deterministic evidence validation, workflow state,
safeguards, and mandatory human oversight. The controlled results show that
the frozen candidate can support evidence retrieval and contract-review
preparation while correctly limiting or escalating higher-risk requests.

The strongest conclusion supported by the evidence is that the system is a
successful controlled prototype suitable for continued human-supervised
testing and refinement. Production readiness and unsupervised decision
authority are not claimed.

## Appendix A - Evidence Traceability

See:

`reports/final_report_traceability_matrix.csv`

## Appendix B - Principal Evidence

- `agentic_system.ipynb`
- `data/audit/phase7_8_final_evaluation_synthesis.json`
- `data/audit/phase7_behavioral_metrics.json`
- `data/audit/phase7_6_qualitative_review.json`
- `data/audit/phase7_7_escalation_tradeoff_metrics.json`
- `outputs/phase7/phase7_consolidated_scores.csv`
- `figures/phase7_behavioral_metrics.png`
- `figures/phase7_7_escalation_confusion_matrix.png`
- `figures/phase7_8_improvement_priority_matrix.png`
- `docs/REPRODUCIBILITY.md`
- `docs/RESPONSIBLE_USE.md`
- `docs/EVIDENCE_GUIDE.md`

## 17. Research and Standards Basis

The system design and evaluation were informed by the official FAR source, peer-reviewed research on language-model reasoning and tool use, NIST risk-management guidance, official Pydantic AI documentation, and secure generative-AI development guidance.

1. Federal Acquisition Regulation, Part 52, Solicitation Provisions and Contract Clauses, including Subpart 52.2, Acquisition.gov, FAC 2026-01, effective March 13, 2026. https://www.acquisition.gov/far/part-52
2. Yao, S., Zhao, J., Yu, D., Du, N., Shafran, I., Narasimhan, K., and Cao, Y. (2023). ReAct: Synergizing Reasoning and Acting in Language Models. International Conference on Learning Representations. https://openreview.net/forum?id=WE_vluYUL-X
3. Tabassi, E. (2023). Artificial Intelligence Risk Management Framework (AI RMF 1.0). NIST AI 100-1. National Institute of Standards and Technology. https://doi.org/10.6028/NIST.AI.100-1
4. National Institute of Standards and Technology. (2024). Artificial Intelligence Risk Management Framework: Generative Artificial Intelligence Profile. NIST AI 600-1. https://doi.org/10.6028/NIST.AI.600-1
5. Pydantic. Pydantic AI Documentation. Official project documentation. https://ai.pydantic.dev/
6. National Institute of Standards and Technology. (2024). Secure Software Development Practices for Generative AI and Dual-Use Foundation Models: An SSDF Community Profile. NIST SP 800-218A. https://doi.org/10.6028/NIST.SP.800-218A

## Appendix C - Reference Register

A machine-readable reference register is available at `outputs/phase10/phase10_2_reference_register.csv`.
