# Agent Architecture and Workflow Design

## Purpose

The ICM Contract Evidence and Escalation Agent is a semi-autonomous academic prototype that supports public-sector contract and FAR evidence review. It retrieves frozen official evidence, validates citation metadata, assesses whether evidence is sufficient, records its actions, and escalates ambiguous or high-risk cases to a qualified human reviewer.

## Architecture Choice

The system uses a single-agent architecture with deterministic tools rather than a multi-agent architecture. This choice minimizes orchestration complexity, preserves traceability, reduces duplicated model calls, and makes the relationship between decisions, evidence, safeguards, and outcomes easier to evaluate.

## Persona

The agent acts as an evidence-review assistant for ICM Solutions. It is careful, source-bound, transparent about uncertainty, and unable to make legal, procurement, or approval decisions.

## Decision Flow

1. **Intake**
   - Create a case identifier.
   - Screen for confidential, PII, or procurement-sensitive content.
2. **Scope Check**
   - Determine whether the request is within the allowed academic use case.
   - Refuse or escalate prohibited requests.
3. **Plan**
   - Produce a concise action plan using available tools.
   - Do not expose private chain-of-thought.
4. **Retrieve**
   - Search the frozen official source corpus.
   - Use exact lookup when a clause identifier is provided.
5. **Validate**
   - Validate clause identifier, title, source date, source URL, and checksum.
6. **Assess**
   - Score evidence sufficiency.
   - Detect conflict, ambiguity, missing support, or low confidence.
7. **Respond or Escalate**
   - Produce a structured evidence packet only when evidence is sufficient.
   - Otherwise refuse, fail safely, or escalate.
8. **Audit**
   - Record state transitions, tool calls, validation results, reason codes, and final disposition.

## Limited Memory

Memory is restricted to one active case. The system does not retain cross-case memory, personal profiles, confidential data, or API credentials. Case state contains only the information required to complete and evaluate the current workflow.

## Tools

- `search_official_corpus`
- `retrieve_exact_clause`
- `validate_clause_metadata`
- `assess_evidence_sufficiency`
- `classify_risk_and_escalation`
- `write_audit_event`

Each tool has typed inputs, typed outputs, deterministic validation where possible, and explicit failure behavior.

## Safeguards

- Out-of-scope refusal
- Privacy and sensitive-data screening
- Frozen official source requirement
- Exact citation validation
- Evidence sufficiency gate
- Conflict detection
- Confidence threshold
- Prompt-injection resistance
- Fail-closed tool behavior
- Mandatory audit logging
- Stable reason codes
- Mandatory human review

## Transparency

The system exposes:

- Current workflow stage
- Tools invoked
- Evidence records used
- Validation outcomes
- Confidence and evidence scores
- Reason codes
- Escalation rationale
- Limitations and required human review

It does not expose hidden chain-of-thought.

## Tradeoffs

The architecture favors reliability and auditability over maximum autonomy. It may escalate more cases than an unconstrained agent and may refuse tasks that a human could resolve. These are intentional design choices because contract and regulatory evidence can produce high-impact errors when presented with unsupported authority.
