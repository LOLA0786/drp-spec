# Export manifests

An export can prove its records were not edited (record hashes, chains,
envelopes) and, against a checkpoint someone else holds, that none is
missing. It cannot prove that the file an auditor holds is the file the
operator handed over, when, or to whom. An export manifest does: a small
signed object, kept beside the export and never inside it, so the export
stays the byte-identical file every other check reads. The reference
implementation is privatevault-agent-dna (`agent_dna/export_manifest.py`;
`GET /v1/audit/export/signed` returns an export and its manifest as one zip,
`records.jsonl` and `manifest.json`). `tools/verify_records.py --manifest`
here is a byte-identical copy of its verifier (check 16, CUSTODY).

## 1. The manifest

    {
      "manifest_id": "export-<uuid>",
      "exported_file_hash": "<SHA-256 of the export file's exact bytes, 64 hex>",
      "exported_at": <seconds since the epoch, a JSON number>,
      "requested_by": "<who asked: an API key's name>" | null,
      "record_count": <records in the file: its non-blank lines>,
      "signature": <a signature envelope> | null
    }

A manifest has exactly these six fields. Its hash `H` is the SHA-256 of the
canonical JSON ([CANONICAL-JSON.md](CANONICAL-JSON.md), the serialization
record hashes use) of every field but `signature`, with no tag:

    H = SHA-256( canonical({"exported_at":…,"exported_file_hash":"…",
                            "manifest_id":"…","record_count":…,"requested_by":…}) )

`exported_at` is a float in the reference runtime, so its `repr` rule
(CANONICAL-JSON.md section 4) is part of `H`.

`signature` signs `H` as the Rule 3 envelope (Ed25519) or the Rule 7
envelope (Ed25519 + ML-DSA-65, [SIGNING.md](SIGNING.md)). Signers that hold
an ML-DSA key MUST produce a bound Rule 7 envelope: a manifest is kept to be
relied on years later, when a forged Ed25519 signature may cost nothing.

## 2. Verification

A conforming verifier, given an export file and its manifest:

1. MUST refuse a manifest with any other field set, a `manifest_id` that is
   not a non-empty string, an `exported_file_hash` that is not 64 lowercase
   hex, a `record_count` that is not a non-negative integer, an
   `exported_at` that is not a finite number, or a `requested_by` or
   `signature` of another type. Duplicate keys and non-finite numbers are
   refused as everywhere in DRP.
2. MUST require the SHA-256 of the file's exact bytes to equal
   `exported_file_hash`, and the file's records to number `record_count`.
3. Given trusted Ed25519 keys, MUST require `signature` to sign `H` with
   one of them, checked exactly as a checkpoint's signature is (SIGNING.md
   7.3): an unsigned manifest then fails; given pinned ML-DSA key ids, the
   signature MUST be hybrid with a pinned `pq_key_id` and both halves
   valid, so one re-signed with the Ed25519 key alone fails.
4. Without trusted keys, MUST report that the manifest's signature was not
   verified, or that the manifest is unsigned.

`tools/verify_records.py records.jsonl --manifest manifest.json
--trusted-key <Ed25519 key> --trusted-pq-key-id <ML-DSA key id>` does all
four. `--trusted-key` may come with `--manifest` alone; the output then says
origin was not verified, because custody is not origin.

## What a manifest does not establish

- **That the records are genuine.** It says who exported this file and
  when. An operator who rewrote its log before exporting can sign a
  manifest over the rewritten file. Origin needs the record envelopes
  (`--envelopes`), and completeness a checkpoint someone else holds
  (`--checkpoint`, [CHECKPOINTS.md](CHECKPOINTS.md)).
- **That the envelopes belong to this export.** The reference runtime's
  signed export carries the records alone; envelopes are fetched apart, and
  the verifier fails a pair that disagrees.
- **Who the keys belong to**, as for every signature in DRP.
