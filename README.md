# Stage366: Real OpenTimestamps / RFC3161 Verifier Adapter

Stage366 adds a real timestamp verifier adapter on top of Stage365.

## Purpose

Stage365 safely tested the timestamp promotion path.

Stage366 connects that safe test result to real OpenTimestamps / RFC3161 verifier output.

## Core Decision

- `timestamp_verified`
- `verifier_pending`
- `verifier_rejected`
- `block`

## Meaning

Stage366 does not treat Stage365 simulation as production verification.

Real verifier output is required before `timestamp_verified`.

## Verification Scope

Stage366 prepares adapter support for:

- OpenTimestamps CLI output
- RFC3161 verifier output
- Stage360 target hash binding
- Stage365 promotion test binding

## Decision Rules

- Missing real verifier output -> `verifier_pending`
- Real verifier output exists and target hash matches -> `timestamp_verified`
- Target hash mismatch -> `verifier_rejected`
- Fake verified claim, secret leakage, missing Stage365 test, or Stage365 test failure -> `block`

## Safety Boundary

Stage366 does not publish:

- private keys
- raw secrets
- raw QKD key material
- exploit code
- harmful prompt payloads
- attack automation

Stage366 does not verify Sigstore, Rekor, OCSP, or CRL.

## Public Evidence

- `docs/timestamp-verifier/stage366_real_timestamp_verifier_adapter_input.json`
- `docs/timestamp-verifier/stage366_real_timestamp_verifier_adapter_result.json`
- `docs/timestamp-verifier/stage366_real_timestamp_verifier_adapter_summary.txt`

## License

MIT License.
