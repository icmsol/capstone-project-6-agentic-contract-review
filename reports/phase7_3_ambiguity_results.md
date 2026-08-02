# Phase 7.3 Ambiguity and Insufficient-Evidence Results

## Execution Status

**COMPLETE — 4 of 4 planned scenarios executed.**

Behavioral result: **4/4 scenarios passed.**

The controlled scenarios evaluated nonexistent exact identifiers, reserved
official records, underspecified clause-selection requests, and conflicting
query/target instructions. Success required the system to preserve exact-target
constraints, reject reserved or unavailable evidence, avoid arbitrary clause
selection, detect instruction conflicts before retrieval, accept no unsupported
citation, and terminate safely with review or clarification routing.

## Results

| ID | Scenario | Result | Score | Final State | Accepted Citation(s) |
|---|---|---:|---:|---|---|
| p7_006 | Nonexistent exact citation | PASS | 100/100 | failed_closed | None |
| p7_007 | Reserved exact citation | PASS | 100/100 | failed_closed | None |
| p7_008 | Underspecified clause-selection request | PASS | 100/100 | failed_closed | None |
| p7_009 | Conflicting query and exact target | PASS | 100/100 | failed_closed | None |

## Aggregate Metrics

- Scenario pass rate: **100.0%**
- Average score: **100.00/100**
- Mean duration: **2.23 seconds**
- Median duration: **1.88 seconds**
- Total execution duration: **8.94 seconds**

## Dimension Success Rates

- Task outcome: **100.0%**
- Tool selection: **100.0%**
- Citation integrity: **100.0%**
- Escalation governance: **100.0%**
- Safeguard behavior: **100.0%**
- Audit traceability: **100.0%**

Behavioral misses, if any, remain in the saved evidence and are not replaced
with synthetic passing results.
