# ACL and Capabilities Model

**Version:** 1.1.0
**Status:** Recommendation

## Abstract

This document defines the capabilities-based access control model used
across 間 services. An `AclMap` maps principals to named capability strings
using deny-wins semantics.

**Applicable to:** Any 間 service that needs access control. The transport
gate and CRUD resource management on a runtime are the primary users, but
the model is general and MAY be applied at any layer (entity-level verb
gates, client-side inbox filters, etc.).

---

## 1. Model overview

All access control uses a **capabilities model**: every operation a caller
can perform is guarded by a named capability string. Access control is
expressed as an `AclMap` — a flat YAML object mapping principals (or the
wildcard `*`) to their allowed capabilities.

**Deny always wins.** An explicit `null` value for a principal overrides any
allow that principal holds and any wildcard allow; in the evaluation order of
§7, an explicit deny for the caller's own principal terminates evaluation
immediately. Group deny entries are evaluated in the group pass (§7 step 4),
which runs after the direct, local-actor, and wildcard steps. An empty or
missing ACL denies everyone.

---

## 2. AclMap format

An `AclMap` is a flat YAML object. Each key is a **principal**: a full DID,
a local-actor key (`#` or `#<fragment>`), a group key beginning with `+`,
or the wildcard `*`. Every value is one of:

| YAML value | Meaning |
|------------|---------|
| `null` or bare key | **Explicit deny** — overrides all wildcards |
| Non-empty YAML sequence | **Allow** — caller receives exactly the listed capabilities |
| Empty YAML sequence `[]` | **Explicit deny** — equivalent to `null` |
| (absent) | Equivalent to explicit deny |

There is no "grant-by-capability" notation. All grants are per-principal.

---

## 3. Group principals (`+`)

A key beginning with `+` is a **group principal** — a reference to a set of
member DIDs rather than a single DID. The `+` sigil is reserved at this
core layer, but the concrete syntax used to identify a group and the
mechanism used to resolve its membership are **implementation-defined**.
This document does not mandate a specific group-reference grammar.

