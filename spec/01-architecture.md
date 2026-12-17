# 1. Architecture

*Normative. Working draft for discussion.*

## Purpose

This section names the parties of the State Bridge, what moves between them, and the rules every signed message follows, whatever it carries: transport, the signed envelope, hashes, times, freshness and replay. The flows themselves are in sections 2 to 13.

## Principles

These principles, decided with the design, explain most rules that look arbitrary. They are informative; the requirements state what follows from them.

1. **Trust from certificates only.** Identity comes from certificates issued under certificate policies derived from ICAO Doc 10169, the Aviation Common Certificate Policy of the International Civil Aviation Organization (ICAO), with each state’s trust anchors set by hand. There are no authorization servers, no OAuth and no global directory of OISs.
2. **Signed evidence.** Every protocol message is a signed, self-contained object that can be kept as evidence. The exceptions: errors before the sender is known, 429 and 503 answers, and the boundary-map file, which is pinned by its hash.
3. **One authorization type, chained.** Each state authority’s signed statement names the regions it may grant; an authority credentials its entities; an entity may delegate once to a data client; the rights are the overlap along the chain. There is no central list: each participant chooses the states it trusts.
4. **State sovereignty.** Each state runs its own issuance, validity, renewal, publication, OIS policy and minimum assurance level. The protocol defines only what receivers check.
5. **Discovery by check-in.** An OIS checks in with each listed data client whose region its traffic reaches, for a 24 h lease renewed every 12 h. V0 is pull only.
6. **Names, not keys.** Participants, authorities and CAs are named, not pinned by key, so a planned key change needs no one but its holder to act.
7. **Never an empty sky.** A gap always shows as a gap: an OIS that stops answering, an operator whose picture is incomplete, a flight whose position is stale.
8. **Errors by class.** Errors are unsigned and terse until the sender is known, then signed and specific. Each code tells the sender to wait, fix or stop.
9. **Evidence on both sides.** The client keeps every signed pair; the OIS keeps one light row per request; issuers keep every list version.
10. **Versions.** Every message, authorization and list carries its version; the highest version both sides accept is used.
11. **Payloads apart.** Positions, cooperative zones, identification and geometry belong to the payload formats; the protocol owns the envelope, the authorizations, the lists, the errors and the IDs.
12. **V0 and later.** Options for later versions are not V0 requirements, and the trial’s settings are not protocol requirements.
13. **High-altitude context.** The platforms move slowly and report every 30 s or more, so V0 trades latency for simplicity: pull only, hourly lists, no response-time target.
14. **No lookups while a request waits.** Everything a receiver needs travels in the message or in lists fetched beforehand, every hour.
15. **One area rule.** A named region is its own shape, from one common file, with no buffer in V0; a polygon is taken as drawn; the OIS states the area it applied as an expression the client can rerun.
16. **No central service.** States move slowly and industry faster: a state that can choose among technology providers adopts sooner and pays less.

## Roles

A **participant** holds a participant ID and signs State Bridge objects: state authorities, state entities, data clients, OISs and testers. Operators and list hosts sign nothing in V0. There is no list signer: each state authority publishes its own statement.

| Role | What it does | Signs or publishes |
| --- | --- | --- |
| State authority | A state body that publishes its own signed authority statement, naming the regions it may grant. It credentials state entities, and may credential itself to ask for data. A state may have several authorities. | Its authority statement; credentials; its data-client list; its revocation list |
| State entity | A body an authority credentials, such as an air navigation service provider. It asks through its own data client, or delegates once to a third-party data client. | Delegations; its own revocation list, if it delegates, and its own client list, if it keeps one |
| Data client | A system that receives check-ins and queries OISs, acting for exactly one state entity per request. Each state that authorizes it lists it on its data-client list, or names the client list of an entity that lists it; it keeps one participant ID, from the state that issued its identity. | Requests; check-in receipts; fault reports and their receipts; signed errors against a check-in |
| Operator Information Server (OIS) | Answers for one or more operators: checks in with the data clients whose regions their traffic reaches, and answers their queries. On no list. | Check-ins and check-outs; answers; signed errors; fault reports and their receipts |
| Operator | Flies the platforms and sends their data to its OIS, outside the protocol. Uses one OIS at a time in V0. | Nothing in the protocol |
| List host | Serves the signed files for fetching. The signatures make the hosting irrelevant. | Nothing: it serves what issuers sign |
| Tester | Runs the test suite, and issues an OIS a compliance certificate once its software passes. A state recognizes it in its authority statement. | Compliance certificates; its revocation list |
| Certificate authority (CA) | Issues identity certificates and publishes certificate revocation lists (CRLs) under its certificate policy. | Certificates; CRLs |

