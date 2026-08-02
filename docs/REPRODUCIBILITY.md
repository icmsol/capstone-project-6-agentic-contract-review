# Reproducibility Guide

## Scope

This guide documents how to inspect and reproduce the project from a clean
environment. It distinguishes between:

- rerunning the complete live agent workflow, which requires secure API access;
- validating the saved executed notebook and preserved evidence, which does not;
- restoring the frozen evaluation baseline from checksum-verified artifacts.

## Tested Environment

- Primary execution environment: Google Colab
- Remaining closeout environment: CPU runtime
- Notebook: `agentic_system.ipynb`
- Total notebook cells: **71**
- Markdown cells: **38**
- Code cells: **33**
- Executed code cells in the saved notebook: **27**
- Saved outputs: **31**
- Pinned requirement lines: **8**

## Clean Environment Setup

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
pip install -r requirements.txt
```

On Windows PowerShell, activate with:

```powershell
.venv\Scripts\Activate.ps1
```

## Secure Credential Configuration

The live workflow requires an API credential. Store it in the environment's
secret manager or an environment variable. Never hard-code it in:

- the notebook;
- shell history;
- committed configuration;
- reports;
- audit logs; or
- screenshots.

The repository intentionally contains no credential value.

## Execution Modes

### Mode A — Review the Saved Evidence

This mode requires no API call.

1. Open `agentic_system.ipynb`.
2. Review the saved outputs through Phase 9.
3. Inspect:
   - `reports/phase7_8_final_evaluation_synthesis.md`
   - `outputs/phase7/phase7_consolidated_scores.csv`
   - `data/audit/phase7_behavioral_metrics.json`
   - `data/audit/phase7_6_qualitative_review.json`
   - `data/audit/phase7_7_escalation_tradeoff_metrics.json`

### Mode B — Restore the Frozen Closeout Baseline

Use the checksum-verified Google Drive archives documented by the notebook's
Phase 8.1 restore evidence. This restores the completed evaluation baseline
without rerunning the live agent.

### Mode C — Full Live Rerun

A full live rerun requires:

1. secure API access;
2. internet access to the approved official source;
3. the pinned environment;
4. execution in notebook order;
5. confirmation of corpus and configuration checksums;
6. revalidation of all 16 representative scenarios.

A changed model, prompt, corpus, package version, retrieval implementation, or
governance rule creates a new candidate and requires revalidation.

## Determinism and Version Control

The project preserves:

- a frozen official FAR snapshot;
- deterministic record normalization;
- fixed evaluation scenarios;
- persistent retrieval artifacts;
- versioned prompts and configuration;
- candidate identification;
- machine-readable metrics;
- checksum-verified closeout archives.

Model-generated text may still vary across reruns. Deterministic controllers
govern evidence acceptance, routing, and terminal case disposition.

## Expected Validation Results

For the frozen candidate:

- scenario pass count: **16/
  16**
- average score: **100.00/100**
- false escalations:
  **0**
- missed escalations:
  **0**
- open security findings:
  **0**

## Known Provenance Limitation

The original Phase 4 `file_manifest.json` could not be recovered from Git
history, loose Google Drive files, or the searched project archives. The
repository therefore includes a transparently reconstructed closeout manifest.
It records the currently verified source and corpus files and does not claim to
be the unavailable original.
