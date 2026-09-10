# hkdf-nv

**Status: NOT IMPLEMENTED — interface only.**

Every public function below is published with its signature and its
effect row, and every body is `todo()`.  Installing this package works;
calling it panics with `not implemented`.

## What this is

HKDF — the extract-and-expand key derivation function of RFC 5869 —
over [crypto-nv](https://github.com/novolang/crypto-nv)'s HMAC.

A protocol arrives at one shared secret and needs several keys out of
it.  Slicing the secret into pieces is wrong twice over: the pieces are
shorter than the secret, and a secret from a key exchange is not
uniformly distributed to begin with.  HKDF is the two answers, and this
package keeps them apart the way the RFC does:

- **extract** concentrates whatever entropy the input keying material
  has into one uniformly distributed pseudorandom key of exactly one
  hash length;
- **expand** stretches that key into as many bytes as asked for,
  separated by an `info` string so two uses of the same secret produce
  unrelated keys.

Keeping them apart is not tidiness.  A caller whose input is *already*
a uniformly random key of full length — a second derivation from an
earlier HKDF output, or a key straight from a CSPRNG — skips extract
and calls `expand` directly, which is what RFC 5869 § 3.3 says to do
and what a one-shot-only API would have hidden.

## Adding it, and checking it

```bash
novo pkg add hkdf-nv         # into your novo.toml
novo pkg build               # type- and effect-check the package
novo test tests --isolate    # RFC 5869 Appendix A, red until the bodies land
```

`novo test` is red today and that is the point of the release: every
assertion below the constants fails with `not implemented:
hkdf-nv.hkdf.<fn>`, which is what an interface package looks like from
the outside.  They turn green one at a time as bodies land.

## The one example that will work

```novo
use std.bytes
use hkdf

// One Diffie-Hellman output, two independent keys.  The `info` string
// is the whole of what makes them independent, so it names the key.
fn session_keys(shared: Bytes, transcript: Bytes) -> ?(Bytes, Bytes)
    match hkdf.extract(HkdfSha256, transcript, shared, bytes.zeros(32))
        Err(_)  => None
        Ok(prk) =>
            match hkdf.expand(HkdfSha256, prk, bytes.from_str("client write"), bytes.zeros(32))
                Err(_) => None
                Ok(c)  =>
                    match hkdf.expand(HkdfSha256, prk, bytes.from_str("server write"), bytes.zeros(32))
                        Err(_) => None
                        Ok(s)  => Some((c, s))
```

## The layer, and why

`core`.  Every function is arithmetic over bytes the caller already
holds: nothing is read, nothing is written, no clock is consulted, and
**no randomness is drawn** — HKDF's salt is a public value and its
input keying material arrives as an argument.  The whole surface is
`[]`, and the only dependency is crypto-nv, which is `core` too.

**There is no `tests/embedded_probe.nv` in this package, and that is a
statement rather than an omission.**  The buffers here are `Bytes`,
because crypto-nv's HMAC takes and returns `Bytes`; `Bytes` is not on
the embedded surface (`bytes.len`, `bytes.byte_at` and `bytes.zeros`
are all refused at `@tier(embedded)` — only the four raw-memory
primitives are admitted), and crypto-nv's own `hashing` module, where
`hmac_sha256` lives, is the host half of its split for exactly that
reason.  A device claim here would be a claim about a dependency that
does not make it.  What a firmware author needs instead is an HMAC over
crypto-nv's `@tier(embedded)` compression cores and a `[u8]`-shaped
HKDF above it; that is a second interface, and naming it here is more
honest than a probe that could not build.

## The load-bearing interface

`HkdfHash`, and the fact that it is an enum.

```novo
pub enum HkdfHash
    HkdfSha256
    HkdfSha512
    HkdfSha1
```

HKDF is parameterised over a hash, and how a caller chooses is the one
decision that shapes everything else here.  Three forms were available:

- **One function per hash** — `extract_sha256`, `expand_sha256`,
  `derive_sha256`, and the same three again for every hash.  Nine
  functions to say one thing, and a caller whose hash arrives at run
  time as a protocol field cannot use any of them without a `match`
  that rebuilds this enum by hand.
- **A bound trait.**  SPEC § 3.6's bound grammar is
  `TYPE_IDENT [ '[' ident ']' ]` — the bracket carries an *effect*
  argument, never a type — so a trait generic over the digest cannot be
  spelled at all, and an unparameterised one would have to return an
  owned digest from every impl, giving up crypto-nv's caller-supplied
  output buffer along with it.
- **A named enum**, which is what this is.  Three functions, and the
  hash is a value: read it out of a JOSE `alg` header, a TLS cipher
  suite or a protocol version and pass it on.

MD5 is not a variant.  crypto-nv publishes `hmac_md5` and HMAC-MD5 has
no known break; the refusal is that a key derivation function is chosen
once and lived with for years, and no protocol being written today
should be handed an MD5 option by a package whose job is to make the
safe path the short one.  A caller with an old peer to interoperate
with has crypto-nv's HMAC directly.

The second load-bearing decision is smaller and shows up in every
signature: **the ceiling is a refusal.**  Expand chains at most 255
HMAC blocks, because the counter appended to each round is one byte, so
the longest output is 255 × HashLen.  Asking for more is
`HkdfOutputTooLong(want, most)` and never a short buffer — a caller who
asked for 16 KiB and silently received 8 KiB would derive its last keys
from zeros.

## The reference implementation

RFC 5869 itself, with Rust's `hkdf` crate and Python's
`cryptography.hazmat.primitives.kdf.hkdf` as the second and third
opinions.  The construction is four lines of pseudocode in § 2; what
takes the work is the block chaining and the two length rules, which is
what the tests are about.

**The test vectors are RFC 5869 Appendix A**, and they are in
`tests/hkdf_vectors_tests.nv` now rather than later — cases A.1, A.2,
A.3, A.4 and A.7.  A key derivation function is right or it is silently
wrong: two implementations that disagree produce keys that do not
match, and nothing about the shape of the output says which one is at
fault.  Every expected value was recomputed from `hashlib` and `hmac`
before it was written down, so the file is evidence about this
implementation rather than about whoever transcribed the RFC.

A.7 earns its place twice over: it is the vector with *no salt*, and it
is what pins this interface's answer to the one question RFC 5869
leaves an API to decide — an empty `Bytes` salt **is** the absent salt,
because § 2.2 gives the two the same meaning and a second spelling
would be a way to get them wrong.

Appendix A publishes no SHA-512 vectors, so `HkdfSha512` is covered by
the shape tests and by the same construction; the implementation lane
should add cross-checked vectors from a second implementation when it
lands the body.

## Status

| item | implemented |
| --- | --- |
| `hkdf.HKDF_MAX_BLOCKS` | yes — it is a constant |
| `hkdf.HkdfHash`, `hkdf.HkdfError` | declared |
| `hkdf.hash_len` | no |
| `hkdf.max_output_len` | no |
| `hkdf.extract` | no |
| `hkdf.expand` | no |
| `hkdf.derive` | no |
| `hkdf.HkdfError.message` | no |

## Licence

Apache-2.0.  See `LICENSE`.