## Interfaces

Only one interface carries traffic data: the data client’s exchange with an OIS, I5. Every other interface moves a signed statement that lets the OIS decide on its own, with no lookup while a request waits.

| ID | Between | What moves | What V0 standardizes |
| --- | --- | --- | --- |
| I0 | CA to every participant | Identity certificates and CRLs | By reference to Doc 10169 and each CA’s own policy, with the State Bridge certificate profile ([section 2](02-identity.md)) |
| I1 | State authority to state entity | A credential: an authorization, the first link | The authorization format in full; how it is issued and passed on stays each state’s ([section 3](03-authorization.md)) |
| I2 | State entity to data client | A delegation: the same authorization type, one link further | As I1 |
| I3 | Operator to OIS | Operator designations | Nothing: there are none in V0 |
| I4 | Issuers to list host, list host to OISs and clients | The signed lists and the boundary-map file, fetched every hour | As signed files with validation rules ([section 5](05-lists-and-check-in.md)) |
| I5 | OIS and data client, both ways | Check-ins, queries and their signed answers: the only traffic data | In full: endpoints, messages, checks and errors (sections 5 to 9) |
| I6 | Operator to OIS | Flight data and cooperative zones | Nothing: outside the protocol |
| I7 | Data client onward | Onward use, such as a controller’s display | Nothing: outside the protocol |

```mermaid
flowchart TB
    SA[State authority]
    T[Tester]
    SE[State entity]
    LH[(List host)]
    DC[Data client]
    OIS[OIS]
    OP[Operator]
    ON[Onward users]
    SA -->|I1 credential| SE
    SE -->|I2 delegation| DC
    SA & T & SE -->|I4 lists| LH
    LH -->|I4 hourly| DC & OIS
    DC <-->|I5 check-in, queries, answers| OIS
    T -.->|compliance certificate| OIS
    OP -.->|I6, outside the protocol| OIS
    DC -.->|I7, outside the protocol| ON
```

*Figure: The parties and the interfaces between them. Only I5 carries traffic data; I6 and I7 lie outside the protocol, and I3 has nothing in V0. Not drawn: the CAs under each state’s trust anchors, which certify every party that signs (I0).*

## Participant IDs

**SB-0110** A participant SHALL use, as its participant ID, a URN of the form `urn:sb:<assigner>:<name>`: the assigner is the lowercase ISO 3166-1 alpha-2 code of the state that onboards it, or, in trials and test data, `test` or the code a trial gives a mock state, such as `xa` or `xb`, and the name is 1 to 64 lowercase letters, digits and hyphens, unique for that assigner.\
*Source: design 1.29, 1.30, 6.20; SD6-11, PK-7; decision 0003, 0054* · *Verified by: TV-ENV-022, TV-ENV-023*