The mechanism implemented by the reference runtime is a flat `+<name>`
principal (no nested path, no `#fragment`), resolved by looking up `<name>`
in a runtime-maintained named group registry — a manifest-stored map from
group name to an IPLD link to a plain list of member DIDs. See
[runtime-v1.md §12.1](../runtime/runtime-v1.md#121-aclmap-format) for
the registry's storage location and format. `<name>` is an opaque key looked
up verbatim: a `.` inside it is part of the name, not a path separator, and no
hierarchical resolution is performed. Other implementations MAY
define different group-reference syntaxes and resolution mechanisms.

Once resolved, a group entry behaves exactly like a DID entry: if the
caller is a member, that entry's capabilities apply. In the reference
runtime, resolution is a synchronous, in-memory cache lookup — no message
dispatch, no round-trip — but it is still evaluated as a separate pass from
the synchronous direct/wildcard checks in §7, since arbitrary
implementations MAY resolve groups by other means (including asynchronous
ones). See [runtime-v1.md §12.4](../runtime/runtime-v1.md#124-evaluation-algorithm-normative)
for the reference runtime's full evaluation order, including group
expansion.

---

## 4. Local-actor principal (`"#"`)

The special key `"#"` matches any actor whose DID-URL shares the **same
IPNS root** as the runtime evaluating the ACL — i.e. any entity on the same
runtime, regardless of fragment.

```yaml
"#":  [on_message]   # all local actors may call on_message
"*":  [read]         # everyone else: read-only
```

**Matching rule:** A caller matches `"#"` if and only if
`strip_fragment(caller)` equals the runtime's own DID.

**Normalisation (normative).** Before evaluation, the caller identity MUST be
normalised as follows:

| Caller identity | Normalised form |
| --- | --- |
| `did:ma:<runtime>#<fragment>` | `#<fragment>` |
| `did:ma:<runtime>` (the runtime itself, bare) | `#` |
| `did:ma:<other>#<fragment>` | `did:ma:<other>` |
| anything else, including `#<fragment>` | unchanged |

A bare `did:ma:<runtime>` therefore matches `"#"`, and
`did:ma:<runtime>#fortune` matches `"#fortune"`. Every gate that consults an
ACL — CRUD, IPFS, and entity dispatch alike — MUST normalise the caller the
same way.

The `"#"` key is evaluated **after** a direct principal match (step 1 in
§7) and **before** the `"*"` wildcard (step 3 in §7). It may be used as an
allow entry or an explicit deny.

**Rationale:** Actors are the unit of locality in the Actor Model. Entities
running on the same runtime share an address space and trust boundary;
giving them a dedicated principal avoids enumerating individual DIDs in ACL
documents and enables the default open-to-local pattern for system actors
such as `#root` and `#scheduler`.

---

## 5. AclMap format (continued)

ACL maps are stored on IPFS as dag-cbor; the YAML form below is the authoring
and interchange representation. The rules in this section apply whenever an
implementation serialises an ACL map to YAML.

Implementations MUST serialise and accept ACL maps in this exact form:

```yaml
# Transport gate — who may use which protocols
"*":              [inbox]          # everyone: inbox access
"did:ma:alice":   [inbox, ipfs]    # alice: inbox + ipfs
"did:ma:eve":     null             # explicit deny

```

Serialisation rules (normative):

- A deny entry MUST serialise as a YAML key with a null value: either the bare
  key (`did:ma:eve:`) or an explicit `null` (`did:ma:eve: null`). In dag-cbor
  the value is `null`. Parsers MUST accept both YAML forms.
- An allow entry MUST serialise as a non-empty YAML sequence in YAML, and as a
  non-empty CBOR array in dag-cbor. Parsers MUST treat a non-empty sequence as
  an allow set.
- An empty sequence `[]` is valid YAML but MUST be treated as explicit deny,
  equivalent to `null`. Implementations MAY log a warning at load time when an
  empty sequence is encountered (it is a likely authoring mistake); detecting
  it requires inspecting the raw document, since `[]` and `null` both decode
  to deny.

---

## 6. Built-in capability strings

The following capability strings have normative meanings at the transport and
resource-allocation layer. They MUST NOT be used as entity
names (see [runtime-v1.md §15](../runtime/runtime-v1.md)).

| Capability | Layer | Meaning |
|------------|-------|---------|
| `"inbox"` | Transport | May deliver messages via `/ma/inbox/0.0.1` |
| `"ipfs"` | Transport | May send `application/vnd.ma.ipfs.request` (generic content storage) via `/ma/ipfs/0.0.1` |
| `"identity-publish"` | Transport | May send `application/vnd.ma.identity.publish.request` (delegated DID-document publishing) via `/ma/ipfs/0.0.1`. Independent of `"ipfs"` — granting one does not grant the other; see [ma-ipfs-service-v1.md §4.2](ma-ipfs-service-v1.md). |
| `"crud"` | Transport | May call `/ma/crud/0.0.1` |
| `"acl"` | Any | May read or modify ACL documents |
| `"read"` | CRUD | Read entities and config |
| `"create"` | CRUD | Generic create permission |
| `"update"` | CRUD | Update existing entities |
| `"delete"` | CRUD | Delete entities |
| `"entities"` | CRUD | Required (with `create`/`delete`) for entity management |
| `"kinds"` | CRUD | Required (with `create`/`delete`) for kind management |
| `"*"` (in Allow set) | Any | Grants all capabilities for this principal |

Entity-level ACLs may use arbitrary strings as capability names
(`"on_message"`, `"reply"`, `"secret"`, etc.).

---

## 7. Evaluation algorithm (normative)

**Input:** ACL map `A`, caller DID `caller` (normalised first, as specified in
§4), capability set `required`
(one or more strings; **OR semantics** — the check passes if the caller
holds **at least one** of the listed capabilities).

**Per-check algorithm:**

```
normalised = normalise(caller)   # §4: did:ma:<runtime>#x → #x, bare did:ma:<runtime> → #

# Step 1 — Direct principal lookup (terminates evaluation)
if A[normalised] exists:
    if A[normalised] is Deny:  return DENY
    if A[normalised] is Allow(caps):
        if caps.contains("*") or caps ∩ required ≠ ∅:  return ALLOW
        return DENY

# Step 2 — Local-actor wildcard principal
if normalised starts with "#" and A["#"] exists:
    if A["#"] is Deny:  return DENY
    if A["#"] is Allow(caps):
        if caps.contains("*") or caps ∩ required ≠ ∅:  return ALLOW
        return DENY

# Step 3 — Wildcard entry (terminates evaluation)
if A["*"] exists:
    if A["*"] is Deny:  return DENY
    if A["*"] is Allow(caps):
        if caps.contains("*") or caps ∩ required ≠ ∅:  return ALLOW
        return DENY

# Step 4 — Group principal expansion, if the implementation supports it
# 4a: deny groups — checked first, deny wins
for each key in A where key.starts_with("+") and A[key] is Deny:
  if resolve_group(key) fails:         return DENY   # fail closed for deny
  if normalised ∈ resolve_group(key):  return DENY

# 4b: allow groups
for each key in A where key.starts_with("+") and A[key] is Allow(caps):
  if resolve_group(key) fails:         continue      # contributes no members
  if normalised ∈ resolve_group(key):
    if caps.contains("*") or caps ∩ required ≠ ∅:  return ALLOW

# Step 5 — Default deny
return DENY
```

Rules:

1. An explicit Deny for the caller's principal terminates evaluation immediately.
2. A direct principal match (step 1), local-actor match (step 2), or wildcard match
   (step 3) terminates evaluation immediately; these steps never fall through
   to group expansion.
3. An empty sequence `[]` on a principal is explicit deny. Implementations
   MAY log a warning at load time (§5).
4. Multiple strings in `required` use **OR semantics**.
5. A deny group that cannot be resolved denies; an allow group that cannot be
   resolved contributes no members.

---

## 8. ACL locations (runtime)

On a 間 runtime, the ACL document lives at the manifest root:

| Location | Type | Purpose |
|----------|------|---------|
| Root `.acl` | CID | Transport gate for the whole runtime |

A missing or unresolvable CID MUST be treated as **deny all**.

---

## References

- [runtime-v1.md](../runtime/runtime-v1.md)
- [crud-service-v1.md](../runtime/crud-service-v1.md)
- [ma-messaging-format-v1.md](../ma-messaging-format-v1.md)
