# Changelog

## [0.1] - 2026-07-06

### Added
- Initial schema for AI Hiring Disclosure Records, anchored to NYC Local Law 144
  (AEDT candidate notice + independent bias audit) and EU AI Act Annex III
  (high-risk employment AI).
- Required `attestation` block with a full ed25519 hash chain (`record_hash`,
  `signature`, `chain_index`, `prev_record_hash`), matching the AI Claims
  Decision Card (InsurTech) attestation model. Decided in favor of chaining to
  give regulators backdating-proof for LL144's timing windows.
- Conditional validation: `bias_audit_ref` is required when `disclosure_type` is
  `bias_audit_summary`.
- Fictional fixture at `fixtures/example-record.json`, validated locally with
  ajv (draft-07 + ajv-formats): passes with zero errors, and the negative case
  (a `bias_audit_summary` with null `bias_audit_ref`) is correctly rejected.

### Reconciled from draft
- Repo name `ai-hiring-disclosure-spec` confirmed (no collision).
- Detection key `hiring_disclosure_version` confirmed (no collision in the estate).
- Version pinned to `0.1` (const detection value).
- Tamper-evidence open question closed: full hash chain adopted (SPEC section 5).
