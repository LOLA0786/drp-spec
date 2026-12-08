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

A record envelope MAY instead be a bound hybrid envelope (Rule 7.1) over
the same `record_hash`. A verifier checks it as Rule 7.3 says, and
`tools/verify_records.py --require-hybrid-records` refuses any record
envelope that is not one.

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

## Rule 7 — Hybrid post-quantum signatures (checkpoints and other evidence)

A signature MAY be hybrid: Ed25519 and ML-DSA-65 (FIPS 204). The envelope
is the Rule 3 envelope with `algorithm` set to `"Ed25519+ML-DSA-65"` and
more fields:

    {
      "algorithm": "Ed25519+ML-DSA-65",
      "binding": "pv-hybrid-envelope/2",
      "signed_hash": "<hash>",
      "signature": "<Ed25519 signature, 128 hex>",
      "public_key": "<Ed25519 public key, 64 hex>",
      "key_id": "<optional key identifier>",
      "pq_public_key": "<ML-DSA-65 public key, 3,904 hex>",
      "pq_key_id": "<sha256 of the raw ML-DSA-65 public key, 64 hex>",
      "pq_signature": "<ML-DSA-65 signature, 6,618 hex>"
    }

### 7.1 Bound envelopes (what signers produce)

With `"binding": "pv-hybrid-envelope/2"`, BOTH halves sign one message:

    M = "pv-hybrid-envelope/2" || 0x00 || H || K || P        (117 bytes)

where `H` is the 32 raw bytes of `signed_hash`, `K` the 32 raw bytes of
the Ed25519 `public_key`, and `P` the 32 raw bytes of `pq_key_id`. Ed25519
signs `M`. ML-DSA-65 signs `M` with an EMPTY FIPS 204 context string: the
prefix carries the domain separation, and an empty context is what a key
held in a KMS or HSM can produce. Signers MUST produce bound envelopes.

### 7.2 Parallel envelopes (still verified)

Without `binding`, both halves sign the ASCII hex of `signed_hash`
(Rule 1), the ML-DSA-65 half under the FIPS 204 context string
`pv-hybrid-envelope/1`. Such envelopes were produced before 7.1 and remain
verifiable; their halves are separable, so only a pinned ML-DSA key id
(item 4) refuses one stripped back to Ed25519.

### 7.3 Verification

A conforming verifier:

1. MUST recompute `pq_key_id` from `pq_public_key` and reject a mismatch;
   it MUST NOT trust the key id the envelope states.
2. MUST reject an envelope with any other field set or any other length,
   so another ML-DSA parameter set is refused, not accepted, and MUST
   reject a `binding` value other than `"pv-hybrid-envelope/2"`.
3. For a bound envelope, MUST verify BOTH halves over `M`, whether or not
   an ML-DSA key id is pinned. A bound signature stripped of its ML-DSA
   half, or paired with another ML-DSA key, then fails for every verifier.
4. When given a pinned ML-DSA key id, MUST require a hybrid signature
   whose `pq_key_id` is pinned, and MUST require both halves to verify. An
   Ed25519-only signature then fails.
5. When given no pinned ML-DSA key id, MAY accept a bound envelope and
   MUST report that the ML-DSA key is not pinned: only the Ed25519 key
   vouches for it, and whoever can forge Ed25519 can vouch for its own.
   For a parallel envelope it MAY verify the Ed25519 half alone and MUST
   report that the post-quantum half was not verified.

Rationale: a quantum computer that can forge Ed25519 does not break
SHA-256. In the reference runtime this envelope signs log checkpoints
(`pv-checkpoint/1`), which commit to every earlier record through a SHA-256
accumulator, so a hybrid-signed checkpoint held outside the operator's reach
keeps the origin of every record it covers. The same envelope, verified the
same way over each object's own hash, signs witness countersignatures
([CHECKPOINTS.md](CHECKPOINTS.md) section 4) and export manifests
([EXPORT-MANIFEST.md](EXPORT-MANIFEST.md)): the evidence kept longest, where
a signature forged later costs most. A record envelope MAY be one too
(Rule 3), so a record carries its post-quantum origin on its own, not only
through a checkpoint that covers it. A record envelope MUST be bound: a
verifier refuses a parallel one.

### 7.5 Record envelopes

For a record envelope, items 1 to 5 of 7.3 apply with `signed_hash` the
record's `record_hash`. In addition, a conforming verifier:

1. MUST refuse a parallel (unbound) hybrid record envelope.
2. Given a pinned ML-DSA key id and record envelopes but no checkpoint or
   manifest, MUST fail when no record envelope is hybrid: nothing
   post-quantum was then verified.
3. When asked to require hybrid records, MUST fail every record envelope
   signed with Ed25519 alone. Otherwise it MAY accept them (records signed
   before a signer started signing records hybrid) and MUST report how many
   record envelopes were hybrid and whether their ML-DSA key was pinned.

### 7.4 Vectors

`test-vectors/hybrid/` holds a fixed export (`records.jsonl`, the `clean`
vector), its Ed25519 envelopes, and a checkpoint signed in each way a
verifier must accept or refuse, bound and parallel. `manifest.json` gives
each case's checkpoint, whether the ML-DSA key id is pinned, and the exit
code and message expected; `keys.json` publishes the test keys.
ML-DSA-65 signing is hedged, so these files are the vectors and a
regenerated set differs byte for byte while meaning the same.
`python3 tools/check_hybrid_vectors.py test-vectors/hybrid` runs the
reference verifier over them; `--verifier` runs another one with the same
command line.
