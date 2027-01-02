# Messaging Format: did:ma

**Version:** 1.1.0
**Status:** Recommendation

## Abstract

This document specifies the wire message format for the `did:ma` method.
Messages are signed CBOR structures carrying typed, optionally encrypted
payloads between DID-identified actors.

## Conformance

The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT",
"SHOULD", "SHOULD NOT", "RECOMMENDED", "MAY", and "OPTIONAL" in this
document are to be interpreted as described in
[RFC 2119](https://www.rfc-editor.org/rfc/rfc2119).

A conformant implementation is one that implements all MUST and MUST NOT
requirements defined in this specification.

## 1. Message Structure

### 1.1 Fields

| Field | Key | Type | Req | Description |
|---|---|---|---|---|
| Identifier | `id` | string | Yes | Unique message ID (nanoid: `[A-Za-z0-9_-]`). |
| Protocol | `protocol` | string | Yes | Always `"/ma/1.1.0"`. |
| Type | `type` | string | Yes | Message category. See §2. |
| Sender | `from` | string | Yes | DID or DID-URL of the sender. |
| Recipient | `to` | string | Yes | DID-URL of the recipient, or the empty string for `application/vnd.ma.broadcast`. |
| Created at | `createdAt` | integer | Yes | Unix epoch seconds (UTC). |
| Expiry | `exp` | integer | Yes | Expiry as Unix epoch seconds. MUST be greater than zero and MUST NOT exceed the receiver's maximum (`now + 86 400`, see §5). Senders that do not choose an explicit expiry MUST set `now + 3600`. |
| Content type | `contentType` | string | Yes | MIME type of the decoded payload (e.g. `text/plain`). |
| Reply to | `replyTo` | string | No | `id` of the message being replied to. Absence means this is not a reply. |
| Content | `content` | bytes | Yes | Multicodec-prefixed payload. First bytes are a varint codec identifier; `0x00` (identity) means the payload follows verbatim. |
| Signature | `signature` | bytes | Yes | Raw 3309-byte ML-DSA-65 signature over `ma:msg` followed by the canonical unsigned headers (§3). |

Receivers MUST reject messages with an unrecognised `protocol` value.

`to` and `exp` are always serialised. A message that omits `to` is malformed
and MUST be rejected. A message whose `exp` is absent or zero MUST be
rejected: there is no never-expiring message.

For point-to-point messages `to` MUST be a valid `did:ma` DID-URL as defined by
the `did:ma` method specification; for `application/vnd.ma.broadcast` it MUST be
the empty string. Both a bare DID (`did:ma:<id>`) and a DID URL
with a fragment (`did:ma:<id>#<fragment>`) are valid recipient addresses. Bare
fragments (`#room`, `room`) are not DID URLs and MUST be rejected. A runtime MAY
internally recognise that a recipient DID-URL uses its own base DID and dispatch
it locally without opening an outbound transport connection; that optimisation
is a routing decision inside the runtime and MUST NOT change actor-visible
`from` or `to` fields.

`contentType` describes the semantic type of the **decoded** payload.
It MUST NOT be replaced by a codec label.

### 1.2 Headers

`Headers` is the signed subset of a message. It contains all message fields
except `content`, which is replaced by its BLAKE3 hash.

| Field | Key | Type | Description |
|---|---|---|---|
| Identifier | `id` | string | As in message. |
| Protocol | `protocol` | string | As in message. |
| Type | `type` | string | As in message. |
| Sender | `from` | string | As in message. |
| Recipient | `to` | string | As in message. |
| Created at | `createdAt` | integer | As in message. |
| Expiry | `exp` | integer | As in message. |
| Content type | `contentType` | string | As in message. |
| Reply to | `replyTo` | string | As in message. |
| Content hash | `contentHash` | bytes (32) | BLAKE3 hash of `content`. |
| Signature | `signature` | bytes | Raw 3309-byte ML-DSA-65 signature; empty in unsigned headers. |

### 1.3 Correlation

Every message carries a unique `id`. A reply MUST set `replyTo` to the
originating message `id`. No additional correlation identifier is defined.

## 2. Message Types

The `type` field determines routing and delivery semantics.

### 2.1 Base Types

| Type | Encryption | Description |
|---|---|---|
| `application/vnd.ma.message` | Required | Generic point-to-point envelope. Delivered via `/ma/inbox/0.0.1`. |
| `application/vnd.ma.broadcast` | Forbidden | Signed broadcast without a specific recipient. Delivered via `/ma/inbox/0.0.1`. |

Rules:

1. `application/vnd.ma.message` MUST be transmitted as an encrypted envelope (§4). Receivers MUST reject unencrypted instances.
1. `application/vnd.ma.broadcast` MUST NOT be encrypted. Receivers MUST reject encrypted instances. `to` MUST be present and MUST be the empty string `""`; a broadcast with a non-empty `to` MUST be rejected.
1. Senders MUST use the most specific applicable type. `application/vnd.ma.message` is the fallback of last resort.

### 2.2 Extension Types

Extension services define additional `application/vnd.ma.*` types in separate
documents. All protocol-owned message types use the `application/vnd.ma.*`
media type tree. These media types are not registered with IANA; they occupy
the vendor tree namespace and are defined by this specification and its
companion documents.

| Type | Service | Specification |
|---|---|---|
| `application/vnd.ma.chat` | `/ma/inbox/0.0.1` | [ma-chat-messages-v1.md](core/ma-chat-messages-v1.md) |
| `application/vnd.ma.emote` | `/ma/inbox/0.0.1` | [ma-emote-messages-v1.md](core/ma-emote-messages-v1.md) |
| `application/vnd.ma.identity.publish.request` | `/ma/ipfs/0.0.1` | [ma-ipfs-service-v1.md](core/ma-ipfs-service-v1.md) |
| `application/vnd.ma.ipfs.request` | `/ma/ipfs/0.0.1` | [ma-ipfs-service-v1.md](core/ma-ipfs-service-v1.md) |
| `application/vnd.ma.crud.request` | `/ma/crud/0.0.1` | [crud-service-v1.md](runtime/crud-service-v1.md) |
| `application/vnd.ma.crud.reply` | `/ma/crud/0.0.1` | [crud-service-v1.md](runtime/crud-service-v1.md) |

Profile-specific types MAY be defined outside this specification.
Their semantics are non-normative for the base format.

### 2.3 Standard Content-Type Values

`contentType` is distinct from the `type` routing field. The following values
are defined across 間 protocols:

| `contentType` | Used by | Decoded payload |
|---|---|---|
| `application/cbor` | Any | Arbitrary CBOR value. |
| `text/plain` | Inbox, chat, emote | UTF-8 text. |
| `application/vnd.ma.term` | Inbox, CRUD | CBOR term — either a bare atom (e.g. `:ok`, `:pong`) or a tuple (CBOR array whose first element is a dispatchable atom, e.g. `[:ok, data]`, `[:error, reason]`). See §2.4 and the CRUD service spec for the defined atoms. |
| `application/vnd.ma.term+cbor` | CRUD, runtime | Raw CBOR payload that is not a term — for example a serialised node record or a list of names. |
| `application/vnd.ma.term+yaml` | CRUD, runtime | A single CBOR text string containing a UTF-8 YAML document, used for inline configuration values. |
| `application/vnd.ipld.dag-cbor` | Documents, entity nodes | IPLD DAG-CBOR. |

`contentType` carries semantic meaning; it MUST NOT be substituted with a
codec label. Receivers MUST use `contentType` to interpret the decoded payload.

The multicodec prefix in `content` is derived from `contentType`:

| `contentType` | Multicodec prefix in `content` |
|---|---|
| `application/vnd.ipld.dag-cbor` | `dag-cbor` (`0x71`) |
| `application/cbor`, `application/vnd.ma.term` | `cbor` (`0x51`) |
| any other value, including `text/plain` | `identity` (`0x00`) |

Receivers MUST strip the varint prefix before interpreting the payload.

### 2.4 Term Format (`application/vnd.ma.term`)

A term is either an **atom** or a **tuple**:

- **Atom** — a CBOR text string beginning with `:` followed by one or more
  printable UTF-8 code points, excluding whitespace (U+0009, U+000A, U+000D,
  U+0020) and control characters (U+0000–U+001F, U+007F, U+0080–U+009F).
  Examples: `:ping`, `:ok`.
- **Tuple** — a CBOR array (major type 4) whose first element is an atom and
  whose remaining elements are positional arguments of any CBOR value.
  Example: `[":emote", "wiggles its tail."]`.

Reply conventions for actor messages delivered via `/ma/inbox/0.0.1`:

| Term | Meaning |
| --- | --- |
| `:ok` | Success, no return value |
| `[":ok", <value>]` | Success with return value |
| `[":error", <reason>]` | Failure; `<reason>` SHOULD be an atom or text string |
| `:pong` | Liveness reply to `:ping` |

## 3. Signing

Messages are signed with the sender's ML-DSA-65 assertion method key
(see [did:ma DID Document Format](did-ma-spec-v1.1.md) §2.3.3).

### 3.1 Signing

1. Copy all message fields into a `Headers` structure.
1. Set `contentHash` to the BLAKE3 hash of `content`.
1. Set `signature` to an empty byte array.
1. Serialize `Headers` to CBOR in deterministic encoding (§6).
1. Prepend the ASCII label `ma:msg` to the serialised unsigned header bytes.
1. Sign the labelled bytes with the sender's ML-DSA-65 private key.
1. Set `signature` on both `Headers` and `Message` to the raw 3309-byte signature.

The label `ma:msg` separates message signatures from DID document proofs,
which use `ma:doc` (§2.4 of [did-ma-spec-v1.1.md](did-ma-spec-v1.1.md)).

### 3.2 Verification

1. Resolve the sender's DID document from `from`. Its `id` MUST equal the base
   DID of `from` (the DID with any fragment stripped); otherwise the message
   MUST be rejected.
1. Extract the assertion method public key.
1. Copy the message headers, clear `signature`, and set `contentHash` to the
   BLAKE3 hash of `content`.
1. Serialize the unsigned headers to CBOR in deterministic encoding (§6).
1. Prepend the ASCII label `ma:msg` to the serialised unsigned header bytes.
1. Verify the raw 3309-byte ML-DSA-65 signature against the labelled bytes
   and the public key.

Step 3 recomputes `contentHash` from the received `content`, so the signature
binds the content through that hash. A receiver MAY additionally reject a
message whose received `Headers.contentHash` disagrees with the recomputed
value.

Verification is independent of the clock: freshness, expiry bounds and replay
are separate receiver checks (§5).

## 4. Encryption

Message types that require encryption MUST be enclosed in an `Envelope`
before transmission. The envelope provides end-to-end confidentiality for
both headers and content.

### 4.1 Envelope Fields

| Field | Key | Type | Description |
|---|---|---|---|
| ML-KEM ciphertext | `mlKemCiphertext` | bytes (1088) | ML-KEM-768 encapsulated key (ciphertext). |
| Encrypted content | `encryptedContent` | bytes | 24-byte nonce followed by XChaCha20-Poly1305 ciphertext of `content`. |
| Encrypted headers | `encryptedHeaders` | bytes | 24-byte nonce followed by XChaCha20-Poly1305 ciphertext of the serialised `Headers`. |

### 4.2 Encryption

1. Perform ML-KEM-768 encapsulation with the recipient's `keyAgreement` public key → `(mlKemCiphertext, sharedSecret)`, where the shared secret is 32 bytes.
1. Derive two 32-byte symmetric keys with the BLAKE3 key derivation function
   (`derive_key`) over the shared secret:
   - Content key: context `"/ma/1.1.0"`
   - Headers key: context `"ma"`
1. For each of `content` and serialised `Headers`: generate a random 24-byte nonce, encrypt with XChaCha20-Poly1305, store as `nonce || ciphertext`.
1. Serialize the envelope to CBOR.

Context labels are version-bound. Changing them in a future protocol version
will break decryption of messages encrypted under prior labels. This is
intentional.

### 4.2.1 Local routing exception

The transport layer MAY deliver a message directly through an internal entity
queue without enclosing it in an `Envelope` when the sender and recipient are
served by the same runtime and no part of the delivery crosses a registered
transport boundary. This is a transport-local decision: a sending entity MUST
NOT choose or infer whether encryption is applied.

The exception exists because the runtime would otherwise encrypt to itself and
decrypt again in the same process. It MAY also be used for a fragment-addressed
entity that has its own key material. A delivery that crosses a transport
boundary MUST follow the message type's encryption requirement, including when
both endpoints run on the same host or advertise the same transport endpoint.

An implementation that identifies local recipients by base DID MUST compare the
complete base DID, with any fragment removed; textual prefix matching is
forbidden. A recipient served by a different runtime MUST be encrypted.

After a remote message has been decrypted and verified at ingress, a runtime
MAY route the resulting `Message` through its internal queues without
re-encrypting it. The authenticated `from` value MUST remain unchanged.

### 4.3 Decryption

1. Deserialise the envelope from CBOR.
1. Perform ML-KEM-768 decapsulation of `mlKemCiphertext` with the recipient's decapsulation key → shared secret.
1. Derive the same two symmetric keys using the same context labels.
1. Split each ciphertext into nonce (first 24 bytes) and ciphertext.
1. Decrypt headers and content with XChaCha20-Poly1305.
1. Verify the decrypted message as in §3.2.

## 5. Freshness and Replay Protection

Receivers MUST validate message freshness and MUST maintain a replay guard.

| Parameter | Default | Description |
|---|---|---|
| Clock skew | 30 s | Maximum permitted sender/receiver clock difference. |
| Default exp | `now + 3 600 s` | Set by senders that do not choose an explicit expiry (§1.1). |
| Maximum exp | `now + 86 400 s` | A later `exp` (plus the skew allowance) MUST be rejected. |
| Minimum retention | 120 s | Shortest time a message ID is remembered. |

Algorithm:

1. Reject if `createdAt > now + skew`.
1. Reject if `exp` is absent or zero.
1. Reject if `exp > now + max_ttl + skew`.
1. Reject if `now > exp + skew`.
1. Reject if `id` has been seen before.
1. Otherwise accept and retain `id` at least until `exp + skew`.

A message ID MUST NOT be forgotten before the message itself would be rejected
as expired, so an accepted message cannot be replayed while it is still valid.

Messages are short-lived by design: the expiry ceiling bounds replay retention
and sets a delivery window of at most one day, intended to cover transient
network outages rather than multi-day absence. Content that must outlive the
message belongs in content-addressed storage such as an actor inbox, referenced
by the message; once the window has passed, the sender must send again.

A receiver MUST discard the message and envelope objects — ciphertext, headers,
content, and signature — once the message has been delivered to its destination
and is no longer needed for delivery. Replay protection retains only the message
ID and its retention deadline until `exp + skew`. A queued message that has not
been delivered MUST be discarded once `now > exp + skew`.

Discarding the message does not forbid application-level correlation state:
keeping a message ID (and, where needed, the peer's address) for a delayed reply
or to match an incoming `replyTo` (§1.3) is permitted and is not retention of the
message object.

## 6. Wire Format

All messages and envelopes are CBOR-encoded (RFC 8949) for transport, in
deterministic encoding (RFC 8949 §4.2.1): map keys sorted bytewise by their
deterministic encodings — the same key order dag-cbor uses — and integers in
their smallest form. Every implementation MUST produce identical bytes for the
same message fields.

Byte-valued fields — `content` and `signature` in a `Message`, `contentHash`
and `signature` in `Headers`, and `mlKemCiphertext`, `encryptedContent` and
`encryptedHeaders` in an `Envelope` — are CBOR byte strings (major type 2).
The signature is computed over `ma:msg` followed by `Headers` encoded this
way, so the encoding — including the key order — is normative for signature
verification.

## 7. Security Considerations

- **No forward secrecy:** Encrypted messages are addressed to the recipient's
  long-term `keyAgreement` key from the DID document. Compromise of the
  ML-KEM-768 decapsulation key decrypts recorded and future envelopes until
  the key is rotated. A session protocol with ephemeral keys and a ratchet can
  be layered on top using its own message types
  ([did-ma-spec-v1.1.md](did-ma-spec-v1.1.md) §5.5).

- **Recipient selection:** An `Envelope` carries no recipient identifier.
  Receivers identify envelopes addressed to them by attempting ML-KEM-768
  decapsulation with their own keys, so a node that accepts envelopes from
  arbitrary sources can be made to perform trial decapsulation work.
  Implementations SHOULD bound the number of keys tried per envelope and MAY
  restrict or rate-limit envelope sources.

- **Replay guard storage:** Retention to `exp + skew` together with the expiry
  ceiling (`now + 86 400` plus skew, §5) bounds the set of message IDs a
  receiver must retain. An accepted message cannot be replayed while it is
  valid; implementations can evict IDs once the message would be rejected as
  expired.

- **Identifiers are not secrets:** `id` uniqueness supports correlation and
  replay checks (§1.3, §5). It is not an authentication token; authenticity
  comes from the ML-DSA-65 signature verified against the sender's DID
  document.

- **Domain separation:** Message signatures cover the ASCII label `ma:msg`
  followed by the canonical unsigned `Headers` (§3). The label separates them
  from DID document proofs, which use `ma:doc`. The label MUST be included in
  both signing and verification.

- **Broadcasts are public:** `application/vnd.ma.broadcast` is unencrypted;
  its headers and content are visible to anyone who receives it. Encrypted
  point-to-point messages reveal only envelope field sizes and the ML-KEM
  ciphertext in transit.

- **Key rotation and history:** The DID method keeps no key history. A sender
  whose signing key is rotated out cannot have old messages verified from
  the current DID document alone; receivers that need long-term
  verifiability must retain the relevant DID document version alongside
  message records ([did-ma-spec-v1.1.md](did-ma-spec-v1.1.md) §5.2).

- **Identity root:** Sender authenticity depends on authenticating the sender's
  DID document through IPNS, whose root key is classical Ed25519
  ([did-ma-spec-v1.1.md](did-ma-spec-v1.1.md) §5.5).

## References

- [did:ma DID Document Format](did-ma-spec-v1.1.md)
- [Test Vectors](did-ma-test-vectors-v1.1.md)
- [Inbox Service v1](core/ma-inbox-service-v1.md)
- [IPFS Service v1](core/ma-ipfs-service-v1.md)
- [CRUD Service v1](runtime/crud-service-v1.md)
- [ACL Model v1](core/ma-acl-v1.md)
- [RFC 8949 — CBOR](https://www.rfc-editor.org/rfc/rfc8949)
- [FIPS 204 — ML-DSA](https://csrc.nist.gov/pubs/fips/204/final)
- [FIPS 203 — ML-KEM](https://csrc.nist.gov/pubs/fips/203/final)
- [XChaCha and AEAD_XChaCha20_Poly1305](https://datatracker.ietf.org/doc/draft-irtf-cfrg-xchacha/)
- [ChaCha20-Poly1305 (RFC 8439)](https://www.rfc-editor.org/rfc/rfc8439)
- [BLAKE3](https://github.com/BLAKE3-team/BLAKE3-specs/blob/master/blake3.pdf)
- [Multicodec table](https://github.com/multiformats/multicodec/blob/master/table.csv)
- [nanoid](https://github.com/ai/nanoid)
