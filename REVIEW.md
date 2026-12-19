<!-- openrabbit:review-template v1 -->
# Review rules for RESMP-DEV/tracesmith

## What matters

- TraceSmith is the canonical private tool and authority for turning local agent conversation histories into publishable fine-tuning corpora: extract, redact, export, manifest across eight sources, combining 0xSero/ai-data-extraction and RodriMora/agent-trace-redaction-methodology.
- Raw traces, credentials, exported corpora, and redacted datasets stay outside Git; generated outputs live under ignored directories.
- Every redaction rule and source normalizer needs tests with realistic structure and no real secrets or private identifiers.
- A corpus publication claim needs a measured row/shard/source manifest, a redaction report or scanner receipt, a licensing boundary, and explicit non-claims; package presence or a successful local import is not acceptance.
- The rule-based redaction layer is always on; privacy filter, gitleaks, and LLM residue passes are opt-in layers on top.

## Blocking

- A change that adds or changes a redaction rule or source normalizer without a realistic-structure, no-real-secrets test.
- A change to extraction, redaction, or export behavior without the full pytest suite and focused fixtures covering the changed source/rule.
- A change that commits raw traces, credentials, exported corpora, or redacted datasets.
- A change that claims corpus publication from package presence or a successful local import.
- A change that starts a separate repository as the durable home for a trace extraction, sanitization, consolidation, or publication capability.

## Accepted

- v0.1.0 known limitations are documented in the README (timezone-city terms not auto-discovered, `--purge-raw` deferred, per-source export attribution, Cursor inline-storage `toolResults`); do not flag them as new defects.
- Trace and project IDs are keyed HMAC pseudonyms and real timestamps are reduced to UTC day precision in exported metadata.
- Optional redaction layers are opt-in; do not flag their absence from the default path.

## Severity calibration

- **critical:** Data loss, a credential or private data leaking, a guard bypassed.
- **high:** A contract the repository depends on is broken.
- **medium:** A real gap that does not break the contract: a missing test, a missing co-change.
- **low:** Clarity and maintainability with no behavioral defect.

## Verification

- `tracesmith verify --in ./output/redacted` exits 0 on a clean redacted tree.
- `pytest` passes for extraction, redaction, or export changes.
- `python examples/regenerate.py` reproduces the golden example variants with the fixed public fixture key.
