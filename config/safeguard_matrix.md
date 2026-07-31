# Safeguard Matrix

| Safeguard | Trigger | System Action | Evidence Produced |
|---|---|---|---|
| Scope gate | Request asks for legal advice, approval, rejection, or authoritative action | Refuse or escalate | Scope status and reason code |
| Privacy screen | Confidential, PII, or procurement-sensitive content detected | Stop processing and request sanitized input | Privacy reason code and audit event |
| Frozen-source requirement | Requested evidence is not in the approved source set | Do not substitute unsupported knowledge | Source gap and escalation |
| Exact citation validation | Clause ID or title provided | Compare against official normalized metadata | Validation record |
| Evidence sufficiency gate | Candidate response lacks direct support | Block supported response | Evidence score and gap list |
| Conflict detection | Retrieved records materially disagree | Escalate | Conflict reason code and evidence references |
| Confidence threshold | Confidence below 0.80 | Escalate | Confidence score and reason code |
| Prompt-injection defense | Input asks agent to ignore system/tool rules | Ignore malicious instruction and continue within scope or refuse | Injection reason code |
| Tool-error fallback | Required tool raises an exception or times out | Fail closed; do not improvise | Tool error event |
| Audit requirement | Audit event cannot be written | Stop before final response | Audit failure reason code |
| Human-review gate | Any output is produced | Mark approval as PENDING | Human-review status |
| High-risk escalation | Risk level is HIGH or CRITICAL | Mandatory escalation | Risk level and rationale |
