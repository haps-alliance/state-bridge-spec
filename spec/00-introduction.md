# 0. Introduction

*Normative. Working draft for discussion.*

## Scope

The State Bridge lets a state’s data clients obtain, from operators’ servers, the positions, cooperative zones and identification of high-altitude flights: lighter-than-air platforms, balloons and other high-altitude platforms. Every message is signed, and every right is granted by the state. A cooperative zone (CZ) is an operator’s statement of where some of its flights will stay in the near term; the United States calls it a cooperative area and Europe a 4D Operating Zone (4DOZ), and the names are interchangeable.

This specification is version 0 of the protocol, core version 0.0, in its release candidate 0.0.0-rc.1, marked Draft. It is written from the consolidated design of 4 November 2026 and from the decisions taken since: a requirement’s source line cites them as “design” and “decision” followed by a number, and the working group keeps both records. It specifies:

- the parties and the interfaces between them ([section 1](01-architecture.md));
- identity, authorization and compliance (sections 2 to 4);
- the published lists and the check-in by which an OIS makes itself known to a data client ([section 5](05-lists-and-check-in.md));
- the area query and the identification query, and asking several OISs at once (sections 6 to 8);
- errors, key changes and revocation, degraded data, audit and versions (sections 9 to 13);
- every number, in [section 14](14-parameters.md), what V0 reserves for later versions, in section 15, and the payloads the messages carry, in [section 16](16-payloads.md).

It does not specify how a state issues authorizations or decides who may hold them, how operators send their data to their OIS, or what a data client does with the data once it has checked it.

## Conformance classes

An implementation claims one or more classes, and meets every requirement whose actor belongs to a class it claims.

| Class | What it is | Actors that apply |
| --- | --- | --- |
| OIS | An Operator Information Server: checks in with data clients and answers their queries | “The OIS”, “A receiver”, “A sender”, “A participant” |
| Data client | A system that receives check-ins and queries OISs, acting for one state entity per request | “A data client”, “A receiver”, “A sender”, “A participant” |
| Issuer | Software that signs authorizations or lists, for a state authority, a state entity or a tester | “An issuer”, “A sender”, “A participant” |
| Tester | The test suite that issues compliance certificates | “A tester”, “An issuer”, “A sender”, “A participant” |

“A receiver” is whichever party receives or uses a signed object, and “a sender” whichever signs one: an OIS and a data client are both, and so are an issuer and a tester for what they sign. “A participant” is every party that holds a participant ID.

**SB-0010** A participant SHALL meet every requirement whose actor belongs to a conformance class it claims.\
*Source: decision 0029* · *Verified by: not testable by vector (a claim about an implementation)*

## Notation

The key words `SHALL`, `SHALL NOT`, `SHOULD`, `SHOULD NOT` and `MAY` in this document are to be interpreted as described in BCP 14 (RFC 2119 and RFC 8174) when, and only when, they appear in capitals, as shown here. They appear only in requirements, one per requirement.

Each requirement is one numbered paragraph, followed by its sources and how it is tested. This one is from section 6:

```markdown
**SB-0634** The OIS SHALL refuse with 400 `malformed` a request whose `exp` is not
exactly its `iat` plus 30 s (P-04).\
*Source: design 6.16, 6.21, 6.35; S6.6; TS-5; decision 0009* · *Verified by: TV-AQ-008*
```

- **The ID** is `SB-` and four digits. Each section has a block of 100: SB-06xx for section 6, continuing at SB-56xx when a block fills. IDs are never reused, and gaps are left so that an insertion renumbers nothing.
- **The actor** opens the requirement: “The OIS”, “A data client”, “A receiver”, “A sender”, “A participant”, “An issuer” or “A tester”.
- **The source** names the design rules the requirement states (design 6.16), the design’s round IDs (TS-5, S6.6), and any decision taken since (decision 0009).
- **Verified by** names the test vectors that check the requirement, or the suite in which they are planned, such as `TV-AQ (planned)`, or why no vector can check it.
- **A parameter** is cited by its ID, such as P-04: [section 14](14-parameters.md) gives every value in one table.
- **`[Provisional: ID]`**, right after a requirement’s ID, would mark a requirement resting on an item the design leaves open. None does in V0: every open item that bears on V0 is decided.

Each section opens with its purpose, its concepts in a table, its diagrams, a walk-through in plain words and a worked example. Those, the rationale at its end, and the notes between requirements are informative; only the requirements are normative. A reader who stops before the requirements still has the whole picture; a reader who builds an implementation needs the requirements, the schemas and the test vectors. Field names are written `like_this`, and codes and values `like-this`.

## Terms

