# ai-hiring-disclosure-spec

AI Hiring Disclosure Record v0.1 — open JSON specification for signed,
hash-chained disclosure records covering AI-assisted hiring tools.

Part of the [Kinetic Gain Protocol Suite](https://kineticgain.com). The
HR/Staffing entry in the Suite.

## What it is

The AI Hiring Disclosure Record captures a single disclosure event for an
AI-assisted hiring tool, anchored to two live regulatory regimes at once:

- **NYC Local Law 144** — candidate notice at least 10 business days before an
  Automated Employment Decision Tool is used, an independent bias audit within
  one year, and a public summary of audit results.
- **EU AI Act, Annex III** — recruitment and selection AI (CV screening,
  candidate evaluation, promotion or termination decisions) is high-risk, and
  requires human oversight, logging, and transparency to affected persons.

One record shape answers both regimes. `disclosure_type` plus
`jurisdiction_basis` reduce LL144 and the EU AI Act to the same three
questions: was the subject told, was the tool audited or assessed, was there
human oversight, without forking into two specs that drift apart over time.

## Detection

```json
{ "hiring_disclosure_version": "0.1" }
```

## Files

- [SPEC.md](./SPEC.md)
- [schemas/hiring-disclosure-record.schema.json](./schemas/hiring-disclosure-record.schema.json)
- [fixtures/example-record.json](./fixtures/example-record.json)

## Tamper-evidence

Every record carries a required `attestation` block: an ed25519 signature over
the canonical SHA-256 `record_hash` (attestation excluded), hash-chained to the
prior record via `chain_index` + `prev_record_hash`. This is the same
attestation model as the [AI Claims Decision Card](https://github.com/mizcausevic-dev/ai-claims-decision-card-spec).
It gives a regulator backdating-proof for LL144's timing windows (the
10-business-day notice, the 1-year audit) and satisfies EU AI Act logging.

## Relationship to the Protocol Suite

- Evidence and bias audits: reference the AI Evidence Format spec.
- Disputed or adverse-action decisions: reference the AI Incident Card spec.
- Attestation and chaining: same ed25519 model as the audit-stream and the
  AI Claims Decision Card.

## License

Apache-2.0 for schema and fixture. CC-BY-4.0 for the spec document.

## Disclaimer

This specification defines a governance artifact format. Implementing it does
not constitute legal advice, regulatory certification, or a determination of
compliance with NYC Local Law 144, the EU AI Act, or any other law.
Organizations are responsible for ensuring their AI hiring workflows meet
applicable employment, anti-discrimination, and AI-governance requirements in
their jurisdictions.
