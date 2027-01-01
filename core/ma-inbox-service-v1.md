# Inbox Service Protocol

**Version:** 1.1.0
**Status:** Recommendation

## Abstract

This document defines the `/ma/inbox/0.0.1` service protocol: its accepted
message types, delivery semantics, TTL handling, and protocol mismatch rules.

**Applicable to:** Any `did:ma` actor that receives point-to-point or
broadcast messages — full 間 runtimes, minimal actors (fortune-cookie,
sensor feeds), and browser-based actors (operator). All actors SHOULD implement
this service; it is the only service required for receiving text and chat
messages.

## 1. Service Protocol

`/ma/inbox/0.0.1` is the general-purpose message delivery channel. It accepts
any signed, well-formed `application/vnd.ma.*` message that the receiver
chooses to handle. Payload encoding is described by the message's `contentType`
field ([ma-messaging-format-v1.md](../ma-messaging-format-v1.md) §1.1); `text/plain`
is a `contentType` value, never a message `type`.

Service-specific protocols (`/ma/crud/0.0.1`,
`/ma/ipfs/0.0.1`) carry their own message types and MUST NOT be delivered via
this service.

## 2. Accepted Message Types

| Type | Encryption | Notes |
| --- | --- | --- |
| `application/vnd.ma.message` | Required | Generic point-to-point envelope |
| `application/vnd.ma.broadcast` | Forbidden | Signed broadcast; `to` MUST be the empty string |
| `application/vnd.ma.chat` | Required | Ephemeral real-time message; see [ma-chat-messages-v1.md](ma-chat-messages-v1.md) |
| `application/vnd.ma.emote` | Required | Emote/action message; see [ma-emote-messages-v1.md](ma-emote-messages-v1.md) |

Additional `application/vnd.ma.*` types defined by profiles (see
[ma-messaging-format-v1.md](../ma-messaging-format-v1.md) §2.2) are delivered via
this service unless their specification explicitly assigns them to a different
protocol.

Receivers MUST reject messages whose `type` belongs to another service
(e.g. `application/vnd.ma.crud.request`, `application/vnd.ma.crud.reply`);
rejection is silent — the message is dropped and no error reply is sent (§6).

## 3. Delivery Semantics

### 3.1 Ordering

Messages are delivered in the order they arrive on the iroh QUIC stream.
No global ordering across multiple senders is guaranteed.

### 3.2 Persistence

Receivers MAY persist undelivered messages in a local mailbox. Persisted
message objects MUST be discarded once delivered or expired (§4); persistence
policy for actor content is implementation-defined. `application/vnd.ma.chat`
explicitly opts out of required persistence (see
[ma-chat-messages-v1.md](ma-chat-messages-v1.md) §1).

### 3.3 Replies

A reply MUST set `replyTo` to the originating message `id`
(see [ma-messaging-format-v1.md](../ma-messaging-format-v1.md) §1.3). Replies are
delivered via the same `/ma/inbox/0.0.1` service.

Actor verb messages (and their replies) use `contentType`
`application/vnd.ma.term`; the term format and reply conventions are defined
in [ma-messaging-format-v1.md](../ma-messaging-format-v1.md) §2.4.

## 4. TTL and Expiry

Each message carries an `exp` field (Unix epoch seconds). Receivers:

1. MUST reject messages whose `exp` is absent or zero, and messages whose `exp`
   is later than the maximum defined in
   [ma-messaging-format-v1.md](../ma-messaging-format-v1.md) §5.
2. MUST discard messages whose `exp` has passed at the time of receipt. The
   30-second clock-skew allowance of
   [ma-messaging-format-v1.md](../ma-messaging-format-v1.md) §5 applies.
3. MUST discard message objects once `exp + skew` has passed, on startup or
   periodic maintenance. Actor-owned content stored from a message is
   application data, not a message object.

The sender-side default TTL is one hour: senders that do not choose an explicit
expiry set `exp` to `now + 3600`, as defined in
[ma-messaging-format-v1.md](../ma-messaging-format-v1.md) §1.1.

The expiry ceiling is a delivery limit, not an archival lifetime: it bounds
replay retention and covers transient network outages, not multi-day absence.
Content that must outlive the message is stored by the receiving actor (for
example an inbox actor) as its own persistent data and referenced by a message;
persisted messages whose `exp + skew` has passed are pruned as above.

After a message has been delivered to its destination actor — for example after
its content has been stored in an inbox actor — the receiver MUST discard the
message and envelope objects, retaining only the replay entry (`id` and
retention deadline) until `exp + skew`. Keeping a message `id` and sender
address in the actor's own pending-request state for `replyTo` correlation is
application state, not retention of the message object.

## 5. Access Control

Receivers MAY apply an ACL (see [ma-acl-v1.md](ma-acl-v1.md))
to incoming messages using the `inbox` capability. The reference runtime does
not enforce this gate — see
[runtime-v1.md](../runtime/runtime-v1.md) §12.3. Replies (`replyTo` set)
SHOULD bypass ACL checks — they are correlated responses, not unsolicited
messages.

## 6. Protocol Mismatch

If a message arrives on `/ma/inbox/0.0.1` with a `type` that belongs
to a different service, the receiver MUST drop it silently. No error reply
is sent.

If a receiver does not recognise a `type` at all, it MAY drop the
message silently or deliver it to a catch-all handler.

## References

- [did:ma Messaging Format](../ma-messaging-format-v1.md)
- [Chat Message Type](ma-chat-messages-v1.md)
- [Emote Message Type](ma-emote-messages-v1.md)
- [ACL Model v1](ma-acl-v1.md)
- [CBOR (RFC 8949)](https://www.rfc-editor.org/rfc/rfc8949)
