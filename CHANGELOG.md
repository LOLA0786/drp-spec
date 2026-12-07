## drp/0.1 — hybrid record envelopes (2026-12-07)

- **docs/SIGNING.md Rule 3 and 7.5**: a record envelope MAY be a bound
  hybrid Ed25519 + ML-DSA-65 envelope over the record's hash, so a record
  carries its post-quantum origin on its own, not only through a
  checkpoint that covers it. A parallel hybrid record envelope is refused.
- **tools/verify_records.py** check 10 verifies a bound hybrid record
  envelope whole, as it does a checkpoint's; `--trusted-pq-key-id` pins its
  ML-DSA key and may come with `--envelopes` alone, failing when no record
  envelope is hybrid and no checkpoint or manifest was given;
  `--require-hybrid-records` fails any record envelope signed Ed25519
  alone; the origin line reports how many were hybrid. Synced byte-for-byte
  from the reference runtime, which pins its SHA-256.

## drp/0.1 — export manifests described; hybrid evidence (2026-12-04)

- **docs/EXPORT-MANIFEST.md** (new): the export manifest, which shows that a
  file is the export the operator handed over, when and to whom: its six
  fields, its hash (canonical JSON of all but the signature), its signature
  (a bound Rule 7 envelope when the signer holds an ML-DSA key), what a
  verifier must check, and what it does not establish.
- **docs/SIGNING.md Rule 7** covers the other evidence it signs: witness
  countersignatures and export manifests.
- **tools/verify_records.py** check 16, CUSTODY: `--manifest` requires the
  file's SHA-256 and record count to match, and the manifest's signature to
  verify like a checkpoint's; `--trusted-key` may come with `--manifest`
  alone. JSON nested too deep to parse now fails as invalid in every input
  instead of crashing without a verdict. Synced byte-for-byte from the
  reference runtime, which pins its SHA-256.

## drp/0.1 — checkpoints, Merkle proofs and witnesses described (2026-12-03)

- **docs/CHECKPOINTS.md**: the checkpoint formats (`pv-checkpoint/1`, and
  `pv-checkpoint/2` with the log's `origin` and the RFC 9162 Merkle root of
  the record hashes), the log accumulator, inclusion and consistency
  proofs, witness countersignatures (`pv-witness-cosignature/1`), the
  publisher's bundle, and what a verifier must check of each.
- **tools/verify_records.py** checks the Merkle root and, with
  `--witness-key` and `--min-witnesses`, that K pinned witnesses
  countersigned each checkpoint.
- **tools/verify_inclusion.py** (new) proves one record is in a witnessed
  log from the record, its proof and the bundle, without the export.
- Both are byte-identical copies of the reference runtime's, which pins
  their SHA-256.

## drp/0.1 — hybrid signatures are bound; hybrid vectors (2026-12-03)

- **Bound hybrid envelopes** (docs/SIGNING.md 7.1): both halves sign one
  117-byte message, `"pv-hybrid-envelope/2" 0x00 || hash || Ed25519 key ||
  ML-DSA key id`, ML-DSA-65 with an empty context. A bound signature
  stripped of its ML-DSA half, or paired with another ML-DSA key, fails for
  every verifier, pinned or not. Envelopes carry
  `"binding": "pv-hybrid-envelope/2"`; envelopes without it (7.2) keep
  verifying under the earlier rule.
- **Vectors** (`test-vectors/hybrid/`, 7.4): a fixed export and a checkpoint
  for each case a verifier must accept or refuse, with the expected exit
  code and message, and `tools/check_hybrid_vectors.py` to run any verifier
  with the reference command line over them.
- `tools/verify_records.py` synced byte-for-byte from the reference runtime.
- The hybrid rule was added as a second "Rule 6"; it is Rule 7.

## drp/0.1 — verifier: checkpoints and hybrid post-quantum signatures (2026-12-03)

`tools/verify_records.py` is synced byte-for-byte from the reference
runtime again (privatevault-agent-dna pins its SHA-256). The previous copy
had fallen behind; this sync brings:

- **Completeness** (`--checkpoint <file>`, repeatable): the export must
  extend a signed `pv-checkpoint/1` log checkpoint, so records removed from
  the end of a chain, whole agents and execution events are detected.