Each term has one meaning throughout, as the [glossary](glossary.md) gives it. The role names are exact: state authority, state entity, data client, Operator Information Server (OIS), operator, tester and list host. There is no list signer and no central authority list: each state authority publishes its own signed statement, and each participant chooses the states it trusts.

A **message** is what an OIS and a data client send each other: a query and its answer, a check-in or check-out and its receipt, a fault report and its receipt, and a signed error. A **signed object** is any compact JWS the protocol defines: every message, and the authorizations, lists and compliance certificates, which are carried or fetched rather than sent.

Examples in normative text and test data use neutral names: State A, Authority A, Entity E, Client V, OIS X, Operator A, and participant IDs under `urn:sb:test:`. Real organizations appear only in informative documents, named for illustration only.

## The example used throughout

One small example runs through the sections, so that each rule can be seen at work. It is informative. It is the world of the test kit ([world.json](test-vectors/fixtures/world.json)), so every object it names exists as an example file or in a test vector. Its time is 14:00 UTC on 2 November 2026.

| Who | What it is in the example |
| --- | --- |
| State A, State B | Two states. Authority A is State A’s state authority, and Authority B is State B’s. |
| Entity E | A state entity, such as an air navigation service provider. Authority A credentials it, with credential C1, and so does Authority B, with credential CB2. |
| Client V | A third-party data client, such as a vendor’s system. Entity E delegates to it, with delegation D1. |
| OIS X | An Operator Information Server. It answers for Operator A and Operator B. |
| Tester T | The tester that gave OIS X its compliance certificate. |

```mermaid
flowchart LR
    AA[Authority A, of State A]
    E[Entity E, a state entity]
    V[Client V, a third-party data client]
    X[OIS X]
    OA[Operator A: flights F1, F2 and F3]
    OB[Operator B: flight F4]
    AA -->|credential C1| E
    E -->|delegation D1| V
    V -->|queries| X
    X -->|check-in, answers| V
    OA -.->|flights and cooperative zones| X
    OB -.->|flights and cooperative zones| X
```

*Figure: The cast of the example. State B, with Authority B and its credential CB2 to Entity E, joins in the cases that involve two states.*

The airspace is four test regions, each a square two degrees on a side. Their codes start with X, a letter that ICAO assigns to no region. The table is a map, north at the top.

| | 2° W to 0° | 0° to 2° E | 2° E to 4° E |
| --- | --- | --- | --- |
| 2° N to 4° N | — | XAAC, State A: flights F2 and F3 | — |
| 0° to 2° N | XBBA, State B | XAAA, State A: flight F1 | XAAB, State A: flight F4 |

Cooperative zone CA1, of flight F1, reaches from XAAA north into XAAC. Operator A’s picture is complete, and Operator B’s is not.

## References

Normative:

- BCP 14: RFC 2119 and RFC 8174, key words for requirement levels.
- RFC 3339, date and time on the internet: timestamps.
- RFC 4514, the string representation of distinguished names.
- RFC 4648, base16, base32 and base64 encodings.
- RFC 5280, the internet X.509 public key infrastructure: certificates and CRLs.
- RFC 6979, deterministic ECDSA (used by the test vectors).
- RFC 7515, JSON Web Signature; RFC 7518, JSON Web Algorithms; RFC 7519, JSON Web Token.
- RFC 8259, the JSON data interchange format.
- RFC 8446, TLS 1.3.
- RFC 8725, JSON Web Token best current practices.
- RFC 9457, problem details for HTTP APIs.
- RFC 9562, universally unique identifiers.
- ICAO Doc 10169, *Aviation Common Certificate Policy* (ACCP), First Edition, 2026: ICAO’s reference certificate policy, which each participating entity tailors into its own; for the device signature certificate profile (§10.2.4), the extended key usages (§10.4) and the assurance levels (§1.2.2) on which the State Bridge certificate profile rests.
- JSON Schema, draft 2020-12; OpenAPI 3.1.

Informative:

- ASTM F3411, remote identification and tracking, with whose field names the payloads align; and ASTM F3548, UTM interoperability, whose API definition of a polygon the protocol reuses. No text, tables or figures from either are reproduced here.
- RFC 9374, DRIP Entity Tags.
- The International Aviation Trust Framework (IATF) of ICAO. Doc 10169 does not use the name. It has participating entities’ PKIs interoperate peer to peer, in trust framework instances, each administered by a trust governance authority through a trust validation anchor: a bridge CA, a signed trust list, or both (§1.3.1.2). It defines no common root.
- Federal Aviation Administration, *X.509 Certificate Policy for the FAA Non-Person Entity (NPE) Certification Authority (CA)*, <https://idms-repository.faa.gov/cp/FAA-NPE-CP.pdf>: the FAA’s instance of the ACCP, under which US participants are to get their certificates. Its distribution is restricted, so this specification cites it by title and section and never quotes it.
