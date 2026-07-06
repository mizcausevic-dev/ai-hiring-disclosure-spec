# SPEC: AI Hiring Disclosure Record

**Version:** 0.1
**Status:** Published draft. Name, scope, and tamper-evidence reconciled.
**Detection key:** `hiring_disclosure_version` (const `"0.1"`)
**License:** Apache-2.0 (schema, fixtures) / CC-BY-4.0 (this document)

## 1. Purpose

Defines a disclosure record for AI-assisted hiring tool usage that satisfies two
live regulatory regimes at once instead of forcing two separate specs:

- **NYC Local Law 144** — candidate notice and independent bias audit for
  Automated Employment Decision Tools (AEDTs).
- **EU AI Act Annex III** — high-risk classification, human oversight, and
  transparency for recruitment and selection AI.

## 2. Position in the Suite

The HR/Staffing entry in the [Kinetic Gain Protocol Suite](https://kineticgain.com).
Greenfield: no bridge code or phantom-gap to reconcile against, unlike the
InsurTech buildout. It reuses the InsurTech attestation model (see section 5).

## 3. Record structure

Full definition in [schemas/hiring-disclosure-record.schema.json](./schemas/hiring-disclosure-record.schema.json).
Summary:

| Field | Type | Purpose |
|---|---|---|
| `hiring_disclosure_version` | string (const `"0.1"`) | Detection key |
| `record_id` | uuid | Unique per disclosure event |
| `tool_ref` | object | Name, vendor, purpose of the AI hiring tool being disclosed |
| `disclosure_type` | enum | `pre_use_candidate_notice`, `bias_audit_summary`, `alternative_process_request`, `high_risk_classification_notice`, `human_oversight_log` |
| `jurisdiction_basis` | array of enum | `nyc_ll144`, `eu_ai_act_annex_iii`, `other`. One event can satisfy both regimes at once |
| `event_date` | date | When the notice, audit, or log entry occurred |
| `candidate_ref` | string | Opaque hashed candidate identifier, never raw PII |
| `bias_audit_ref` | object or null | Auditor, scope, published URL, adverse impact ratio. **Required when `disclosure_type` is `bias_audit_summary`** |
| `human_oversight` | object or null | Reviewer id and review type. Recommended for EU AI Act Annex III high-risk log entries |
| `retention_class` | enum | `standard-7yr`, `litigation-hold`, `regulatory-hold` |
| `disclaimer` | string or null | Optional governance-artifact disclaimer |
| `attestation` | object | **Required.** ed25519 signature + hash chain. See section 5 |

## 4. Why one record type covers two regimes

NYC LL144 and EU AI Act Annex III both reduce to the same three questions: was
the subject told, was the tool audited or assessed, was there human oversight.
`disclosure_type` plus `jurisdiction_basis` lets one schema answer all three
without forking into two specs that drift apart over time.

The schema enforces the LL144-specific coupling with a conditional: when
`disclosure_type` is `bias_audit_summary`, `bias_audit_ref` is required and must
be an object, not null. A bias-audit disclosure with no audit reference is
rejected at validation time.

## 5. Tamper-evidence (decided: full hash chain)

The draft left this open. It is now decided: **records carry a required
`attestation` block with a full hash chain**, the same mechanism as the
[AI Claims Decision Card](https://github.com/mizcausevic-dev/ai-claims-decision-card-spec)
(InsurTech).

Rationale: LL144's 10-business-day notice window and 1-year audit window are both
timing requirements. A regulator can ask for proof a record was not backdated.
An unchained signature proves authorship but not ordering; a hash chain proves
both. Since the InsurTech attestation model already exists and is implemented,
adopting it here costs nothing and closes the backdating gap directly.

`attestation` fields:

| Field | Type | Meaning |
|---|---|---|
| `record_hash` | 64-hex | SHA-256 of the canonical JSON with the `attestation` object excluded |
| `signature` | 128-hex | ed25519 signature over `record_hash` |
| `algorithm` | const `ed25519` | Signature algorithm |
| `signing_key_id` | string | Identifier of the signing key |
| `signed_at` | date-time | Attestation timestamp |
| `chain_index` | integer ≥ 0 | Position in the chain. Starts at 0 |
| `prev_record_hash` | 64-hex or null | `record_hash` of the preceding record, or null for `chain_index` 0 |

**Canonical hashing.** `record_hash` is the SHA-256, lowercase hex, of the JSON
serialization of the record with the `attestation` key removed, keys sorted
recursively (deep), and no insignificant whitespace. This is byte-identical to
the canonicalization used across the Suite.

## 6. Relationship to other Suite specs

- **AI Evidence Format** — reference from `bias_audit_ref` for the underlying
  evidence bundle.
- **AI Incident Card** — reference from a disputed or adverse-action decision.
- **AI Claims Decision Card / audit stream** — same ed25519 hash-chain model.

## 7. Repurposing note

`disclosure_type` plus `jurisdiction_basis` — one record shape, multiple
regulatory triggers — is the reusable part. A LegalTech AI Research Disclosure
spec faces the same multi-jurisdiction shape (state bar AI guidance plus
potential EU AI Act overlap) and can fork this structure instead of starting
from a blank schema.

## 8. Disclaimer

This specification defines a governance artifact format. It is not legal advice,
regulatory certification, or a determination of compliance with NYC Local Law
144, the EU AI Act, or any other law. Organizations remain responsible for their
own regulatory obligations.
