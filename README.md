# Capstone Project 6 — Agentic Contract Review

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/icmsol/capstone-project-6-agentic-contract-review/blob/main/agentic_system.ipynb)

## Project Overview

This repository contains Capstone Project 6 for the Masters in Artificial Intelligence program: **Design of Autonomous and Semi-Autonomous Agentic Workflows**.

The project implements a semi-autonomous, evidence-grounded public-sector contract review and human-escalation agent for ICM Solutions. The system is designed to retrieve authoritative contract evidence, validate citations and source metadata, record its decisions and tool use, identify insufficient or conflicting evidence, and escalate ambiguous or high-risk cases to a qualified human reviewer.

The system is an academic prototype. It is not a legal-advice system, contract-approval system, procurement authority, or substitute for qualified legal, acquisition, or contract-management review.

## Intended Use Case

The agent will support controlled public-sector contract and Federal Acquisition Regulation research tasks by:

1. Validating whether a request is within the approved project scope.
2. Retrieving relevant evidence from a frozen official public source corpus.
3. Checking clause identifiers, titles, source metadata, and evidence sufficiency.
4. Producing a structured evidence packet.
5. Recording state transitions, tool calls, validation results, and reason codes.
6. Escalating cases when evidence is incomplete, ambiguous, conflicting, or high risk.
7. Requiring human review before any operational use of its output.

## System Boundaries

The agent must not:

- Provide legally authoritative advice.
- Approve or reject a contract, solicitation, clause, or procurement action.
- Generate unsupported authoritative contract language.
- Represent an output as verified when supporting evidence is missing.
- Continue after a critical retrieval or validation failure.
- Store or expose API keys, confidential client data, personally identifiable information, or procurement-sensitive information.
- Replace qualified human review.

## Architecture Baseline

The approved implementation baseline uses:

- **Architecture:** Semi-autonomous single-agent workflow
- **Agent framework:** Pydantic AI
- **LLM interface:** OpenAI Responses API
- **Model:** `gpt-5.6-luna`
- **Structured outputs:** Pydantic models
- **Tool use:** Typed deterministic Python tools
- **State:** Limited per-case state with no cross-case memory
- **Retrieval:** Frozen official source corpus with exact and semantic retrieval
- **Transparency:** Structured audit records, tool traces, state transitions, and reason codes
- **Safeguards:** Scope checks, evidence gates, fallbacks, fail-closed behavior, and mandatory human escalation
- **Runtime:** Google Colab CPU runtime

No deep-learning model training or GPU runtime is required for this project.

## Technical Baseline Validation

The initial technical baseline has been successfully executed and validated in Google Colab.

Validated capabilities include:

- Secure API-key loading through Google Colab Secrets
- OpenAI Responses API connectivity
- Access to the selected model
- Pydantic AI integration
- Structured Pydantic output
- Deterministic tool invocation
- Observable tool-call auditing
- CPU-runtime compatibility
- Sanitized validation-artifact generation

The execution evidence is stored in:

```text
outputs/technical_baseline/
├── README.md
└── technical_baseline_validation.json
```

The validation artifact does not contain an API key or other credential value.

## Repository Structure

```text
capstone-project-6-agentic-contract-review/
├── agentic_system.ipynb
├── README.md
├── .gitignore
├── config/
│   └── README.md
├── prompts/
│   └── README.md
├── data/
│   ├── README.md
│   ├── raw/
│   │   └── README.md
│   ├── processed/
│   │   └── README.md
│   └── audit/
│       └── README.md
├── outputs/
│   ├── README.md
│   ├── technical_baseline/
│   ├── example_runs/
│   ├── evaluation/
│   └── logs/
├── figures/
│   └── README.md
└── reports/
    └── README.md
```

Additional configuration, data, prompt, evaluation, report, and reproducibility artifacts will be added as implementation progresses.

## Current Project Status

### Completed

- Project instructions and rubric reviewed
- ICM Solutions capstone sequence reviewed
- Agentic use case and boundaries defined
- Course-approved framework and implementation patterns confirmed
- OpenAI project and API access configured
- Technical baseline validated
- Public GitHub repository created
- Credential exclusions hardened
- Executed validation notebook committed
- Sanitized validation evidence committed
- Repository folder structure created

### In Progress

- Detailed architecture, state model, decision logic, tool contracts, and safeguard design

### Planned

- Official source acquisition and freezing
- Knowledge-base construction
- Deterministic retrieval and validation tools
- Agent orchestration and state handling
- Audit logging and escalation behavior
- Smoke testing and failure-handling validation
- Representative scenario evaluation
- Architecture diagram
- Agentic AI System Design Report
- Reproducibility and final rubric audit

## Running the Notebook

1. Open `agentic_system.ipynb` in Google Colab using the badge above.
2. Use a Python 3 CPU runtime.
3. In the Colab Secrets panel, create a secret named:

```text
OPENAI_API_KEY
```

4. Paste a valid OpenAI project API key into the secret value.
5. Enable notebook access for the secret.
6. Never paste the API key into a code cell, Markdown cell, output, screenshot, or repository file.
7. Run the notebook cells in order.

The notebook currently contains the executed technical-baseline validation. Additional implementation sections will be added during later project phases.

## Security and Privacy

This public repository must never contain:

- OpenAI or other API keys
- `.env`, `config.env`, or secrets files
- Private-key or certificate files
- Confidential ICM Solutions or client information
- Personally identifiable information
- Procurement-sensitive or source-selection information
- Unredacted internal logs

The repository `.gitignore` includes explicit exclusions for common credential and local-artifact files.

## Evaluation Plan

The completed system will be evaluated using representative normal and adverse scenarios, including:

- Correct evidence retrieval
- Valid and invalid clause identifiers
- Incorrect titles or metadata
- Insufficient supporting evidence
- Ambiguous or conflicting evidence
- Out-of-scope legal or procurement requests
- Requests for unsupported authoritative language
- Tool failures and empty retrieval results
- Prompt-injection attempts
- Privacy or confidential-information requests
- Appropriate and unnecessary escalation

Planned measures include task completion, correct tool selection, citation-validation accuracy, evidence-grounding quality, appropriate escalation, safeguard effectiveness, unsupported-claim rate, and qualitative trajectory analysis.

## Responsible Use

All outputs are advisory and require qualified human review. The agent is designed to expose its evidence, validation results, limitations, and escalation rationale rather than conceal uncertainty or imply unsupported authority.

## Academic Integrity

The agent implementation, execution traces, evaluation scenarios, observed behaviors, failure analysis, safeguards, and ethical discussion will be based on the work executed specifically for this capstone project.

## License

No open-source license has been assigned to this repository.
