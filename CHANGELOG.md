# Changelog

All notable changes to hkdf-nv are recorded here. The format is
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this
package follows [Semantic Versioning](https://semver.org/spec/v2.0.0.html)
with the pre-1.0 rule that a breaking change bumps the MINOR number.

## 0.1.1 — 2026-11-01

### Added

- `HkdfSha384`: HMAC-SHA-384, a 48-byte pseudorandom key, up to 12240 bytes of
  output. Needs crypto-nv 0.1.8 (`# TEMP path` in the manifest until it is published).

This release requires novo 0.23.0 or later.

## 0.1.0 — 2026-11-01

HKDF, with a body for every function.

### Changed

- **Breaking.** The `out` parameter of `extract`, `expand` and `derive` is
  `var out: Bytes`. A `Bytes` is written only through a `var` name, so the
  buffer a caller hands in could not be filled under the earlier signature.
  A call that passes a fresh `bytes.zeros(n)` or a `var` buffer is unchanged.
- `stability` is `experimental`.

### Added

- Bodies for `hash_len`, `max_output_len`, `extract`, `expand`, `derive` and
  `HkdfError.message`, over crypto-nv's `hmac_sha256`, `hmac_sha512` and
  `hmac_sha1`.
- `tests/hkdf_sha512_tests.nv`: SHA-512 values, the longest output of SHA-256
  and SHA-512, the refusals through `derive`, and the words of each refusal.
- `tests/coverage.sh`: merged line coverage over `src/`.

## 0.0.2 — 2026-09-12

### Changed — The README is rewritten in plain technical-writer prose; no signature changed.

## 0.0.1 — 2026-09-10

The **interface**: every signature and every effect row, and no bodies.
`stability = "draft"`, and the release is recorded `implemented = false`.

### Added

- `hkdf` — RFC 5869's two halves kept apart, `extract` and `expand`,
  with `derive` as the one-shot over both. Expand is public in its own
  right because a caller whose input is already a uniformly random key
  of full length should skip extract, which is § 3.3's own advice.
- `HkdfHash` — the hash as a **value**, so a caller whose choice
  arrives at run time in a protocol field passes it on rather than
  branching. SHA-256, SHA-512 and SHA-1; no MD5 variant, and the
  reasoning is in the README.
- `HkdfError` — four refusals, all of them about the arguments. The
  255-block ceiling of § 2.3 is `HkdfOutputTooLong(want, most)` rather
  than a truncated buffer, and a zero-length request is refused rather
  than answered with nothing.
- `tests/hkdf_vectors_tests.nv` — RFC 5869 Appendix A cases A.1, A.2,
  A.3, A.4 and A.7, every expected value recomputed before it was
  written down. A.7 is the vector with no salt, and it pins this
  interface's answer that an empty salt **is** the absent salt.
- `tests/hkdf_limits_tests.nv` — the four refusals, one test each.

### Known

- **No `@tier(embedded)` claim and no embedded probe.** The buffers
  here are `Bytes` because crypto-nv's HMAC takes and returns `Bytes`,
  and `Bytes` is not on the embedded surface — crypto-nv's own
  `hashing` module is the host half of its split for that reason. A
  device claim here would be a claim about a dependency that does not
  make it. The firmware shape is an HMAC over crypto-nv's
  `@tier(embedded)` compression cores with a `[u8]` HKDF above it, and
  that is a second interface rather than a flag on this one.
- RFC 5869 publishes no SHA-512 vectors, so `HkdfSha512` is covered by
  the shape tests only until the implementation lane cross-checks it
  against a second implementation.
