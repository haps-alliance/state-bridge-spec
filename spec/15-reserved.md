# 15. Reserved

*Normative. Working draft for discussion.*

## Purpose

Later versions should arrive as additions, never as breaks. This section lists what V0 reserves so that they can: names it keeps unused, and properties it already holds, so that push, approvals, a directory, positions signed at the source, pagination and new algorithms can be added without changing the V0 flows. It adds no V0 behaviour beyond the reservations: options for later versions are not V0 requirements, and the design’s chapter 15 keeps the list of them.

## The hooks

```mermaid
flowchart LR
    subgraph V0[What V0 holds or keeps unused]
        J[A jti on every message, a seq on every list]
        S[A status in every cooperative zone]
        T[typ sb-approval+jwt and the approvals path, unused]
        D[Discovery apart from the query interface]
        P[Room for a signature in each position]
        C[A continuation field in the area answer, unused]
        F[A flight ID that can carry a DET]
        A[alg against a versioned allow-list]
    end
    J --> V1a[Push, subscriptions and heartbeats]
    S --> V1b[Approvals of flights and cooperative zones]
    T --> V1b
    D --> V1c[A directory in place of the check-in]
    P --> V1d[Positions signed at the source]
    C --> V1e[Pagination]
    F --> V1f[A flight ID that names its OIS]
    A --> V1g[Post-quantum signatures, by profile]
```

*Figure: What V0 reserves, and the later additions each hook leaves room for. None of the additions is a V0 requirement.*

## Walk-through

1. **Every message is signed and numbered**: a `jti` on each message and a `seq` on each list, so push can come later on the same objects. V0 reserves no callback field; a minor version can add one.
2. **Approvals have three reservations**: the status every cooperative zone carries, which in V0 always reads as declared by its operator; a typ, `sb-approval+jwt`, for an approval signed by a state authority; and a path, `{base}/statebridge/v0/approvals`. V0 uses neither the typ nor the path.
3. **Discovery stays apart.** The query interface relies only on what the check-in recorded, however the client learnt of the OIS, so a directory can replace the check-in later.
4. **Answers can be passed on.** A signed answer carries its signer’s chain and its binding to the request, so any third party holding both can verify them, from V0.
5. **The payloads keep room**: for a signature in each position, and for a flight ID that can carry a DRIP Entity Tag. The payloads reserve the names `source_signature` and `det` for them (SB-1603).
6. **The area answer reserves `continuation`**, never sent in V0, and **every signature names its algorithm**, checked against a versioned allow-list, so pagination and new algorithms arrive as additions.

## Requirements

**SB-1500** A receiver SHALL treat every cooperative zone’s status as declared by its operator, never as an approval: V0 has no approval behaviour.\
*Source: design 15.2; BV-2; decision 0018* · *Verified by: not testable by vector (an absence of behaviour)*

**SB-1501** A participant SHALL NOT send a signed object of the reserved typ `sb-approval+jwt`, nor serve or call the reserved path `{base}/statebridge/v0/approvals`, in V0.\
*Source: design 15.2; BV-2; decision 0018* · *Verified by: not testable by vector (an absence of messages)*

**SB-1502** A data client MAY pass a signed request and its answer on unchanged to another party, such as a state that lists it or the entity it serves, which can verify their signatures, their signers’ certificates as they stood, and the answer’s binding to the request, offline, as [section 12](12-audit.md) describes.\
*Source: design 15.6, 1.20; BV-6, AC-8* · *Verified by: not testable by vector (a permission)*

The other reservations are stated where they act. Every message has a new `jti` (SB-0139) and every list a `seq` (SB-0500): that is all V0 reserves for push. The query interface relies only on what the check-in recorded (SB-0126). The area answer’s `continuation` is never sent in V0 (SB-0686). The basis `sovereign` is reserved: a sovereign region counts for nothing in V0 (SB-0325). The CooperativeZone payload’s `ended` part is never sent in V0. The algorithm allow-list holds ES256 and ES384 (SB-0133), so a later version can add another, such as ML-DSA, without changing the flows. The State Bridge and the Operator Bridge share the certificate profile, the envelope format and the flight ID, and keep their discovery apart. A state’s audit endpoint is a later option: in V0, evidence goes out of band ([section 12](12-audit.md)).

## Messages

This section adds no message. The reserved typ `sb-approval+jwt` and path `{base}/statebridge/v0/approvals` have no schema and no endpoint in V0.

## Errors

This section adds no code.

## Rationale

- **Additions, not breaks.** Each hook costs V0 nothing, or one unused name, and spares a later version a new major.
- **Only what the sources name.** Each hook comes from a design rule; a callback field is left out, since a minor version can add one without breaking anything (decision 0018).
- **Declared, not approved.** A V0 cooperative zone is the operator’s statement of where it will fly; reading its status as an approval would give it a weight no V0 party granted. The value is `declared`, in the zone’s `approval_status` (SB-1643; BV-2).

## Design rules kept informative

| Design rule | Why |
| --- | --- |
| 15.4 | A rule for both bridges, which decision 0018 records: a note under “Requirements” |
| 15.5 | What V0 leaves out, an audit endpoint: evidence goes out of band (section 12) |
| 15.7, 15.9 | The payloads keep that room: section 16 reserves the two names (SB-1603) |