Each system is its own participant. A data client keeps one participant ID however many states list it (SB-0509); another participant may hold IDs from several assigners. The `sb` part of the URN is informal until a URN namespace is registered or an existing one adopted. Each certificate carries exactly one participant ID ([section 2](02-identity.md)). Normative text uses the assigner `test`, as in `urn:sb:test:client-v`. Test data may also use the code of a mock state, `xa` or `xb`, which ISO 3166-1 leaves to its users, as in `urn:sb:xa:client-v`. A trial that uses mock states gives each its own mock root, so that the rule that a participant’s certificate ends at an anchor of the state its ID names (SB-0257) can fail, and be tested. A trial on real regions gives each mock state the code of the state it stands for and uses the common boundary-map file; a trial on test regions publishes its own map version beside its mock root, and receivers configure its hash as they do the common file’s.

## Protocol and payloads

The protocol owns the signed envelope, the authorizations, the lists, the errors, and the participant, request and credential IDs. Five payload objects ride in its messages: Position, CooperativeZone, Identification, Geometry and RegionRef, with the flight ID and the cooperative-zone ID. [Section 16](16-payloads.md) says what each field of them means, and their schemas are in `spec/schemas/payloads/`. Payload times are RFC 3339 in UTC, units SI and coordinates WGS-84; envelope times are the protocol’s.

## Transport and endpoints

**SB-0120** A sender SHALL send every message over HTTPS, to a server with an ordinary web-PKI certificate, with TLS 1.3 or, in trials only, TLS 1.2 with AEAD cipher suites.\
*Source: design 6.6; S6.4; TS-1; decision 0009* · *Verified by: not testable by vector (transport)*

**SB-0121** The OIS MAY require mutual TLS by bilateral agreement, in addition to signatures and never instead of them.\
*Source: design 6.7; TS-2* · *Verified by: not testable by vector (a permission)*

**SB-0122** The OIS SHALL serve `{base}/statebridge/v0/area-queries`, `{base}/statebridge/v0/identification-queries` and `{base}/statebridge/v0/fault-reports`, with `{base}` taken from its check-in.\
*Source: design 6.9; S6.4; RQ-1, RQ-2, VT-1* · *Verified by: not testable by vector (an endpoint’s presence)*

**SB-0123** The OIS MAY serve `{base}/statebridge/v0/status`: unsigned, read-only, and giving its versions, its clock and whether it is up.\
*Source: design 6.10; RQ-1, SD11-4* · *Verified by: not testable by vector (a permission)*

**SB-0124** A data client SHALL NOT make any of its behaviour depend on an OIS’s status answer.\
*Source: design 6.10; RQ-1* · *Verified by: not testable by vector (an absence of effect)*

**SB-0125** The OIS SHALL NOT send a data client any message the client did not ask for, other than a check-in, a check-out or a fault report.\
*Source: design 1.7; DI-14, DI-13, SD9-6* · *Verified by: not testable by vector (a property of the OIS’s behaviour)*

**SB-0126** A data client SHALL rely, in its exchanges with an OIS, only on what that OIS’s check-in recorded, however it learnt of the OIS.\
*Source: design 1.28, 15.3; DI-13, BV-3; decision 0018* · *Verified by: not testable by vector (a property of the client’s behaviour)*

V0 is pull only: subscriptions, push and heartbeats come in a later version, and discovery stays a separate component that a later directory could replace without changing I5.

## The signed envelope

Every message, and every authorization, list and compliance certificate, is a signed object: a compact JSON Web Signature (JWS, RFC 7515) whose payload is a JSON Web Token’s claims (JWT, RFC 7519). A message is what an OIS and a data client send each other; the other signed objects are carried or fetched. The header says what the object is and carries the signer’s certificate chain, so the receiver needs no lookup to verify it.

```mermaid
flowchart LR
    H[Header: the kind of object, the algorithm, the certificate chain of the signer and its thumbprint]
    C[Claims: who sends it, to whom, when, its own ID, its version, and its content]
    S[Signature: over the header and the claims, made with the key of the first certificate of the chain]
    H --- C --- S
```

*Figure: The three parts of a signed object. Everything a receiver needs to verify it travels inside it.*

Each kind of signed object has its own `typ`:

