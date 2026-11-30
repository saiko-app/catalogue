# Saiko 3 catalogue update, v1

Saiko 3 trusts GitHub over HTTPS for updates from this repository. Releases are unsigned. The manifest describes the expected database bytes and version.

## Location and files

Canonical root: `https://github.com/saiko-app/catalogue/releases/`.

Release tags use `catalogue-N`, where N is a positive canonical decimal UInt64 sequence, without leading zeroes. Keep published release assets immutable and never reuse a sequence. Corrections receive a higher sequence.

Required update assets:

- `manifest.json`: exact UTF-8 JSON bytes, at most 64 KiB.
- `catalogue.sqlite`: exact database bytes identified by the manifest, at most 64 MiB.

Additional attribution, licence, provenance and reproduction files accompany the release where applicable. The app update checks one database against the manifest. TripSit and other separately licensed datasets retain separate packaging.

## Manifest fields

| Field | Meaning |
| --- | --- |
| `format` | Exactly `saiko.catalogue.update.v1`. |
| `sequence` | UInt64 release counter, strictly greater than the client's persisted replay floor for a new candidate. |
| `catalogueVersion` | Nonempty string equal to the database `meta.version`. |
| `schema` | Supported catalogue database schema integer, currently 1. |
| `byteCount` | Positive integer equal to the exact database byte count and within the client's size ceiling. |
| `sha256` | Exactly 64 lowercase hexadecimal characters, SHA-256 of the complete database file. |

Illustration only; this is not a valid release, hash or allocated sequence:

```json
{"format":"saiko.catalogue.update.v1","sequence":1,"catalogueVersion":"EXAMPLE-ONLY","schema":1,"byteCount":123,"sha256":"0000000000000000000000000000000000000000000000000000000000000000"}
```

The manifest must contain exactly the six fields above, each once. Treat SHA-256 and byte count as integrity checks within the HTTPS trust boundary.

## Verification and activation

Fetch the manifest from the validated download location and check its fields. A new candidate must use the supported schema and a higher sequence and must match its declared byte count and whole-file hash. Check the database format/schema/version and recompute its row content hash as documented in the [database schema](catalogue-schema-v1.md).

Staging does not authorize activation. Activation must recheck the sequence floor, database content, catalogue eligibility and composed identity continuity inside the installation transaction. It must not open or rewrite a personal journal. Existing readers remain immutable snapshots; the app must publish refreshed readers and invalidate derived caches deliberately.

Selecting a retained previous version revalidates the stored bytes and composition while preserving the newest sequence floor and retained identity references. New downloads still require a higher sequence.

## Download contract

Resolve `latest/download/manifest.json` once to a validated same-repository tag, then fetch all required assets from that same tag. Require HTTPS, the exact repository/path and the GitHub asset host `release-assets.githubusercontent.com` after resolving the tag. Reject unrelated repositories, mixed tags and arbitrary wildcard hosts.

The bounded transport permits at most three redirects per resource, a shared 120-second attempt deadline, 15-second idle bounds and decoded chunks no larger than 64 KiB. No automatic retries, cookies, credentials, persistent cache, journal payload or app-specific identifiers. Every response must close on completion, refusal, failure or cancellation. These are requirements for the app adapter, not evidence that live traffic has been validated.

An unavailable endpoint leaves local reference data usable. Sequence numbers prevent accepting a downloaded candidate at or below the stored floor. Replay protection depends on retaining the local installation state. Scientific review and reuse rights are assessed separately.
