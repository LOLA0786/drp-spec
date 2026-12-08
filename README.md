# DRP — Decision Runtime Protocol

An open wire format for tamper-evident, independently verifiable
AI-agent decision audit trails: what was requested, what was decided,
why, what actually executed, and proof that none of it was rewritten.

## The three questions

Agent runtimes converge on three questions, in order:

1. **Can this action ever be executed?** (deterministic authorization —
   resources, budgets, policy)
2. **Is this still the same trusted agent?** (behavioral identity —
   invariants, grants, drift)
3. **Can this decision be proven later?** (evidence — sealed records,
   hash chains, signatures, independent verification)

DRP standardizes the objects the third question produces, so any
enforcement runtime can emit them and any auditor can verify them.

## Record kinds

**DecisionRecord** — one per pre-execution authorization decision.
Sealed with SHA-256 over canonical JSON (see
[docs/CANONICAL-JSON.md](docs/CANONICAL-JSON.md) — the rules are exact
and three of them differ from common library defaults). Per-agent hash
chain; the chain link is inside the digest, so a signature over
`record_hash` covers history. Raw action arguments are never stored —
digest only.

**ExecutionEvent** — at most one per decision, reporting what actually
happened. Hash-anchored: its `prev_hash` is the decision's
`record_hash`.

Records carry a producer-gated `edges` list (`follows`, `resulted_in`;
`signed_as` upon signing). Fields without a producing component are
`null` by policy, never fabricated.

## Chain origin and external anchors

An agent's first record establishes its origin. `prev_hash` of 64 zeros
is an unanchored genesis; any other value is an **external provenance
anchor** binding the chain to state outside the file, typically the head
of a prior export. The file proves continuity *from* the origin; it
cannot prove the origin's legitimacy — that is an out-of-band
attestation. Conforming verifiers accept anchored first records and MUST
report which agents are anchored.

## What verification proves

| Attack on the log | Caught by |
|---|---|
| Edit any field of any record | `record_hash` mismatch |
| Strip fields and re-hash | exact field-set check |
| Delete or reorder records | per-agent chain break |
| Fabricate a parent decision | lineage check (parent must exist earlier, same agent, be the immediate prior record) |
| Duplicate a decision id | uniqueness check |
| Report an outcome on another agent's decision | execution/decision agent binding |
| Forge an execution result | anchor mismatch |
| Two executions for one decision | one-execution-per-decision check |
| Runtime says BLOCK, action ran anyway | ENFORCEMENT DIVERGENCE |
| Rewrite or delete an execution event and re-hash it | with `--envelopes` + `--trusted-key`: every decision **and execution event** needs a valid envelope from a trusted key |
| Two readings of one line (duplicate JSON keys) | duplicate keys rejected |
| Hand over an empty or wrong file | an export with no records fails |
| Delete the newest records of a chain | with `--checkpoint`: the export must extend a checkpoint held where the operator cannot rewrite it |
| Rewrite records a checkpoint covers and re-sign everything with a forged Ed25519 key | with `--checkpoint` and `--trusted-pq-key-id`: the checkpoint's ML-DSA-65 half must verify under the pinned key ([SIGNING.md Rule 7](docs/SIGNING.md)); records after the newest checkpoint are Ed25519 only unless their own envelopes are hybrid; `--require-hybrid-records` requires that of every record |
| Rewrite or fork a log after a witness has seen it | with `--witness-key` and `--min-witnesses`: K pinned witnesses must have countersigned the checkpoint, and a witness countersigns only an append-only extension of the tree it holds ([CHECKPOINTS.md](docs/CHECKPOINTS.md)) |
| Hand over a file altered after export, or another export, as the one exported | with `--manifest` and `--trusted-key`: the file's SHA-256 and record count must match a manifest signed by a trusted key; with `--trusted-pq-key-id` its ML-DSA-65 half too ([EXPORT-MANIFEST.md](docs/EXPORT-MANIFEST.md)) |

`tools/verify_records.py` imports no producing runtime: chain checks use
only the Python standard library, and signature checks add PyNaCl.
Checking the post-quantum half of a hybrid checkpoint or manifest signature
(`--trusted-pq-key-id`, [SIGNING.md Rule 7](docs/SIGNING.md)) adds
`cryptography` with ML-DSA. That removes trust in the runtime's *code*,
not every assumption. What the verifier does **not** establish:

- **Who the keys belong to.** A valid signature proves the record was
  attested by the holder of a key you chose to trust. Whether that key
  belongs to the right party is an out-of-band decision.
- **Completeness at the tail, from the file alone.** Deleting the newest
  records of a chain (with their envelopes) is not detectable from the
  export by itself. Pass a checkpoint held where the operator cannot
  rewrite it with `--checkpoint`: an export that does not extend it fails.
  The checkpoint format is defined by the reference runtime until this
  specification describes it.
- **Legacy exports.** Files produced before execution events were signed
  can be checked with `--allow-unsigned-executions`; in that mode a
  rewritten execution event is detectable only by its hash, not its
  signature.

## Test vectors

`test-vectors/` pins four canonical files: `clean` (MUST pass),
`tampered_field`, `deleted_record`, `divergent` (MUST fail, each for
its stated reason). `clean` deliberately includes the unicode and float
cases that silently fork naive serializers. A conformant implementation
produces files the verifier passes, and cannot produce tampering these
checks miss.

`tools/verify_inclusion.py` proves one record is in a witnessed
`pv-checkpoint/2` log from that record, its inclusion proof and the
checkpoint bundle alone ([CHECKPOINTS.md](docs/CHECKPOINTS.md) section 5).

`test-vectors/hybrid/` covers hybrid post-quantum checkpoint signatures,
bound and parallel, with the verdict each case must get
([SIGNING.md 7.4](docs/SIGNING.md)):
`python3 tools/check_hybrid_vectors.py test-vectors/hybrid`.

## Precedence contract

`contracts/precedence-order.json` pins the order in which a conforming
runtime evaluates decision levels, and which levels may block versus
escalate. It is hash-pinned: the reference implementation's CI fails if
the code and the contract disagree in either direction.

## Signing

Ed25519 over `record_hash`, chain link inside the digest — see
[docs/SIGNING.md](docs/SIGNING.md) for the normative rules and the
attack class they close.

## Status

`drp/0.1.1`. The format was extracted after three of my own runtime
prototypes independently converged on hash-chained decision logs. The
reference implementation is **PrivateVault Agent DNA** (commercial;
access on request).

There are no third-party implementations yet. If you build one, the
test vectors are the conformance bar and I would like to hear about it —
particularly if you find a divergence the vectors do not catch.

## License

Code (verifier, generators): Apache-2.0.
Specification text and schemas: CC-BY-4.0.

---

Chandan Galani · [privatevault.ai](https://privatevault.ai) ·
[github.com/LOLA0786](https://github.com/LOLA0786)
