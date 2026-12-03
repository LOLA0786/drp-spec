# DRP Signing — Normative Rules

Signing is a layer ABOVE the record format. Records are complete and
verifiable without signatures; signatures add non-repudiation.

## Rule 1 — Sign the record_hash, never a re-canonicalized body

A signature is Ed25519 over the ASCII bytes of the record's
`record_hash` (the 64-char lowercase hex string). Implementations MUST
NOT re-serialize the record to produce signing input. Rationale: two
runtimes canonicalizing "the same" JSON with different separators or
type coercion produce different digests; signing the already-sealed
record_hash makes the signature independent of any second
serialization path.

## Rule 2 — The chain link is inside the digest

`prev_hash` (decisions) and the decision-anchored `prev_hash`
(execution events) are part of the hashed payload. A conformant
verifier MUST reject any scheme that excludes chain-link fields from
the signed digest. Rationale: a signature that covers a record but not
its position in history permits silent re-ordering and re-chaining of
individually-valid records.

## Rule 3 — Signature envelope

A signature is carried in a detached envelope, never inside the
hashed payload:

    {
      "algorithm": "Ed25519",
      "signed_hash": "<record_hash of the signed record>",
      "signature": "<hex>",
      "public_key": "<hex>",
      "key_id": "<optional key identifier>"
    }

The signed record references its envelope via `receipt_ref` and a
`signed_as` edge. Envelope creation is the producer that activates
those fields; until a signer runs, they are null/absent per the
producer-gated field policy.

## Rule 4 — Verification order

1. Verify the record (hash recomputation, chain position) WITHOUT the
   signature.
2. Verify the signature over record_hash.
A signature over a record that fails step 1 is meaningless and MUST
be reported as a record failure, not a signature failure.

## Rule 5 — Execution events are signed too

An execution event is evidence of what happened after a decision; for a
BLOCK it is the evidence that the block held. A conforming producer signs
every execution event exactly like a decision (Rule 1 over its own
`record_hash`). A conforming verifier in trusted mode MUST require one
valid envelope from a trusted key for every decision AND every execution
event. Rationale: an unsigned execution event can be rewritten (e.g.
status `ok` to `refused`) and re-hashed by anyone holding the file,
erasing an enforcement divergence.

## Rule 6 — Trust comes from configuration, never from the envelope

The `public_key` inside an envelope is a hint, not a trust root. Verifiers
MUST check signatures only against keys the auditor supplied out of band.

## Legacy formats

Pre-DRP receipt formats (line-concatenation chains, digests excluding
chain links, coercing canonicalizations) are non-conformant. Existing
ledgers in such formats should be marked with their legacy version
identifier and verified by their original tools; new records MUST be
drp/0.1.

## Rule 6 — Hybrid post-quantum signatures (checkpoints)

A signature MAY be hybrid: Ed25519 and ML-DSA-65 (FIPS 204) over the same
bytes, the ASCII hex of `signed_hash` (Rule 1). The envelope is the Rule 3
envelope with `algorithm` set to `"Ed25519+ML-DSA-65"` and exactly three
more fields:

    {
      "algorithm": "Ed25519+ML-DSA-65",
      "signed_hash": "<hash>",
      "signature": "<Ed25519 signature, 128 hex>",
      "public_key": "<Ed25519 public key, 64 hex>",
      "key_id": "<optional key identifier>",
      "pq_public_key": "<ML-DSA-65 public key, 3,904 hex>",
      "pq_key_id": "<sha256 of the raw ML-DSA-65 public key, 64 hex>",
      "pq_signature": "<ML-DSA-65 signature, 6,618 hex>"
    }

The ML-DSA-65 signature uses the FIPS 204 context string
`pv-hybrid-envelope/1`. A conforming verifier:

1. MUST recompute `pq_key_id` from `pq_public_key` and reject a mismatch;
   it MUST NOT trust the key id the envelope states.
2. MUST reject an envelope with any other field set or any other length,
   so another ML-DSA parameter set is refused, not accepted.
3. When given a pinned ML-DSA key id, MUST require a hybrid signature and
   MUST require BOTH halves to verify. An Ed25519-only signature then
   fails: that is what stops a hybrid signature stripped back to its
   classical half.
4. When given no pinned ML-DSA key id, MAY verify the Ed25519 half alone,
   and MUST report that the post-quantum half was not verified.

Rationale: a quantum computer that can forge Ed25519 does not break
SHA-256. In the reference runtime this envelope signs log checkpoints
(`pv-checkpoint/1`), which commit to every earlier record through a SHA-256
accumulator, so a hybrid-signed checkpoint held outside the operator's reach
keeps the origin of every record it covers. Record envelopes remain Ed25519
(Rule 3). The checkpoint format is defined by the reference runtime
(`agent_dna/checkpoint.py`, ADR 0050) until this specification describes it.