- **Hybrid post-quantum checkpoint signatures** (`--trusted-pq-key-id`,
  repeatable; docs/SIGNING.md Rule 7, added as a second Rule 6): with a pinned ML-DSA-65 key id the
  checkpoint must carry an Ed25519+ML-DSA-65 signature and both halves must
  verify. Checking that half needs the `cryptography` package with ML-DSA;
  chain checks still run on the standard library alone.
- Numbers that overflow to infinity (`1e999`) are rejected like the
  NaN/Infinity literals, and a line that is JSON but not an object fails
  with a message.
- The output states whether origin and completeness were verified.

Chain-only mode (no flags) is unchanged for the committed vectors:
`clean` passes; `tampered_field`, `deleted_record`, `divergent` fail.

## drp/0.1 — verifier: signed execution events, trusted signatures (2026-10-16)

`tools/verify_records.py` is synced byte-for-byte from the reference
runtime (privatevault-agent-dna, tests pin its SHA-256). Changes:

- **Trusted signature mode** (`--envelopes <file> --trusted-key <hex>`,
  repeatable): every record needs exactly one valid Ed25519 envelope from a
  trusted key; keys embedded in envelopes are never trusted on their own.
  Supersedes the unmerged `hardening/trusted-signature-verifier` branch.
- **Execution events must be signed** in trusted mode. Without this, a
  BLOCK whose action ran anyway could be erased by rewriting the execution
  event's status and recomputing its hash. Legacy exports:
  `--allow-unsigned-executions`.
- **Duplicate JSON keys are rejected** (one signature must not cover two
  readings of a line).
- **An empty export fails.**
- Execution status `indeterminate` and optional `response_digest` are
  recognised.

Chain-only mode (no flags) is unchanged for the committed vectors:
`clean` passes; `tampered_field`, `deleted_record`, `divergent` fail.

## drp/0.1 — test-vector regeneration (2026-07-21)

The four canonical test vectors were regenerated and re-pinned. Cause:
a conformance test in the reference runtime invoked the vector
generator against the canonical directory on every run, silently
rewriting the vectors; one regenerated set had propagated before the
bug was found. The producing bug is fixed and regression-locked in
the reference runtime (generator writes to the canonical directory
only on deliberate invocation; committed vectors are SHA-256-pinned
by a test). The wire format, record semantics, and verifier are
UNCHANGED — only the concrete example records (UUIDs, timestamps,
derived hashes) differ. `test-vectors/SHA256SUMS` now pins the
canonical generation; implementations verifying against the old
vector bytes should refresh from this commit.

## drp/0.1 — verifier strict mode (2026-07-21)

`tools/verify_records.py` is upgraded from 6 to 9 check families,
synced from the reference runtime where these checks were developed
and test-hardened. New: exact per-kind field-set enforcement (unknown
AND missing fields fail — closes the strip-and-rehash attack, where a
record is reduced to a subset of fields and resealed into an
internally consistent but non-conformant file), file-wide
decision_id/event_id uniqueness, 64-lowercase-hex validation of all
hashes, the origin/anchor rule (first record per agent: 64 zeros =
genesis, anything else = reported external provenance anchor), full
lineage binding (parent_decision must be the immediate prior decision
of the same agent, matched by prev_hash, with exactly one "follows"
edge), enum validation of decision and execution status, execution
agent_id must match its decision, and strict JSON (NaN/Infinity
rejected, per docs/CANONICAL-JSON.md).

This is a tightening: files that passed the 6-check verifier may fail
strict mode if they carry extra/missing fields or malformed
references. drp/0.1 has no known external adopters, so the
tightening lands in-place rather than as a version bump; from the
next change onward, verifier semantics changes will version. The
four canonical vectors pass strict mode; SHA256SUMS unchanged.

Note: the superseded vector generation also violated
schemas/decision_record.schema.json — records omitted the required
`request_id` field, which the 6-check verifier could not detect
(it did not enforce field sets). The current pinned generation is
schema-conformant; the strict verifier's field-set check makes this
class of schema/vector disagreement impossible to reintroduce.
