# hkdf-nv

HKDF is a key derivation function, specified in
[RFC 5869](https://www.rfc-editor.org/rfc/rfc5869). It turns one shared secret
into as many independent keys as a protocol asks for. This package brings it to
novo-lang, built on the HMAC in
[crypto-nv](https://novo-lang.org/packages/crypto-nv).

## What HKDF is

A protocol arrives at one shared secret and needs several keys out of it. The
secret is usually not suitable as a key on its own: the output of a
Diffie-Hellman exchange is a number in a group, not a uniformly random string of
bytes. Slicing it into pieces gives keys that are shorter than the secret and no
more uniform than it was.

RFC 5869 answers this in two steps, and this package keeps them apart the way
the specification does.

- **Extract** (RFC 5869 section 2.2) concentrates whatever entropy the *input
  keying material* has into one uniformly distributed *pseudorandom key* of
  exactly one hash length. The construction is a single HMAC:
  `PRK = HMAC-Hash(salt, IKM)`. The salt is the HMAC key and the input keying
  material is the HMAC message, which is the way round that surprises everyone
  once.
- **Expand** (RFC 5869 section 2.3) stretches that pseudorandom key into as many
  bytes of *output keying material* as the caller asks for. It computes
  `T(i) = HMAC-Hash(PRK, T(i-1) ‖ info ‖ i)` for `i` from 1 upward, with `T(0)`
  empty, and returns the first `L` bytes of `T(1) ‖ T(2) ‖ …`.

The `info` argument is what makes two derivations from the same pseudorandom key
independent. A protocol names each key it derives — "handshake key",
"application iv", a version, a direction — and gets unrelated bytes for each. An
empty `info` is legal and derives one key per pseudorandom key.

The salt is not secret. It is a public, preferably random value that stops two
protocols with the same input keying material from arriving at the same
pseudorandom key. A constant salt is weaker than a random one and stronger than
none.

## Install

```
novo pkg add hkdf-nv
```

## Example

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

Build and test with:

```
novo pkg build               # type- and effect-check the package
novo test tests --isolate    # RFC 5869 Appendix A
```

The tests are RFC 5869 Appendix A and a second implementation of the same
RFC.

## What the package contains

One module.

| Module | Contents |
| --- | --- |
| `hkdf` | The whole surface: `extract`, `expand` and `derive`; the hash selector `HkdfHash`; the two length queries `hash_len` and `max_output_len`; the constant `HKDF_MAX_BLOCKS`; and the error type `HkdfError`. |

`extract`, `expand` and `derive` take a `var` output buffer from the caller and write into it, so a
program that derives a thousand keys needs one buffer rather than a thousand.
No function reads a clock, draws randomness or performs input or output.

## How to choose an entry point

**Most programs call `derive`.** It performs extract and then expand in one
call, with a scratch pseudorandom key of its own. That is what a protocol with
one Diffie-Hellman output and one key to derive needs.

**Call `expand` on its own when the input is already a uniformly random key** of
at least one hash length: another HKDF output, or a key drawn straight from a
cryptographically secure random number generator. RFC 5869 section 3.3 says to
skip extract in that case, which is why `expand` is public rather than an
internal half of `derive`.

**Call `extract` on its own when one pseudorandom key feeds many expansions.**
Extract once, then call `expand` repeatedly with different `info` strings.

## Choosing a hash

HKDF is parameterised over a hash function. Here the hash is a value of the enum
`HkdfHash`, so a caller whose choice arrives at run time — out of a JOSE `alg`
header, a TLS cipher suite, a protocol version field — passes it on rather than
branching.

```novo
pub enum HkdfHash
    HkdfSha256
    HkdfSha512
    HkdfSha384
    HkdfSha1
```

| Variant | Pseudorandom key | Longest output |
| --- | --- | --- |
| `HkdfSha256` | 32 bytes | 8160 bytes |
| `HkdfSha512` | 64 bytes | 16320 bytes |
| `HkdfSha384` | 48 bytes | 12240 bytes |
| `HkdfSha1` | 20 bytes | 5100 bytes |

`HkdfSha256` is the one to pick when nothing else decides. `HkdfSha512` is
faster than SHA-256 on a 64-bit host and is the natural choice when the secret
being extracted is itself long. `HkdfSha384` is the hash of TLS 1.3's TLS_AES_256_GCM_SHA384 suite. `HkdfSha1` is here because RFC 5869's own test
vectors use it and because deployed protocols specify it, among them IKEv2 and
some EAP methods. SHA-1's collision breaks do not carry over to HMAC, but
nothing new should choose it.

There is no MD5 variant. crypto-nv publishes `hmac_md5` for a caller with an old
peer to interoperate with.

## The rules a user needs

1. **`extract` needs an output buffer of exactly one hash length.** A
   pseudorandom key has one legal size. Any other length is
   `HkdfPrkBufferWrong(got, want)`. RFC 5869 section 2.2.
2. **An empty salt is a legal salt and means the default.** RFC 5869 section 2.2
   says a salt that is not provided is `HashLen` zero bytes, and a zero-length
   `Bytes` here *is* that case. There is no separate spelling for an absent
   salt, because the specification gives the two the same meaning. Test case 7
   of Appendix A is the vector that pins this.
3. **Expand produces at most 255 blocks.** The counter appended to each round is
   one byte, so the longest output is 255 × HashLen. The numbers are in the
   table above. Asking for more is `HkdfOutputTooLong(want, most)` and never a
   short buffer. A caller who asked for 16 KiB and silently received 8 KiB would
   derive its last keys from zeros. RFC 5869 section 2.3.
4. **`expand` needs a pseudorandom key of at least one hash length.** A shorter
   one is `HkdfPrkTooShort(got, want)`. RFC 5869 section 2.3 requires that much,
   and a shorter key is a caller who has sliced something rather than extracted
   it.
5. **A zero-length output buffer is refused** with `HkdfNoOutputWanted`. Zero
   bytes of key material is not a key, and answering with an empty buffer would
   let a length computed from a protocol field turn a derivation into a no-op
   without anyone noticing.
6. **`derive` cannot return `HkdfPrkBufferWrong` or `HkdfPrkTooShort`.** The
   pseudorandom key it expands from is one it produced itself. Every other
   refusal above it can make.

Each refusal is about the arguments. HKDF cannot fail once its inputs are the
right shape.

## What is not included

- **An MD5 hash option.** See "Choosing a hash".
- **A build for a microcontroller with no heap allocator.** The buffers here are
  `Bytes`, because crypto-nv's HMAC takes and returns `Bytes`, and `Bytes` is a
  heap object. crypto-nv's `hashing` module, where `hmac_sha256` lives, is for
  the same reason the host half of that package's split. What a firmware author
  needs is an HMAC over crypto-nv's heap-free compression functions with an HKDF
  over fixed-size byte arrays above it. That is a separate package, not a flag
  on this one.

## Related packages

- [crypto-nv](https://novo-lang.org/packages/crypto-nv) supplies the HMAC this
  package is defined over, and is its only dependency. A caller who wants HMAC
  itself, or a hash on its own, uses crypto-nv directly. RFC 5869 section 2
  defines the whole of HKDF in terms of HMAC-Hash and nothing besides.

## Test vectors

RFC 5869 is the reference. Rust's `hkdf` crate and Python's
`cryptography.hazmat.primitives.kdf.hkdf` are the second and third checks. The
construction is four lines of pseudocode in section 2. The work is in the block
chaining and the two length rules, which is what the tests are about.

`tests/hkdf_vectors_tests.nv` carries RFC 5869 Appendix A cases A.1, A.2, A.3,
A.4 and A.7. Every expected value was recomputed with Python's `hashlib` and
`hmac` before it was written down, so the file is evidence about this
implementation rather than about whoever transcribed the specification.

A key derivation function is right or it is silently wrong. Two implementations
that disagree produce keys that do not match, and nothing about the shape of the
output says which one is at fault.

Case A.7 is the vector with no salt, and it is what pins the answer to the one
question RFC 5869 leaves to an API: an empty `Bytes` salt is the absent salt.

Appendix A publishes no SHA-512 vectors. `tests/hkdf_sha512_tests.nv` carries
SHA-512 values computed by writing section 2 out directly over Python's `hmac`,
and the tails of the longest output of SHA-256 and SHA-512, 255 blocks each.
`tests/hkdf_sha384_tests.nv` does the same for SHA-384.

`tests/hkdf_limits_tests.nv` carries the four refusals, one test each.

## Licence

Apache-2.0. See `LICENSE`.
