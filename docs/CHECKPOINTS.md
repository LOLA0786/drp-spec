# Checkpoints, Merkle proofs and witnesses

A record export proves the records in it were not edited. It cannot prove
that nothing is missing from the end of a chain, that no whole agent was
dropped, or that the operator did not rewrite the log and re-sign it. A
checkpoint closes the first gaps; witnesses and Merkle proofs close the
rest. The reference implementation is privatevault-agent-dna
(`agent_dna/checkpoint.py`, `agent_dna/merkle.py`, `agent_dna/witness.py`);
`tools/verify_records.py` and `tools/verify_inclusion.py` here are
byte-identical copies of its verifiers.

## 1. The checkpoint, version 1 (`pv-checkpoint/1`)

    {
      "spec": "pv-checkpoint/1",
      "checkpoint_id": "<string>",
      "created_at": <seconds since the epoch>,
      "record_count": <n>,
      "decision_count": <count>,
      "execution_count": <count>,
      "log_head": "<64 hex>",
      "agents": {"<agent_id>": {"decisions": <count>, "head": "<record_hash>"}},
      "checkpoint_hash": "<64 hex>",
      "signature": <Rule 3 envelope, Rule 7 hybrid envelope, or null>
    }

`log_head` accumulates every record hash of the export in file order:

    log_head_0 = sha256("pv-log/1")                         (hex)
    log_head_i = sha256(log_head_{i-1} || record_hash_i)    (hex strings concatenated)

`checkpoint_hash` is `sha256("pv-checkpoint/1:" || C)` where `C` is the
canonical JSON of every field except `checkpoint_hash` and `signature`,
canonical exactly as for a `record_hash` (sorted keys, `","` and `":"`
separators, non-ASCII escaped). The signature signs that hash
(Rule 1, or Rule 7 for a hybrid signature). A verifier given a checkpoint
MUST require the export to extend it: the first `record_count` records
reproduce `log_head`, the counts and every agent's head.

## 2. The checkpoint, version 2 (`pv-checkpoint/2`)

Every version 1 field, with `"spec": "pv-checkpoint/2"`, and two more:

    "origin":    "<the log's name>",
    "root_hash": "<64 hex: the Merkle root of the record hashes>"

`checkpoint_hash` is tagged `pv-checkpoint/2:` instead. A verifier MUST
apply every version 1 check and MUST require the first `record_count`
records to reproduce `root_hash` as well.

## 3. The Merkle tree

RFC 9162 section 2.1, over the record hashes in export order, each leaf
taken from the 32 raw bytes of a `record_hash`:

    leaf(h)     = sha256(0x00 || h)
    node(l, r)  = sha256(0x01 || l || r)
    MTH({})     = sha256("")
    MTH({d0})   = leaf(d0)
    MTH(D[n])   = node(MTH(D[0:k]), MTH(D[k:n]))   k = largest power of two < n

An inclusion proof (RFC 9162 2.1.3) is

    {"record_hash": "<hex>", "leaf_index": i, "tree_size": n,
     "proof": ["<64 hex>", ...], "root_hash": "<64 hex>"}

and a consistency proof (2.1.4) is

    {"first": m, "second": n, "proof": ["<64 hex>", ...],
     "first_root": "<64 hex>", "second_root": "<64 hex>"}

Both are verified exactly as RFC 9162 2.1.3.2 and 2.1.4.2 describe. A
consistency proof between equal sizes is empty and the roots must match; a
proof from size 0 is empty and the first root is `MTH({})`.

## 4. Witness countersignatures (`pv-witness-cosignature/1`)

A witness pins a log's Ed25519 key and optionally its ML-DSA key id, holds
the newest tree it has countersigned for that `origin`, and countersigns a
new version 2 checkpoint only if:

1. its signature verifies under the pinned keys (Rule 7, both halves when
   an ML-DSA key id is pinned);
2. its size is not smaller than the tree held;
3. at an equal size, its root equals the one held;
4. at a larger size, a consistency proof shows the tree held is a prefix of
   the new one.

The countersignature:

    {
      "spec": "pv-witness-cosignature/1",
      "witness": "<the witness's name>",
      "origin": "<checkpoint origin>",
      "tree_size": <checkpoint record_count>,
      "root_hash": "<checkpoint root_hash>",
      "checkpoint_hash": "<checkpoint checkpoint_hash>",
      "witnessed_at": <seconds since the epoch>,
      "cosignature_hash": "<64 hex>",
      "signature": <Rule 3 envelope or Rule 7 hybrid envelope by the witness's keys>
    }

`cosignature_hash` is `sha256("pv-witness-cosignature/1:" || C)` over every
field except `cosignature_hash` and `signature`, canonical as in section 1.

A publisher keeps the checkpoint and its countersignatures together as a
bundle, exactly `{"checkpoint": {...}, "cosignatures": [...]}`. A verifier
given pinned witness keys and a minimum `K` MUST count, per distinct pinned
witness, a countersignature whose origin, size, root and checkpoint hash
are the checkpoint's, whose hash recomputes, and whose signature verifies
under that witness's pinned keys; it MUST fail with fewer than `K`.
Countersignatures from witnesses nobody pinned count for nothing.

## 5. One decision, without the log

`tools/verify_inclusion.py` checks a single record against a bundle: the
record's hash recomputes from its contents; the checkpoint's hash recomputes
and its signature verifies under the pinned keys; `K` pinned witnesses
countersigned it; the proof's `tree_size` is the checkpoint's
`record_count`; and the inclusion proof places `leaf(record_hash)` at its
index under `root_hash`.

## What these do not establish

- A witness is as independent as whoever runs it, and trusts the first tree
  it sees for a log.
- Witnesses do not compare notes. Two shown different histories each stay
  consistent with what they saw; a verifier requiring both on one checkpoint
  is what catches the split.
- Records after the newest witnessed checkpoint have only their own
  envelopes behind them.