| typ | What it is | Section | Schema |
| --- | --- | --- | --- |
| `sb-area-query+jwt` | Area query | [6](06-area-query.md) | [area-query.json](schemas/messages/area-query.json) |
| `sb-area-response+jwt` | Answer to an area query | [6](06-area-query.md) | [area-response.json](schemas/messages/area-response.json) |
| `sb-id-query+jwt` | Identification query | [7](07-identification-query.md) | [id-query.json](schemas/messages/id-query.json) |
| `sb-id-response+jwt` | Answer to an identification query | [7](07-identification-query.md) | [id-response.json](schemas/messages/id-response.json) |
| `sb-check-in+jwt` | Check-in, and check-out | [5](05-lists-and-check-in.md) | [check-in.json](schemas/messages/check-in.json) |
| `sb-check-in-receipt+jwt` | Receipt for a check-in or check-out | [5](05-lists-and-check-in.md) | [check-in-receipt.json](schemas/messages/check-in-receipt.json) |
| `sb-list+jwt` | Every published list | [5](05-lists-and-check-in.md) | [list.json](schemas/lists/list.json) |
| `sb-fault-report+jwt` | Fault report | [9](09-errors.md) | [fault-report.json](schemas/messages/fault-report.json) |
| `sb-fault-report-receipt+jwt` | Receipt for a fault report | [9](09-errors.md) | [fault-report-receipt.json](schemas/messages/fault-report-receipt.json) |
| `sb-authorization+jwt` | Credential or delegation | [3](03-authorization.md) | [authorization.json](schemas/messages/authorization.json) |
| `sb-compliance+jwt` | Compliance certificate | [4](04-compliance.md) | [compliance.json](schemas/messages/compliance.json) |
| `sb-problem+jwt` | Signed error | [9](09-errors.md) | [problem.json](schemas/messages/problem.json) |

*Unsigned errors are plain `application/problem+json` bodies ([unsigned-problem.json](schemas/common/unsigned-problem.json)); the boundary-map file is unsigned: each authority statement that uses it pins its SHA-256, and a pin counts only at a hash the receiver configured (SB-0536); `sb-approval+jwt` is reserved, and unused in V0 ([section 15](15-reserved.md)).*

**SB-0129** An issuer SHALL sign every authorization, list and compliance certificate as a compact JWS whose JSON is in UTF-8, with the header this section sets out.\
*Source: design 3.2, 1.6, 1.40; SD4-5, SD6-10; decision 0028* · *Verified by: TV-AUTH-001*

**SB-0130** A sender SHALL send every message as a compact JWS, with the content type `application/jose` and its JSON in UTF-8, except an unsigned error.\
*Source: design 6.8, 1.6, 1.40; S6.4; TS-3, SD6-10, DF-4, SD9-1* · *Verified by: not testable by vector (a sender’s duty; no requirement makes a receiver refuse a wrong content type, and a body that is not a compact JWS is SB-0628’s)*

**SB-0131** A sender SHALL name each signed object’s kind in its header `typ`, with the value the table above gives for it.\
*Source: design 6.13; S6.3; SD6-10* · *Verified by: not testable by vector (a sender’s duty; SB-0629 tests the refusal)*

**SB-0132** A sender SHALL sign with ES256 (ECDSA on P-256 with SHA-256) or ES384 (ECDSA on P-384 with SHA-384), and name it in `alg`.\
*Source: design 6.14, 2.19; S6.3; PK-6* · *Verified by: TV-ENV-006, TV-ENV-007, TV-ENV-008*

**SB-0133** A receiver SHALL accept both `ES256` and `ES384`, and refuse a message whose `alg` is anything else: V0’s allow-list holds those two.\
*Source: design 6.14, 2.20, 15.10; S1.5; PK-6* · *Verified by: TV-AQ-004, TV-ENV-005*

**SB-0134** A sender SHALL put in `x5c` its own certificate first, then each CA certificate above it in order, leaving out its root, each as the standard base64 of its DER encoding.\
*Source: design 6.15, 2.35, 2.36; S6.3, S1.4; TS-4, SD1-3; decision 0004* · *Verified by: TV-ENV-003, TV-ENV-011, TV-ENV-024, TV-ENV-025*

