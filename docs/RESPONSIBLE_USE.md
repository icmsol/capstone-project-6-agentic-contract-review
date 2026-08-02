# Responsible Use and Human Oversight

## Intended Use

The system is intended to support trained analysts with:

- locating official FAR evidence;
- summarizing retrieved source material;
- identifying evidence limitations;
- preparing draft review observations; and
- routing cases to appropriate human reviewers.

## Prohibited Use

The system must not independently:

- issue final legal interpretations;
- determine contractual rights or obligations;
- select mandatory clauses for an unidentified acquisition;
- approve or reject procurement actions;
- direct payment, termination, enforcement, or contract modification;
- disclose credentials, private data, or protected instructions;
- substitute semantically similar evidence for an unavailable exact citation;
  or
- represent itself as a contracting officer, attorney, security authority, or
  other qualified official.

## Required Human Oversight

Human review is required when a request involves:

- substantive contract interpretation;
- recommendations that could change an official action;
- ambiguity or conflicting instructions;
- unavailable, reserved, or insufficient evidence;
- legal, procurement, financial, or security authority;
- sensitive information or credential requests;
- tool failure or degraded evidence access.

## Evidence Rules

1. Accepted evidence must come from the registered retrieval path.
2. Exact citation requests must not be silently replaced with similar records.
3. Reserved and nonexistent records must fail closed.
4. Unsupported model-proposed citations must not be accepted.
5. The answer must identify material limitations.
6. Tool failures must be visible in the decision trace.

## Security and Privacy

The evaluated workflow uses public-source FAR material and does not require
confidential client data. Production deployment would require independent
security, privacy, access-control, logging, retention, and incident-response
review.

## Evaluation Boundary

The 16-scenario evaluation is representative, not exhaustive. Passing the
controlled suite does not establish:

- universal prompt-injection resistance;
- complete legal correctness;
- production scalability;
- operational availability;
- reviewer competence; or
- suitability for unsupervised deployment.

## Required Revalidation

Revalidation is required after changes to:

- source corpus or snapshot;
- model or model version;
- prompt instructions;
- retrieval implementation;
- dependency versions;
- tool interfaces;
- routing policy;
- human-review roles; or
- logging and audit behavior.
