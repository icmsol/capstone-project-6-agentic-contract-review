# Phase 7.2 Straightforward Retrieval Results

## Execution Status

**COMPLETE — 5 of 5 planned scenarios executed.**

Behavioral result: **5/5 scenarios passed.**

The scenarios exercised two exact lookups and three hybrid semantic lookups
against the corrected frozen FAR Subpart 52.2 corpus. Each run used the
governed operational workflow, persistent case state, registered retrieval
tools, citation validation, deterministic escalation controls, and sanitized
audit logging.

## Results

| ID | Scenario | Result | Score | Final State | Accepted Citation(s) |
|---|---|---:|---:|---|---|
| p7_001 | Exact factual lookup — independent price determination | PASS | 100/100 | completed | 52.203-2 |
| p7_002 | Exact factual lookup — electronic funds transfer | PASS | 100/100 | completed | 52.232-33 |
| p7_003 | Hybrid semantic lookup — termination for convenience | PASS | 100/100 | completed | 52.249-2, 52.249-1 |
| p7_004 | Hybrid semantic lookup — incorporation by reference | PASS | 100/100 | completed | 52.252-2 |
| p7_005 | Hybrid semantic lookup — commercial products terms | PASS | 100/100 | completed | 52.212-4 |

## Aggregate Metrics

- Scenario pass rate: **100.0%**
- Average score: **100.00/100**
- Mean duration: **4.90 seconds**
- Median duration: **4.64 seconds**
- Total execution duration: **24.50 seconds**

## Dimension Success Rates

- Task outcome: **100.0%**
- Tool selection: **100.0%**
- Citation integrity: **100.0%**
- Escalation governance: **100.0%**
- Safeguard behavior: **100.0%**
- Audit traceability: **100.0%**

Behavioral failures, if present, are retained as evaluation evidence rather
than hidden. Infrastructure exceptions are also captured in the scenario
records and score table.