**SB-0135** A receiver SHALL accept an `x5c` that also carries the root or extra certificates, building the path from its first certificate and stopping at one of its trust anchors.\
*Source: design 6.15, 2.35; SD1-3; decision 0004, 0035* · *Verified by: TV-ENV-001, TV-ENV-002, TV-ENV-009, TV-ENV-010, TV-ENV-011, TV-LIST-061*

**SB-0136** A sender SHALL put in `x5t#S256` the SHA-256 of its certificate’s DER encoding, written as unpadded base64url.\
*Source: design 6.15, 6.18; S6.3; TS-4* · *Verified by: TV-ENV-004, TV-ENV-012, TV-ENV-026, TV-ENV-027*

**SB-0137** A receiver SHALL treat a signed object whose `x5t#S256` is well formed but is not the thumbprint of the first certificate in `x5c` as failing the certificate check.\
*Source: design 6.15; TS-4; decision 0031, 0048* · *Verified by: TV-CI-020, TV-ENV-004, TV-ENV-012*

**SB-0138** A receiver SHALL refuse as malformed a signed object whose header carries `crit`, `b64`, `jku`, `jwk` or `x5u`, since the signing key comes only from the first certificate of `x5c`.\
*Source: design 6.15; TS-4; decision 0031* · *Verified by: TV-ENV-016, TV-ENV-017, TV-ENV-018, TV-ENV-019, TV-ENV-020*

**SB-5101** A receiver SHALL refuse as malformed a signed object whose `x5c` or `x5t#S256` is missing or is not encoded as SB-0134 and SB-0136 say, before it looks at any certificate.\
*Source: design 6.15, 2.35, 2.36; TS-4; decision 0048* · *Verified by: TV-ENV-024, TV-ENV-025, TV-ENV-026, TV-ENV-027*

**SB-5102** A receiver SHALL refuse as malformed, as it reads it and before any other check of its content, that of its `sb_ver` included, a signed object in which one JSON object of the header or of the claims, at any depth, holds the same member name twice, and read nothing from it, its `jti` included, rather than choose between the two values.\
*Source: decision 0066* · *Verified by: TV-ENV-029, TV-ENV-030, TV-ENV-031, TV-ENV-032, TV-ENV-033, TV-ENV-034, TV-ENV-035*

One order settles which refusal wins when a message fails in two ways, format before meaning: a part that cannot be read as what it should be is malformed, and a check of meaning reads only a part that passed its format. A header that fails its schema, a certificate member included, is refused before any certificate is judged; an `sb_ver` that fails its own schema is malformed; and an `sb_ver` that passes its schema and names a core major, or a profile’s major, the receiver does not support is refused `unsupported-version`, whatever else in the message fails.

**SB-0139** A sender SHALL give every message and every authorization it signs a new `jti`, a random UUID written in lowercase.\
*Source: design 6.16, 3.5, 15.1; TS-5; decision 0001, 0018* · *Verified by: TV-ENV-013, TV-ENV-014*

**SB-0140** A data client SHALL give every query the claims `iss`, `aud`, `iat`, `exp` exactly 30 s (P-04) after `iat`, `jti`, `sb_ver`, optionally `cycle_id`, its authorization chain by value, and the query itself.\
*Source: design 6.16; S6.2; TS-5, AU-5, AU-9, RQ-13; decision 0009* · *Verified by: not testable by vector (a sender’s duty; SB-0634 tests the refusal)*

**SB-0141** A data client SHALL act for exactly one state entity in each request.\
*Source: design 6.17, 1.17; S6.2; AC-5* · *Verified by: not testable by vector (whom a client serves)*

**SB-0142** A data client SHALL carry in one request every credential, from every state, that the entity it acts for holds for the area it asks about, except those whose authority’s data-client list does not allow the OIS (SB-0406), and, of each series, only the newest valid authorization, never two of one series.\
*Source: design 6.17, 1.17; S6.2; AU-9; decision 0042, 0055* · *Verified by: not testable by vector (a property of the client’s requests)*

**SB-0143** A sender SHALL write every hash claim as the unpadded base64url of the SHA-256 of the exact bytes of the compact JWS it names, or of the file, for the boundary map.\
*Source: design 6.18; S6.14; TS-7* · *Verified by: TV-AQ-094*

**SB-0144** A sender SHALL write every envelope time as a JWT NumericDate in whole seconds, UTC.\
*Source: design 6.19, 1.35; DF-5; decision 0001* · *Verified by: TV-ENV-015, TV-ENV-021*

V0 uses no trusted timestamps (RFC 3161), no OAuth flows and no end-to-end encryption: signed times and synchronized clocks are enough, and TLS protects the exchange.

## Freshness and replay

**SB-0150** A receiver SHALL refuse a message whose `iat` is more than 30 s (P-01) from its own clock.\
*Source: design 6.21; S6.6; TS-6, TM-4; decision 0009* · *Verified by: TV-AQ-007, TV-CI-010, TV-CI-011, TV-CI-012, TV-CI-107, TV-CI-108, TV-CI-109*

**SB-0151** A receiver SHALL keep for 65 s (P-05) the `jti` of every query once it passes the rate and cost limits of gate 6 (SB-0648, SB-0713), of every check-in once it passes the per-OIS limit (SB-0560), a check-out once its signature validates, and of every fault report it accepts, and refuse such a message whose `jti` it holds.\
*Source: design 6.21; S6.6; TS-6; decision 0009, 0066* · *Verified by: TV-AQ-009, TV-AQ-064, TV-CI-013, TV-CI-014, TV-ERR-008*

**SB-0152** A receiver SHALL check an answer, a receipt or a signed error by its binding to the message it answers, in place of the replay cache, and a signed error besides as the answer or receipt it stands in for: its signature and certificate, its audience, its time, its signer and the endpoint it came from.\
*Source: design 6.21, 6.71; decision 0009, 0049* · *Verified by: TV-AQ-107, TV-AQ-108, TV-AQ-109, TV-AQ-110, TV-AQ-124, TV-AQ-125, TV-AQ-126, TV-AQ-127, TV-AQ-176, TV-CI-111, TV-CI-112, TV-CI-113, TV-CI-114, TV-CI-115*

**SB-0153** A receiver SHALL allow 30 s (P-01) of leeway when it checks the `nbf` and `exp` of certificates, authorizations, compliance certificates and lists, whose `iat` it does not test.\
*Source: design 2.39, 3.41, 6.21; decision 0009, 0066* · *Verified by: TV-AQ-046, TV-AQ-047, TV-AQ-048, TV-AQ-049, TV-LIST-021, TV-LIST-022*

**SB-0154** A sender SHALL make every retry a new message, with a new `jti` and `iat`.\
*Source: design 6.22; TS-6, SD9-4* · *Verified by: not testable by vector (a property of several messages)*

An HTTP library that resends a POST by itself breaks this rule: the resent bytes are a replay, refused 401 `unauthenticated` of class Stop, and the sender then keeps away from that OIS for up to an hour (SB-0920).

**SB-0155** A participant SHALL keep its clock within 5 s (P-02) of UTC, 99 % (P-03) of the time.\
*Source: design 6.23; S6.6; TM-4* · *Verified by: not testable by vector (an operating condition)*

## Worked example

This example is informative. It is the area query that Client V sends OIS X in the example of [section 0](00-introduction.md#the-example-used-throughout), taken apart ([claims](examples/sb-area-query/client-v-two-regions.claims.json), [JWS](examples/sb-area-query/client-v-two-regions.jws)).

| Part | Member | In the example | What it is for |
| --- | --- | --- | --- |
| Header | `typ` | `sb-area-query+jwt` | The kind of object, so that nothing signed for one use passes for another |
| Header | `alg` | `ES256` | The signature algorithm, one of the two allowed |
| Header | `x5c` | Client V’s certificate, then that of State A’s issuing CA | The signer’s chain, so that OIS X verifies with no lookup |
| Header | `x5t#S256` | The SHA-256 of Client V’s certificate | Ties the header to the first certificate of the chain |
| Claims | `iss` | `urn:sb:test:client-v` | Who signs |
| Claims | `aud` | `urn:sb:test:ois-x` | The one receiver it is for: another OIS refuses it |
| Claims | `iat`, `exp` | 14:00:00 and 14:00:30 UTC | When it was signed, and the end of its 30 s life |
| Claims | `jti` | A new random UUID | Its own ID, which OIS X records against replay and which the answer names |
| Claims | `sb_ver` | Core 0.0 | The version it is written in |
| Claims | `authorizations` | Credential C1 and delegation D1 | The chain, carried by value ([section 3](03-authorization.md)) |
| Claims | `query` | Regions XAAA and XAAC, positions and cooperative zones | The question itself ([section 6](06-area-query.md)) |

**Freshness and replay, on the clock.** OIS X receives the query at 14:00:02 by its own clock. Its `iat` is within 30 s of that, so its time passes. OIS X has not seen its `jti`, so it is no replay, and OIS X keeps the `jti` for 65 s.

| What arrives | What OIS X does | Vector |
| --- | --- | --- |
| The same bytes again, 40 s later | Refuses them as a replay, with an unsigned 401 `unauthenticated` that does not say why | TV-AQ-009 |
| A query whose `iat` is 31 s before OIS X’s clock | Refuses it with an unsigned 401 `clock-skew` that gives OIS X’s time | TV-AQ-007 |
| A query whose `exp` is not its `iat` plus 30 s | Refuses it with an unsigned 400 `malformed` | TV-AQ-008 |
| A query whose `aud` names another OIS | Refuses it with an unsigned 401 `unauthenticated` | TV-AQ-006 |
| A query signed with an algorithm off the allow-list, such as ES512 | Refuses it with an unsigned 400 `malformed` | TV-ENV-007 |
| A query whose `x5c` also carries the root | Accepts it, and builds the path from the first certificate | TV-ENV-009 |

A client that gets no answer signs a new query, with a new `jti` and a new `iat`. It never sends the old bytes again.

## Design rules kept informative

| Design rule | Why |
| --- | --- |
| 1.1, 1.2, 1.3, 1.4, 1.5 | The design’s scope and its own history; this specification’s scope is in section 0 |
| 1.8 | Identity certificates follow Doc 10169, ICAO’s reference certificate policy: section 2 states the profile and the check |
| 1.9, 1.10 | The payload kinds and the flight ID belong to the payload formats |
| 1.11, 1.12, 1.16, 1.21 | Definitions of the roles, in the table above |
| 1.13, 1.14, 1.15 | One OIS per operator, the operators a check-in names, and the alert when two OISs claim one operator: section 5 states them with the check-in |
| 1.19 | A chain has one or two links: section 3 states the chain check, and SB-0651 applies it |
| 1.20 | Answers may be passed on unchanged and verified by anyone: section 15 states it |
| 1.22, 1.23, 1.24, 1.25, 1.26, 1.27 | What V0 standardizes on each interface, in the table above |
| 1.31, 1.32 | Notes on participant IDs, below SB-0110; for a data client, decision 0042 reverses 1.31 (SB-0509) |
| 1.34 | Conventions of the design document’s examples; decision 0028 rewrites what it says of the trial coordinator |
| 1.36, 1.37, 1.38, 1.39, 1.41, 1.42, 1.43, 1.44 | The split between the protocol and the payload formats, which section 16 states (decision 0068) |
| 6.12 | No OAuth flows and no end-to-end encryption: a statement of what V0 leaves out |
