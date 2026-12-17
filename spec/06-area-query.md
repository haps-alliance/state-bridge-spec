# 6. The area query

*Normative. Working draft for discussion.*

## Purpose

A data client asks one Operator Information Server (OIS) for the latest positions and cooperative zones inside an area. The OIS turns strangers away at five cheap gates before it touches any authorization or flight data, checks the authorization chains the request carries, and answers only within what the state granted. Its signed answer states the area it applied and everything it dropped, so the client can check it and keep it as evidence.

The rules every message follows, such as transport, the signed envelope, times, freshness and replay, are in [section 1](01-architecture.md#the-signed-envelope). This section adds what is particular to the area query.

## The concepts

| Concept | In plain words |
| --- | --- |
| Gate | One of the seven checks an OIS runs on a request, cheapest first. A request stops at the first gate it fails. |
| Unsigned and signed refusals | Until gate 5 the OIS does not know who is asking, so its refusals are unsigned and say little. From gate 6 on they are signed and specific. |
| Request item | One entry of what a query asks for: a named region, or a polygon. |
| Chain | The authorizations a query carries: a credential, and its delegation when the client is a third party ([section 3](03-authorization.md)). |
| Area applied | What the OIS answers for: the request items, each kept, partly outside or dropped, within what the valid chains allow. The answer states it, so that the client can rerun it. |
| Selection | The flights whose latest position passes the area tests, and the cooperative zones that reach into the area, returned whole. |
| Warning | What an answer gives for each thing it dropped: a region, an authorization, or the flights over the cap of 2,000. Nothing is dropped silently. |
| Anomaly | A difference the client finds when it reruns the answer: a flight that does not belong, or an item dropped that its chains would keep. It may lead to a fault report. |
| Tolerance | The 0.25 NM the client allows when it reruns the area tests, so that rounding never makes an honest flight an anomaly. |

## The flow

```mermaid
flowchart LR
    Q1[Who is asking: gates 1 to 5. A stranger is refused, unsigned, at the cost of one certificate check and one signature]
    Q2[What may it see: gates 6 and 7. The cost limits and the authorization chains, a refusal being signed]
    Q3[What lies in the area: the area applied, then the flights and the cooperative zones selected]
    Q4[Is the answer right: the client verifies the signed answer and reruns the area tests]
    Q1 --> Q2 --> Q3 --> Q4
```

*Figure: The area query in four questions. The two figures that follow give the exchange and the gates in full.*

```mermaid
sequenceDiagram
    participant C as Data client
    participant O as OIS
    Note over C: Pick an OIS whose check-in lease is valid, and its endpoint
    Note over C: Build the claims, sign them, chain in x5c
    C->>O: POST area-queries, signed
    Note over O: Gate 1, size and per-address rate
    Note over O: Gate 2, format, version, claims, audience, time, boundary map, replay, the first failure reported
    Note over O: Gate 3, issuer on a data-client list or entity client list
    Note over O: Gate 4, client certificate
    Note over O: Gate 5, request signature, then one log row for each request that passes it, refused or answered
    opt Gates 1 to 5 fail
        O-->>C: 400, 401, 413 or 429, unsigned
    end
    Note over O: Gate 6, cost limits, then record the request ID, then test that polygon edges do not cross
    Note over O: Gate 7, authorization chains
    Note over O: Area applied, trim and warn
    opt Gate 6, gate 7 or the area applied fails
        O-->>C: 400, 403 or 413 signed, or 429 unsigned
    end
    Note over O: Select flights and cooperative zones, sign the answer
    O-->>C: 200 with the answer, signed
    Note over C: Read the answer, then verify signature, signer and binding, the first failure reported
    Note over C: Check the content, 0.25 NM tolerance
    Note over C: Keep the pair, show the data, poll again in 5 s or more
```

*Figure: The area query, flow SD-6.*

## Walk-through

Before the first query, three things are in place. The client holds a signing certificate and its authorization chain: a credential from a state authority to its state entity, and the entity’s delegation when the client is a third party. Both sides hold current copies of the published lists ([section 5](05-lists-and-check-in.md)): the OIS, those of each state it serves; the client, those of each state that lists it, and the statement of each state whose credentials it carries. And the OIS has checked in with the client, giving its endpoints and the operators it answers for.

1. **The client picks the OIS and its endpoint.** It asks only an OIS whose check-in lease covers the airspace, at the first endpoint of that check-in. With no OIS checked in, there is nothing to ask, and that is normal.
2. **The client builds and signs the request.** The request names the area: named regions, each as its own shape, or polygons, or the wildcard `all`. It says whether it wants positions, cooperative zones or both. It carries the authorization chain by value, and is bound to this OIS by its audience.
3. **Gate 1** turns away bodies over 2,048 kB and addresses sending too fast, before anything is parsed.
4. **Gate 2** reads the request without verifying it: its header, with its type, algorithm and certificate members, its version, audience, time, request ID and boundary-map version, and its claims against their schema. A part that cannot be read as what it should be is refused `malformed`; only what was read is then judged by its meaning. When several things are wrong, the OIS reports the first in the fixed order of SB-0624.
5. **Gate 3** looks the issuer up on the data-client lists and entity client lists, any of which may name it: a lookup, no cryptography.
6. **Gate 4** checks the client’s certificate: its path to an anchor of the state the client’s ID names, usage, validity, revocation, level, and that it names the issuer, as at least one list that names the client accepts.
7. **Gate 5** verifies the signature. Until here, every refusal is unsigned and terse: the OIS does not yet know who is asking.
8. **Gate 6** applies the client’s cost limits: one area query every 5 s, and at most 64 credentials, 50 regions or 1,000 vertices. Only then does the OIS record the request ID against replay, and then test that no polygon’s edges cross, a refusal that is signed.
9. **Gate 7** checks each authorization chain, and counts a chain only for a client that the chain’s state lists. Invalid links become warnings; with no valid chain left, the refusal is signed.
10. **The OIS works out the area applied.** It keeps what the request asks for within what the chains allow, cut to what each authority’s own statement lets it grant where the common map assigns the region to that authority’s state, and states the result as an expression the client can rerun, with the boundary-map version of each chain.
11. **The OIS selects** the airborne flights whose latest position passes the area tests, and the cooperative zones, current or superseded, that reach into the area, whole.
12. **The OIS signs the answer**, bound to the request by its ID and hash. It logs one light row for every request that passes gate 5, a refused one included (SB-0687).
13. **The client reads the answer, then verifies it.** It first checks that the answer is the message expected, and discards it whole, and reports it, when it is not. Then come the signature, that the signer is the OIS that checked in, and the binding to its request. The first failure names the fault report (SB-5616).
14. **The client checks the content**, rerunning each chain against the statement of the state authority that issued its credential, in the version the chain names, allowing 0.25 NM for rounding, and drops what fails as an anomaly, with a fault report to the OIS. Where the client holds another copy of a list than the answer names, it applies its own copy, fetches the list when the answer’s is the newer, and reports no fault that the difference explains (SB-5620).
15. **The client keeps** the signed request and answer, shows the data with its ages and gaps, and polls again no sooner than 5 s later.

```mermaid
flowchart TB
    R[A request arrives]
    subgraph U[Refused unsigned: the OIS does not yet know who is asking]
        G1[Gate 1: size and per-address rate. Fails: 413 or 429]
        G2[Gate 2: format, version, claims, audience, time, boundary map, replay. Fails: 400 or 401]
        G3[Gate 3: issuer on a data-client list or entity client list. Fails: 401]
        G4[Gate 4: client certificate. Fails: 401]
        G5[Gate 5: signature. Fails: 401]
    end
    subgraph S[Refused signed, except 429]
        G6[Gate 6: cost limits, then the request ID recorded, then crossing polygon edges. Fails: 429 unsigned, 413, or 400]
        G7[Gate 7: authorization chains. Fails: 403]
    end
    A[Area applied and selection, then the signed answer]
    LG[One light row in the log for every request that passes gate 5, refused or answered]
    R --> G1 --> G2 --> G3 --> G4 --> G5 --> G6 --> G7 --> A
    G5 -.-> LG
```

*Figure: The seven gates, cheapest first. A stranger costs at most one certificate check and one signature verification.*

## Worked example

This example is informative. It uses the cast of [section 0](00-introduction.md#the-example-used-throughout), at 14:00 UTC on 2 November 2026. Client V carries credential C1 and delegation D1, a chain that allows positions in regions XAAA and XAAB ([section 3](03-authorization.md#worked-example)).

**The query.** Client V asks OIS X for two regions, XAAA and XAAC, with positions and cooperative zones ([claims](examples/sb-area-query/client-v-two-regions.claims.json)).

**Through the gates.**

| Gate | What OIS X checks | In the example |
| --- | --- | --- |
| 1 | Size and rate | A few kilobytes, far under the cap of 2,048 kB |
| 2 | Format, version, audience, time, boundary map, replay | The type and algorithm are right, the version is core 0.0, and `aud` is OIS X. The query was signed at 14:00:00 and arrives within 30 s. Its boundary-map version, `bm-1`, is one that State A’s statement pins. Its request ID is new |
| 3 | The issuer on a list | State A’s data-client list names Client V |
| 4 | The certificate | Client V’s certificate passes the check of [section 2](02-identity.md#worked-example) |
| 5 | The signature | It verifies. From here on, OIS X logs the request, and signs what it refuses |
| 6 | Cost limits | This is the first area query from Client V in 5 s, with one credential, two regions and no polygon |
| 7 | The chains | C1 and D1 form one valid chain, and State A lists Client V |

**The area applied.**

| Request item | Status | Why |
| --- | --- | --- |
| XAAA | Kept | The chain grants it by name in both links |
| XAAC | Dropped, `outside-authorization` | C1 names it but D1 does not, so no chain grants it |

**The selection.**

| What OIS X holds | Where it is | Returned |
| --- | --- | --- |
| Flight F1, of Operator A | 1.0° N, 1.0° E, in XAAA | Yes, tagged with C1 |
| Flight F2, of Operator A | 2.5° N, 1.0° E, in XAAC, 30 NM north of XAAA | No: it lies outside the one item kept |
| Flight F3, of Operator A | 3.7° N, 1.0° E, in XAAC | No, for the same reason |
| Flight F4, of Operator B | 1.0° N, 2.4° E, in XAAB | No: the chain allows XAAB, but the query did not ask for it |
| Cooperative zone CA1, of flight F1 | From XAAA north into XAAC | Yes, whole, with `extends_beyond` true |
| Cooperative zone CA2, of flight F3 | In XAAC | No: it does not reach XAAA |

**The answer.** OIS X signs a 200. It states the area applied, gives one `region-dropped` warning for XAAC, reports Operator A complete and Operator B incomplete since 13:48, names the lists it relied on, and suggests the next poll. Client V verifies the signature, the signer and the binding to its request. It then reruns the area tests against State A’s statement, with 0.25 NM of tolerance, and finds nothing wrong. It keeps the signed pair, and shows flight F1, cooperative zone CA1 reaching north beyond what it may see, region XAAC as outside its rights, and Operator B as incomplete since 13:48. Vector TV-AQ-018 is this query and its answer.

**What changes the answer.** Each row changes one thing, and names the vector that tests it.

| What changes | What happens | Vector |
| --- | --- | --- |
| The body is over 2,048 kB | OIS X refuses at gate 1, before parsing, with an unsigned 413 | TV-AQ-002 |
| Client V is on no data-client list | OIS X refuses at gate 3, with an unsigned 401 `unauthenticated` | TV-AQ-011 |
| The signature does not verify, and the credential is revoked too | Gate 5 refuses first, unsigned, so a stranger learns nothing of the chain | TV-AQ-021 |
| A second query comes 3 s after the last one | OIS X refuses with an unsigned 429 and a `Retry-After` | TV-AQ-015 |
| The query names 51 regions | OIS X refuses with a signed 413 `too-complex` | TV-AQ-016 |
| The only chain grants identification, not positions | OIS X refuses with a signed 403 `scope-not-granted` | TV-AQ-019 |
| Nothing asked for lies within what the chain allows | OIS X refuses with a signed 403 `area-outside-scope` | TV-AQ-020 |
| 2,001 flights pass the tests | The answer holds 2,000, is marked truncated, and its warning counts 1 flight left out | TV-AQ-022 |
| The query is the wildcard `all`, with chains of two states | OIS X returns the flights under either chain, each tagged with its own root credential | TV-AQ-066 |
| An answer holds a flight 0.17 NM outside the area applied | Client V keeps it: it is within the tolerance | TV-AQ-023 |
| An answer holds a flight 0.37 NM outside the area applied | Client V drops it as an anomaly, and sends OIS X a fault report | TV-AQ-024 |

## Requirements

### Sending a query

**SB-0600** A data client SHALL send an area query only to an OIS whose check-in lease is valid for the airspace it asks about.\
*Source: design 6.69; S6.1; DI-7, DI-14* · *Verified by: not testable by vector (a data client’s choice of whom to ask; no receiver rule refuses a query from a client whose lease is not valid)*

**SB-0601** A data client SHALL send an area query to the OIS’s current endpoint: at first the first one its check-in gives, and after a failed poll the next one, as section 8 sets out (SB-0806).\
*Source: design 6.69, 6.70, 8.8, 8.9, 11.14; S6.1, S6.4; LF-5* · *Verified by: not testable by vector (the client’s choice of endpoint over time)*

**SB-0602** A data client SHALL send each OIS a request of its own, with that OIS’s participant ID as `aud`.\
*Source: design 6.32; RQ-13* · *Verified by: not testable by vector (a sender’s duty; SB-0632 tests the refusal)*

**SB-0603** A data client SHALL give the requests of one polling cycle, when it gives them a `cycle_id`, the same one: a new UUID for each cycle.\
*Source: design 6.32; RQ-13, SD8-6* · *Verified by: not testable by vector (a property of several requests)*

**SB-0604** A data client SHALL name the boundary-map version, in `boundary_map`, in every area query that holds a named region.\
*Source: design 6.26; RQ-14; decision 0006* · *Verified by: TV-AQ-054*

**SB-0605** A data client SHALL NOT send an area query carrying more than 64 credentials (P-17), 50 named regions (P-24) or 1,000 polygon vertices in all (P-25).\
*Source: design 6.27, 6.39; RQ-4, AU-9* · *Verified by: not testable by vector (a sender’s duty; SB-0647 tests the refusal)*

**SB-0606** A data client SHALL send area queries whose claims are valid against [the area-query schema](schemas/messages/area-query.json).\
*Source: design 6.24, 6.28, 6.29; RQ-3, RQ-6, RQ-8; decision 0007* · *Verified by: TV-AQ-054, TV-AQ-055*

**SB-0607** A data client SHALL state an altitude band, when it sends one, in barometric altitudes in both bounds, the lower not above the upper.\
*Source: decision 0061* · *Verified by: TV-AQ-149*

### What a query asks

**SB-0610** The OIS SHALL read a named region of a request as that region’s own shape in the boundary-map file of the request’s version, with no buffer, and a polygon exactly as drawn.\
*Source: design 6.24, 6.47; RQ-3, SD6-2; decision 0006, 0056* · *Verified by: TV-AQ-001*

**SB-0611** The OIS SHALL read the wildcard `all` as everything the valid chains allow, their union, with every named region of the chains taken as its own shape.\
*Source: design 6.24; RQ-3; decision 0056* · *Verified by: TV-AQ-066*

**SB-0612** The OIS SHALL apply a request’s altitude band (`vertical`) as a filter of its own, besides any vertical limits of the chains: a flight passes it when either of its position’s two altitudes, the barometric or the geometric, lies within it, the band’s numbers compared with each as they stand, and a cooperative zone passes it as SB-0674 sets out.\
*Source: design 6.25, 6.58; RQ-3, SD6-8, CK-9; decision 0008, 0061* · *Verified by: TV-AQ-067, TV-AQ-068, TV-AQ-129, TV-AQ-150, TV-AQ-151, TV-AQ-152, TV-AQ-156, TV-AQ-179, TV-AQ-180*

**SB-0613** The OIS SHALL return positions only when the request asks for them, and cooperative zones only when it asks for them.\
*Source: design 6.28; RQ-6; decision 0007, 0045, 0047* · *Verified by: TV-AQ-069, TV-AQ-070*

**SB-0614** The OIS SHALL treat a request’s `flight_ids` and `zone_ids` filters as a union: it returns the flights named, and the flights of the cooperative zones named, that pass the area tests.\
*Source: design 6.29, 6.55; RQ-8; decision 0007* · *Verified by: TV-AQ-071, TV-AQ-072*

**SB-0615** The OIS SHALL return, under a `zone_ids` filter, only the cooperative zones named, and under a `flight_ids` filter alone, only the cooperative zones covering a flight named.\
*Source: design 6.29, 6.56; RQ-8; decision 0007* · *Verified by: TV-AQ-071, TV-AQ-072*

**SB-0616** The OIS SHALL NOT let a request’s `label` change any decision it takes on the request.\
*Source: design 6.30; RQ-10* · *Verified by: TV-AQ-073*

**SB-0617** The OIS SHALL answer with the latest known position of each selected flight still airborne, however old that position is.\
*Source: design 6.31; RQ-5, RQ-12* · *Verified by: TV-AQ-001*

**SB-0618** The OIS SHALL NOT act on a request’s `cycle_id` beyond recording it.\
*Source: design 6.32; RQ-13, SD8-6* · *Verified by: not testable by vector (an absence of effect over several requests)*

**SB-0619** The OIS SHALL NOT return identification in an answer to an area query.\
*Source: design 6.11, 6.28; RQ-9, SD7-7, CK-6, CK-8* · *Verified by: not testable by vector (an OIS’s duty; the answer schema leaves a field it does not name to be ignored, so no client rule refuses an answer that carries identification)*

### The order of the gates

**SB-0620** The OIS SHALL check a request through gates 1 to 7 in their order, stop at the first gate that fails, and work out the area applied only once all seven pass.\
*Source: design 6.33; S6.5, S6.6, S6.7, S6.8, S6.9, S6.10, S6.11; CK-1, TS-12* · *Verified by: TV-AQ-021, TV-AQ-063, TV-ERR-012, TV-PKI-010, TV-PKI-014*

**SB-0621** The OIS MAY apply the two checks of gate 1 in either order, a request that fails both getting either refusal, and run the checks of gates 2 and 3 in any order among themselves, all before the signature of gate 5, with its replay lookup last when it runs on several servers.\
*Source: design 6.36; SD6-1; decision 0066* · *Verified by: TV-AQ-190*

**SB-0622** The OIS SHALL answer a refusal at gates 1 to 5 with an unsigned `application/problem+json` body that carries the HTTP status, one code and a title, plus its supported versions for `unsupported-version` and its time for `clock-skew`, and nothing more ([section 9](09-errors.md)).\
*Source: design 6.45, 9.3, 9.4; S6.6, S6.7, S6.8, S6.9; SD6-6, SD9-1, SD9-2, TS-8* · *Verified by: TV-AQ-002, TV-AQ-003, TV-AQ-006, TV-AQ-011, TV-AQ-014, TV-ENV-006, TV-ENV-007, TV-ENV-029, TV-ENV-030, TV-ENV-031, TV-ENV-035, TV-VER-005, TV-VER-020*

**SB-0623** The OIS SHALL sign every refusal from gate 6 on, except a 429 or a 503, bind it to the request by its ID and hash, and give it a specific code.\
*Source: design 6.45; S6.10, S6.11, S6.12; SD6-6, SD9-1, CK-12, RS-5, RS-6* · *Verified by: TV-AQ-016, TV-AQ-017, TV-AQ-019, TV-AQ-020, TV-AQ-062*

**SB-0624** The OIS SHALL answer a request that fails more than one check of gates 2 and 3 with the first failure in this order: the header’s format and `typ`, the `sb_ver`, the claims against their schema, the audience, `iat`, then `exp` against `iat` and against the clock, the boundary-map version and the regions, the polygons and the altitude band, the replay lookup, and the issuer’s listing.\
*Source: design 6.33, 6.36; SD6-1; decision 0055* · *Verified by: TV-AQ-135, TV-AQ-136, TV-AQ-137, TV-ENV-035, TV-ID-060*

### Gate 1: size and rate, before parsing

**SB-0625** The OIS SHALL refuse a request whose body exceeds 2,048 kB (P-48) with 413 `request-too-large`, before parsing it.\
*Source: design 6.34; S6.5; TS-12, CK-1; decision 0053, 0062* · *Verified by: TV-AQ-002, TV-AQ-112, TV-AQ-113, TV-AQ-160, TV-AQ-190*

**SB-0626** The OIS SHALL refuse a request from a network address over the OIS’s per-address rate limit with 429 `rate-limited` and a `Retry-After` header, before parsing it.\
*Source: design 6.34; S6.5; TS-12, CK-1* · *Verified by: TV-AQ-050, TV-AQ-190*

### Gate 2: reading the request without verifying it

**SB-0628** The OIS SHALL refuse with 400 `malformed` a body that is not a compact JWS whose header and claims are JSON objects in UTF-8.\
*Source: design 6.35, 6.8; S6.6; TS-3, DF-4* · *Verified by: TV-AQ-051, TV-AQ-052, TV-AQ-053, TV-ENV-029, TV-ENV-030, TV-ENV-031*

**SB-0629** The OIS SHALL refuse with 400 `malformed` a request whose header `typ` is not `sb-area-query+jwt`.\
*Source: design 6.35, 6.13; S6.6; SD6-10* · *Verified by: TV-AQ-003, TV-AQ-136, TV-ID-060*

**SB-0630** The OIS SHALL refuse with 400 `malformed` a request whose header `alg` is not on the allow-list of [section 1](01-architecture.md#the-signed-envelope).\
*Source: design 6.35, 6.14; S6.6; PK-6* · *Verified by: TV-AQ-004, TV-ENV-006, TV-ENV-007*

**SB-5614** The OIS SHALL refuse with 400 `malformed` a request whose `x5c` or `x5t#S256` is missing or is not encoded as SB-0134 and SB-0136 say; a thumbprint that is well formed but is not the first certificate’s is a certificate failure at gate 4 (SB-0137, SB-0641).\
*Source: design 6.35, 6.15, 2.35, 2.36; S6.6; TS-4; decision 0048* · *Verified by: TV-ENV-024, TV-ENV-025, TV-ENV-026, TV-ENV-027*

**SB-0631** The OIS SHALL refuse with 400 `unsupported-version`, listing the versions it supports, a request with a well-formed header and a well-formed `sb_ver` that names a core major, or a profile’s major, it does not support, whatever else in its claims fails their schema (SB-0624).\
*Source: design 6.35, 13.15; S6.6, S13.7; VT-1; decision 0010, 0048, 0052, 0055* · *Verified by: TV-AQ-005, TV-AQ-114, TV-AQ-136, TV-VER-011, TV-VER-014, TV-VER-016*

**SB-0632** The OIS SHALL refuse with 401 `unauthenticated` a request whose `aud` is not its own participant ID.\
*Source: design 6.35, 9.5; S6.6; CK-12* · *Verified by: TV-AQ-006, TV-AQ-135*

**SB-0633** The OIS SHALL refuse with 401 `clock-skew`, giving its own time, a request whose `iat` is more than 30 s (P-01) from its clock, or whose `exp` is more than 30 s before its clock.\
*Source: design 6.21, 6.35; S6.6; TS-6, TM-4* · *Verified by: TV-AQ-007, TV-AQ-135, TV-AQ-137*

**SB-0634** The OIS SHALL refuse with 400 `malformed` a request whose `exp` is not exactly its `iat` plus 30 s (P-04).\
*Source: design 6.16, 6.21, 6.35; S6.6; TS-5; decision 0009* · *Verified by: TV-AQ-008, TV-AQ-137*

**SB-0635** The OIS SHALL refuse with 401 `unauthenticated` a request whose `jti` it has recorded in the last 65 s (P-05), with a lookup that records nothing.\
*Source: design 6.21, 6.35, 6.39; S6.6; TS-6* · *Verified by: TV-AQ-009, TV-AQ-064, TV-AQ-065*

**SB-0636** The OIS SHALL refuse with 400 `malformed` a request that names a boundary-map version that no authority statement it holds pins at a hash it configured (SB-0536).\
*Source: design 6.35, 5.10; S6.6; DI-12, RQ-14; decision 0006, 0028, 0044* · *Verified by: TV-AQ-010*

**SB-0637** The OIS SHALL refuse with 400 `malformed`, except as SB-0631 says, a request whose claims are not valid against [the area-query schema](schemas/messages/area-query.json), its `sb_ver` included, or whose altitude band is not barometric in both bounds or has a lower limit above its upper one.\
*Source: design 6.24–6.29, 6.35; S6.6; RQ-6; decision 0007, 0048, 0055, 0061* · *Verified by: TV-AQ-054, TV-AQ-055, TV-AQ-056, TV-AQ-057, TV-AQ-115, TV-AQ-149, TV-ENV-013, TV-ENV-014, TV-ENV-015*

**SB-0638** The OIS SHALL refuse with 400 `malformed` a request holding a polygon with fewer than three vertices, a repeated vertex, or a last vertex equal to its first.\
*Source: design 6.53, 6.35; DF-3, SD6-4; decision 0030* · *Verified by: TV-AQ-059, TV-AQ-060, TV-AQ-061*

**SB-0639** The OIS SHALL refuse with 400 `malformed` a request naming a region that the boundary-map file of its version does not hold.\
*Source: design 6.24, 6.35; RQ-3; decision 0006, 0030* · *Verified by: TV-AQ-058*

### Gates 3 to 5: who is asking

**SB-0640** The OIS SHALL refuse with 401 `unauthenticated` a request whose `iss` is on none of the data-client lists and entity client lists it holds.\
*Source: design 6.36; S6.7; TS-12, DI-5, CK-11, SD6-1; decision 0043, 0065* · *Verified by: TV-AQ-011, TV-AQ-030, TV-AQ-086, TV-AQ-185, TV-ERR-009, TV-PKI-014*

**SB-0641** The OIS SHALL refuse with 401 `unauthenticated`, before verifying the signature, a request whose signing certificate fails the certificate check of [section 2](02-identity.md): a path to a trust anchor, in date, not revoked, for message signing only, at the level and through a CA of at least one list that names the client (SB-0517), under the anchors of the state its ID names, and naming `iss` as its one participant ID.\
*Source: design 6.37, 2.38, 2.39, 2.40, 2.41, 2.42, 2.43; S6.8; PK-1, PK-10, PK-14, CK-13, SD5-9, SD6-1; decision 0041, 0042, 0043, 0054* · *Verified by: TV-AQ-012, TV-AQ-013, TV-AQ-031, TV-AQ-032, TV-AQ-086, TV-AQ-087, TV-AQ-116, TV-AQ-132, TV-ENV-011, TV-ENV-012, TV-ERR-010, TV-PKI-001, TV-PKI-004, TV-PKI-005, TV-PKI-006, TV-PKI-007, TV-PKI-008, TV-PKI-009, TV-PKI-010, TV-PKI-011, TV-PKI-013, TV-PKI-015, TV-PKI-016, TV-PKI-024, TV-PKI-031*

**SB-0642** The OIS SHALL refuse with 401 `unauthenticated` a request whose signature does not verify with the public key of the first certificate in `x5c`.\
*Source: design 6.38; S6.9; CK-1* · *Verified by: TV-AQ-014, TV-ENV-008, TV-ERR-011, TV-ERR-017, TV-ERR-028*

**SB-0643** The OIS MAY cache the result of a certificate check by the certificate’s SHA-256 until the certificate expires, the next revocation list or CRL it relies on arrives, or a CRL it relied on is more than 24 h (P-08) past its next update (SB-0250), whichever comes first.\
*Source: design 6.37, 6.44; S6.8; CK-13; decision 0059* · *Verified by: not testable by vector (a permission)*

### Gate 6: the client’s cost limits

**SB-0645** The OIS SHALL refuse with 429 `rate-limited`, unsigned and with a `Retry-After` header, an area query that comes less than 5 s (P-32) after the previous area query from the same client that passed gate 5 and that it did not refuse for rate.\
*Source: design 6.39, 6.76, 6.40; S6.10; TS-12, TM-2; decision 0055* · *Verified by: TV-AQ-015, TV-AQ-191*

**SB-0646** The OIS SHALL count a request against its client’s rate limit only once the request has passed gates 1 to 5.\
*Source: design 6.40; S6.8, S6.10; TS-12, SD6-1* · *Verified by: TV-AQ-063*

**SB-0647** The OIS SHALL refuse with a signed 413 `too-complex` a request that passes the rate limit of SB-0645 and carries more than 64 credentials (P-17), 50 named regions (P-24) or 1,000 polygon vertices in all (P-25), an authorization counting as a credential when it carries no `parent` or cannot be read.\
*Source: design 6.39; S6.10; RQ-4, AU-9, SD6-6; decision 0053, 0066* · *Verified by: TV-AQ-016, TV-AQ-112, TV-AQ-113, TV-AQ-191, TV-AQ-192, TV-ERR-018*

**SB-0648** The OIS SHALL record a request’s `jti` against replay once the request passes the rate and cost limits of gate 6, and keep it for 65 s (P-05).\
*Source: design 6.39, 6.21; S6.10; TS-6; decision 0066* · *Verified by: TV-AQ-009, TV-AQ-064, TV-AQ-065*

**SB-0649** The OIS SHALL refuse with a signed 400 `malformed`, at the end of gate 6 and before it checks the authorization chains, a request holding a polygon whose edges cross, the request’s `jti` being recorded already (SB-0648).\
*Source: design 6.53, 6.39, 6.45; CK-1; decision 0030, 0055, 0066* · *Verified by: TV-AQ-062, TV-ERR-019*

### Gate 7: the authorization chains

[Section 3](03-authorization.md) states the checks of one authorization, in their order, and its table of errors lists every sub-reason with its meaning. Gate 7 runs those checks on each authorization of the request, then assembles the chains.

**SB-0650** The OIS SHALL check each authorization of a request in the order that SB-0340 sets, and give one that fails the sub-reason of the first check it fails, as SB-0341 to SB-0355 name them.\
*Source: design 6.41, 3.40, 3.41, 3.42; S6.11; PK-3, AU-2, AU-8, AU-13, AU-14, AU-15, AU-16, AU-17, SD4-2; decision 0027* · *Verified by: TV-AQ-017, TV-AQ-025, TV-AQ-026, TV-AQ-033*

**SB-5607** The OIS SHALL let a credential count for nothing, with the sub-reason `issuer-not-trusted`, when its authority has no statement from a state the OIS chose to serve.\
*Source: design 3.29, 3.40; PK-3; decision 0028* · *Verified by: TV-AQ-025, TV-AQ-185*

**SB-0651** The OIS SHALL treat authorizations as a chain only when they are one or two links and the subject of the last link is the request’s `iss`.\
*Source: design 6.42, 3.40, 1.19; S6.11; AU-19, AC-7* · *Verified by: TV-AQ-083, TV-AQ-084*

**SB-0652** The OIS SHALL answer for the valid chains, give each authorization that is invalid, or in no valid chain, a `credential-rejected` warning with its sub-reason, and give none to an authorization of a valid chain that does not grant `positions` (SB-0656).\
*Source: design 6.43, 3.44; S6.11; AU-10, SD9-3; decision 0027, 0055* · *Verified by: TV-AQ-037, TV-AQ-042, TV-AQ-130, TV-AQ-144, TV-AQ-155, TV-AQ-185, TV-ID-020, TV-PKI-042, TV-PKI-046*

**SB-0653** The OIS SHALL refuse with a signed 403 `credential-invalid`, listing every authorization and why it failed, a request with no valid chain.\
*Source: design 6.43, 3.44; S6.11; AU-10, SD9-3; decision 0027* · *Verified by: TV-AQ-017, TV-AQ-025, TV-AQ-033, TV-AQ-034, TV-AQ-035, TV-AQ-038, TV-AQ-039, TV-AQ-040, TV-AQ-041, TV-AQ-047, TV-AQ-049, TV-AQ-085, TV-AQ-089, TV-AQ-090, TV-AQ-192, TV-AUTH-032, TV-AUTH-033, TV-ENV-032, TV-ERR-020, TV-PKI-018, TV-PKI-019, TV-PKI-020, TV-PKI-033, TV-PKI-034, TV-PKI-036, TV-PKI-037, TV-VER-004*

**SB-0654** The OIS MAY cache the result of a chain check by the SHA-256 of its authorizations, until one of them expires, a new authority statement, revocation list or CRL that the result relied on arrives, or a CRL it relied on is more than 24 h (P-08) past its next update (SB-0250), whichever comes first.\
*Source: design 6.44, 3.45, 3.29; S6.11; CK-13; decision 0028, 0059* · *Verified by: not testable by vector (a permission)*

**SB-0655** The OIS SHALL keep its cached check results and its list fetch times across restarts.\
*Source: design 6.44; S6.8, S6.11; CK-13, SD10-2* · *Verified by: not testable by vector (behaviour across a restart)*

**SB-5619** The OIS SHALL judge a request on the copies of the lists and CRLs it held when the request passed gate 5, a newer copy that arrives while it works not counting, and name those copies in `relied_on` (SB-0682).\
*Source: design 6.65; SD8-5; decision 0055* · *Verified by: not testable by vector (a copy that arrives while a request is judged: a vector holds one copy of each list)*

### The area applied

The area applied is what the OIS answers for: the request’s items, kept, partly outside or dropped, within what the chains allow. The OIS states it as an expression the client can rerun, and never builds the intersection of two shapes as a polygon. The figure shows the test a flight passes.

```mermaid
flowchart TB
    F[A flight’s latest position] --> I[Inside a request item kept or partly outside, or the request is the wildcard all]
    I --> C[Inside what some chain allows, in every link, after the cut to its authority’s statement]
    C --> L[Within that chain’s vertical and operator limits]
    L --> B[Within the request’s altitude band and ID filters]
    B --> Y[Returned, tagged with the root credential of every chain it passes]
    I & C & L & B -.->|no| N[Not returned]
```

*Figure: When a flight is returned. A cooperative zone passes the same tests, with intersects in place of inside.*

Each request item gets one of three statuses, tested against one chain at a time. The shapes compared are those of a link: its regions, each as its own shape, and its polygons, after the cut to its authority’s statement. A named region is compared by name first. One that a chain does not grant by name in every link is compared as a shape with each link’s polygons only, and never with the link’s other named regions: regions are granted by name, so a region next to a granted one is not partly granted. No union of shapes is ever built: an item, or a cooperative zone, that lies across two shapes lies inside neither.

| Status | When | What follows |
| --- | --- | --- |
| Kept | Some valid chain grants the named region by name in every link; or the item, a polygon or a region not granted by name, lies inside one shape of every link of some chain | The flights inside the item are tested against the chains |
| Partly outside | For some chain, the item meets a shape of every link without lying inside one | The same: a flight is returned only if it also lies inside what a chain allows |
| Dropped | Neither | A `region-dropped` warning: `capped` when the item would be kept or partly outside without the cut to the authority’s statement, and `outside-authorization` otherwise |

**SB-0656** The OIS SHALL answer only for the valid chains whose every link grants the `positions` scope, neither accept nor warn about the authorizations of a valid chain that does not, and refuse with a signed 403 `scope-not-granted` a request with none.\
*Source: design 6.48; S6.12; SD6-5, SD7-7; decision 0055* · *Verified by: TV-AQ-019, TV-AQ-144, TV-ERR-021*

**SB-0657** The OIS SHALL cut what each chain allows to the current regions and caps of the statement of the state authority that issued its credential, read as SB-0325 reads them, and give a `region-dropped` warning, sub-reason `capped`, for each region that every link of a chain names and the cut removes, a region that the boundary-map version read does not hold included, naming by `jti` the chain’s root credential.\
*Source: design 6.49, 3.29; S6.12; SD3-6, SD5-1; decision 0028, 0044, 0051, 0066* · *Verified by: TV-AQ-026, TV-AQ-140, TV-AQ-141, TV-AQ-148, TV-AQ-185, TV-AQ-193, TV-AQ-194, TV-AQ-195*

**SB-5617** The OIS SHALL count a polygon of an authorization only where it lies inside the shapes that the current regions of the state authority that issued its credential give: the shapes a chain naming those regions would get.\
*Source: design 3.29; decision 0055* · *Verified by: TV-AQ-140, TV-AQ-141, TV-AQ-142, TV-AQ-143, TV-AQ-196*

**SB-0658** The OIS SHALL take every named region, of a request or of an authorization, with its shape from the boundary-map file, and every polygon exactly as drawn.\
*Source: design 6.47; S6.12; SD6-2, CK-3, CK-7, DI-11; decision 0056* · *Verified by: TV-AQ-001*

**SB-0659** The OIS SHALL classify each request item as kept, partly outside or dropped as the table of statuses under “The area applied” defines, one chain at a time: a named region by the regions each chain grants by name, and one not so granted by its shape against each link’s polygons alone; a polygon by intersects and inside tests against each link’s shapes and the shapes of the cut (SB-5617).\
*Source: design 6.51, 6.52; S6.12; SD6-4, CK-3; decision 0026, 0055* · *Verified by: TV-AQ-018, TV-AQ-075, TV-AQ-142, TV-AQ-197*

**SB-0660** The OIS SHALL give a `region-dropped` warning, with its sub-reason, the item’s position in the request and, for a named region, the region, for each request item it drops.\
*Source: design 6.52, 6.67; S6.12; SD6-4, RS-4, RS-7* · *Verified by: TV-AQ-018, TV-AQ-142*

**SB-0661** The OIS SHALL refuse with a signed 403 `area-outside-scope` a request of which nothing is left: every item dropped or, for the wildcard `all`, nothing left of what the chains allow after the cut to their authorities’ statements.\
*Source: design 6.46; S6.12; CK-2, CK-3, SD6-2* · *Verified by: TV-AQ-020, TV-ERR-022*

**SB-0662** A receiver SHALL evaluate every polygon as the ASTM UTM API defines it: WGS-84 vertices joined by great-circle arcs, the inside being the side of smaller area, with no crossing edges, no repeated vertex, and a last vertex different from the first, and as a closed shape: a point on an edge is inside, and two shapes that only touch intersect.\
*Source: design 6.53; DF-3, DF-2, SD6-4; decision 0066* · *Verified by: TV-AQ-075, TV-AQ-076, TV-AQ-177, TV-AUTH-032, TV-AUTH-033, TV-AUTH-034, TV-LIST-055*

**SB-0663** The OIS SHALL pass a flight only when its latest position lies inside a request item kept or partly outside, or the request is the wildcard `all`, and inside what some valid chain allows in every link, after the cut to its authority’s statement (SB-5617).\
*Source: design 6.51, 6.46; S6.12, S6.13; SD6-4, CK-3, CK-4; decision 0026, 0028, 0055* · *Verified by: TV-AQ-001, TV-AQ-018, TV-AQ-026, TV-AQ-140, TV-AQ-141, TV-AQ-197*

**SB-0664** The OIS SHALL pass a flight through a chain only when either of its position’s two altitudes, the barometric or the geometric, lies within the chain’s vertical limits, the limit’s numbers compared with each as they stand, and its operator is among those the chain names, in every link that carries such a limit.\
*Source: design 6.50, 3.11, 3.43; S6.12; SD6-8, CK-9; decision 0008, 0061* · *Verified by: TV-AQ-079, TV-AQ-080, TV-AQ-081, TV-AQ-082, TV-AQ-153, TV-AQ-154, TV-AQ-157, TV-AQ-158*

**SB-0665** The OIS SHALL drop, with a `credential-rejected` warning, sub-reason `limit-not-evaluable`, an authorization carrying a limit it cannot apply, and never ignore the limit: in V0 that is a vertical limit either of whose bounds names a reference other than barometric, since no reference is converted into another.\
*Source: design 6.50, 3.11; S6.12; SD6-8; decision 0008, 0051, 0061* · *Verified by: TV-AQ-130, TV-AQ-155, TV-PKI-046*

The rule of SB-0664 and SB-0612 rests on every position carrying both altitudes: the Position payload requires `alt` and `pressure_altitude` ([section 16](16-payloads.md)), and an operator whose platform has no barometer derives its pressure altitude. A vertical limit is therefore no sharp edge: a flight outside it by one altitude and inside by the other is returned, and the limit leaks by the gap between the two altitudes (see the rationale).

**SB-0666** The OIS SHALL state the area applied in `area_applied`: each request item with its status and, when dropped, its sub-reason; and each valid chain answered for, with its authorizations by `jti`, whose airspace the client holds, the regions every link grants by name, the regions the cut to its authority’s statement removed, and the boundary-map version it was evaluated in.\
*Source: design 6.52; S6.12, S6.14; SD6-4, RS-4; decision 0028, 0033, 0056* · *Verified by: TV-AQ-001, TV-AQ-018, TV-AQ-026, TV-AQ-029, TV-AQ-077, TV-AQ-078, TV-AQ-147*

**SB-0667** The OIS SHALL evaluate the request’s named regions in the request’s version, and each chain’s named regions in the version its authority’s statement pins: the request’s version when the statement pins it, else the statement’s current one, with no other shapes.\
*Source: design 6.54, 6.26; CK-14, RQ-14; decision 0006, 0028* · *Verified by: TV-AQ-077, TV-AQ-078, TV-AQ-148, TV-AQ-194*

**SB-0668** The OIS SHALL reject, with a `credential-rejected` warning, sub-reason `boundary-map-unknown`, a credential whose authority’s statement does not pin, at a hash the OIS configured (SB-0536), the version its chain is read in (SB-0667), an older pin never standing in for it and a retired version counting as not configured (SB-0539), and a delegation under it has no valid parent (SB-0349).\
*Source: design 3.9, 6.35; DI-12; decision 0006, 0028, 0033, 0044, 0055, 0060* · *Verified by: TV-AQ-044, TV-AUTH-021*

**SB-0669** The OIS SHALL give a `region-dropped` warning, sub-reason `outside-authorization`, naming the region and the delegation’s `jti`, for each region a delegation names that its credential does not.\
*Source: design 3.43; S6.11; SD4-2, AU-13* · *Verified by: TV-AQ-036*

### Selection

**SB-0670** The OIS SHALL select, from its latest fleet state, every airborne flight whose latest reported position passes the area tests, the request’s altitude band and its ID filters, with the position’s uncertainty ignored.\
*Source: design 6.55; S6.13; CK-4, RQ-5, RQ-8; decision 0008* · *Verified by: TV-AQ-001, TV-AQ-186*

**SB-0671** The OIS SHALL select only flights and cooperative zones of the operators recorded in the client’s latest receipt to it.\
*Source: design 6.72, 5.39; decision 0017* · *Verified by: TV-AQ-074, TV-AQ-178*

**SB-0672** The OIS SHALL NOT withhold a flight that passes the area tests, nor filter flights by altitude beyond the chain’s vertical limits and the request’s altitude band.\
*Source: design 6.58; S6.13; CK-9, CK-10; decision 0008* · *Verified by: TV-AQ-067, TV-AQ-068, TV-AQ-150, TV-AQ-151, TV-AQ-152*

**SB-0673** The OIS SHALL return each current or superseded cooperative zone that passes the area tests as an intersection, whole and never clipped, with `extends_beyond` true unless it lies inside one request item kept or partly outside and inside one shape of every link of one chain after the cut (SB-5617), a zone that lies across two items, two chains or two shapes of one link not counting as inside, and the wildcard `all` having no item, so that only the chains are tested.\
*Source: design 6.56, 6.51; S6.13; CK-5, RQ-7; decision 0008, 0026, 0047, 0055, 0066, 0067* · *Verified by: TV-AQ-001, TV-AQ-111, TV-AQ-186, TV-AQ-196, TV-AQ-206, TV-AQ-207*

**SB-5612** The OIS SHALL return a cooperative zone, current or superseded, until its end time, and none after it; a superseded one with its state and the time it was superseded.\
*Source: design 6.28, 6.56; RQ-7; decision 0045, 0047* · *Verified by: TV-AQ-111, TV-AQ-200*

**SB-0674** The OIS SHALL pass a cooperative zone through a chain only within the chain’s operator and vertical limits and the request’s altitude band, the zone passing a limit or a band when its barometric floor-to-ceiling range meets it.\
*Source: design 6.56, 6.50; S6.13; CK-5, SD6-8; decision 0008, 0051, 0061* · *Verified by: TV-AQ-067, TV-AQ-079, TV-AQ-080, TV-AQ-081, TV-AQ-082, TV-AQ-129, TV-AQ-134, TV-AQ-153, TV-AQ-154, TV-AQ-156, TV-AQ-159*

**SB-5622** The OIS SHALL give the floor and the ceiling of every cooperative zone it returns as barometric altitudes; an operator that measures with GNSS converts, and widens the zone by a margin.\
*Source: decision 0061* · *Verified by: TV-AQ-128, TV-AQ-134*

**SB-0675** The OIS SHALL NOT return the position of a flight that lies outside the area applied, even when its cooperative zone reaches into it; the zone, when returned, names the flight.\
*Source: design 6.57; S6.13; SD6-9, CK-4, CK-6; decision 0008* · *Verified by: TV-AQ-001*

**SB-0676** The OIS SHALL return a flight’s last position, with its measured time and its expected minimum freshness, until the flight’s operator ends the flight, and set no stale flag of its own.\
*Source: design 6.60; S6.13; RS-3, TM-3, SD11-2* · *Verified by: TV-AQ-070*

**SB-0677** The OIS SHALL flag a position it extrapolated as extrapolated, with its accuracy widened.\
*Source: design 6.60; S6.13; RS-3* · *Verified by: not testable by vector (an OIS’s duty; no client rule refuses it, since a client cannot tell how wide the accuracy ought to be)*

**SB-0678** The OIS SHALL tag each flight it returns with every root credential covering it, by `jti`, in the order of the request, even when a delegation carried the credential.\
*Source: design 6.61, 3.46; S6.13; AU-9; decision 0008* · *Verified by: TV-AQ-001, TV-AQ-026, TV-AQ-066*

**SB-0679** The OIS SHALL return at most 2,000 flights (P-27) in an answer and, when it leaves flights out, set `truncated` and give a `truncated` warning with the count left out.\
*Source: design 6.62; S6.13; RQ-11, SD9-3; decision 0007* · *Verified by: TV-AQ-022*

**SB-5600** The OIS SHALL report, for each operator of the client’s latest receipt, whether its picture of that operator is complete, and if not, `since`: the time of the last data it is sure of, an operator of that receipt that it no longer answers for being reported not complete, `since` the `iat` of that receipt.\
*Source: design 6.59; S6.13; RS-2, SD11-1; decision 0017, 0066* · *Verified by: TV-AQ-001, TV-AQ-074, TV-AQ-178*

### The answer

**SB-0680** The OIS SHALL answer a request it accepts with 200 and a compact JWS of typ `sb-area-response+jwt`, as `application/jose`, whose claims are valid against [the area-response schema](schemas/messages/area-response.json).\
*Source: design 6.64, 6.67; S6.14, S6.16; RS-1, SD6-10* · *Verified by: TV-AQ-091*

**SB-0681** The OIS SHALL bind its answer to the request: `aud` the request’s `iss`, and `request` holding the request’s `jti` and the SHA-256 of the request’s compact JWS.\
*Source: design 6.64, 6.18; S6.14; TS-7, RS-1* · *Verified by: TV-AQ-092, TV-AQ-093, TV-AQ-094*

**SB-5608** The OIS SHALL give in `boundary_map` the boundary-map version the request names, and leave it out when the request names none.\
*Source: design 6.64; S6.14; RS-1; decision 0006, 0033* · *Verified by: TV-AQ-001, TV-AQ-029*

**SB-0682** The OIS SHALL give in `relied_on` each authority statement it consulted for the request’s credentials, each data-client list and entity client list that names the request’s issuer or that it read to check a chain, and each revocation list it checked, each by issuer and sequence number, and each CRL it consulted, by issuer and CRL number: the CRL of every CA on a certificate path it checked, that of the request’s signer, of an authorization’s signer, or of the signer of a list it names.\
*Source: design 6.65; S6.14; RS-1, SD8-5; decision 0009, 0028, 0042, 0043, 0066* · *Verified by: TV-AQ-001, TV-AQ-026, TV-AQ-042, TV-AQ-043, TV-AQ-045, TV-AQ-086, TV-AQ-087, TV-AQ-088, TV-AQ-090, TV-AQ-185, TV-PKI-016, TV-PKI-017, TV-PKI-032, TV-PKI-035, TV-PKI-040*

**SB-0683** The OIS SHALL list in `accepted` every authorization of the chains it answers for, credentials and delegations, by `jti` with its expiry.\
*Source: design 6.64; S6.14; RS-1; decision 0051* · *Verified by: TV-AQ-001*

**SB-0684** The OIS SHALL give a suggested next poll, `next_poll_s`, of at least 5 s (P-32).\
*Source: design 6.64; S6.14; RS-1, TM-2* · *Verified by: not testable by vector (an OIS’s duty; no client rule refuses it, and SB-5603 meets a low next_poll_s with the 5 s floor)*

**SB-0689** The OIS MAY raise its suggested next poll under load.\
*Source: design 6.66; S6.14; RS-1, TM-2* · *Verified by: not testable by vector (a permission)*

**SB-0685** The OIS SHALL answer 200 with warnings when it can answer part of a request, give each warning once, two that agree in every member being one, and drop nothing without a warning, but the authorizations that SB-0656 sets aside.\
*Source: design 6.67, 9.11; S6.16; RS-7, SD9-3; decision 0055, 0066* · *Verified by: TV-AQ-018, TV-AQ-144, TV-AQ-193, TV-ID-073*

**SB-0686** The OIS SHALL NOT send `continuation` in V0: the field is reserved for pagination.\
*Source: design 6.62, 15.8; RQ-11* · *Verified by: not testable by vector (an OIS’s duty; no client rule refuses it)*

**SB-0687** The OIS SHALL log one light row for each request that passes gate 5, as [section 12](12-audit.md) sets out.\
*Source: design 6.68; S6.15; LG-1* · *Verified by: not testable by vector (a log, not a message)*

**SB-0688** The OIS SHALL be able to answer at least 10 clients (P-34) each polling at the 5 s floor (P-32) at once.\
*Source: design 6.76, 6.63; TM-2, TM-7* · *Verified by: not testable by vector (a capacity)*

### The client’s checks

**SB-5615** A data client SHALL discard a response that is neither an error as [section 9](09-errors.md) sets out (SB-0901, SB-0905) nor the message expected, and report it `malformed`: a header that fails its schema (a forbidden member, an `x5c` or `x5t#S256` missing or badly encoded, an algorithm that is not allowed, a `typ` that is not the answer’s), a content type other than `application/jose`, a status other than 200, or claims that fail [the area-response schema](schemas/messages/area-response.json), payloads apart (SB-0695).\
*Source: design 6.71, 6.15; S6.17; RS-8; decision 0049* · *Verified by: TV-AQ-118, TV-AQ-119, TV-AQ-120, TV-AQ-121, TV-AQ-122, TV-AQ-123, TV-AQ-139, TV-AQ-147, TV-ENV-028, TV-ENV-033*

**SB-5621** A data client SHALL discard an answer whose well-formed `sb_ver` names a core major, or a profile’s major, it does not support as not the message expected, and report it `malformed` (SB-5615).\
*Source: design 6.71, 13.9, 13.15; decision 0010, 0052, 0055* · *Verified by: TV-AQ-139*

**SB-5616** A data client SHALL check an answer in this order and report the first failure with its code: that it is the message expected (`malformed`), its signature and its signer’s certificate (`signature-invalid`), its signer and the endpoint it came from (`signer-mismatch`), its audience, its binding and its time (`request-mismatch`), then its content (`content-invalid`).\
*Source: design 6.71, 9.27; decision 0049, 0055* · *Verified by: TV-AQ-138*

**SB-0690** A data client SHALL discard an answer whose signature, or whose signing certificate, fails the checks of [section 2](02-identity.md) that the client has not already passed for that certificate, its level apart (SB-5623), the path ending at an anchor of the state the OIS’s ID names (SB-0257): a thumbprint that does not match its certificate, a failed path and a bad signature are `signature-invalid`.\
*Source: design 6.71; S6.17; RS-8, SD5-8; decision 0049, 0054, 0065* · *Verified by: TV-AQ-091, TV-AQ-117, TV-AQ-133, TV-AQ-181, TV-AQ-182, TV-AQ-184, TV-AQ-204, TV-ENV-001, TV-ENV-002, TV-ENV-003, TV-ENV-004, TV-ENV-005, TV-PKI-002, TV-PKI-038, TV-PKI-039*

**SB-5623** A data client SHALL keep an answer that passes its checks and is signed with a certificate it has not checked before whose level, as SB-0230 counts it, is below the minimum of one or more lists that name the client: it logs the fact, alerts its own team, and sends the OIS one `level-not-met` fault report about that answer, or about a later one when it owes another report about that answer (SB-0933), naming in its `detail` the authorities whose minimum the certificate does not meet, as soon as the limit of SB-0933 allows, the level being judged again at the OIS’s next check-in (SB-0558).\
*Source: design 2.32, 6.71; LF-4; decision 0042, 0065, 0066* · *Verified by: TV-AQ-181, TV-AQ-182, TV-AQ-183, TV-AQ-184, TV-AQ-189, TV-ID-066*

**SB-0691** A data client SHALL discard an answer whose `aud` is not its own participant ID, whose `request` does not hold its request’s `jti` and hash, or whose `iat` is more than 30 s (P-01) from its clock.\
*Source: design 6.71, 6.18; S6.17; RS-8, TS-7* · *Verified by: TV-AQ-092, TV-AQ-093, TV-AQ-094, TV-AQ-095, TV-AQ-096, TV-AQ-138*

**SB-0692** A data client SHALL discard an answer that is not signed by the participant ID of the OIS that checked in, the OIS whose check-in names the endpoint the request went to and, when several do, the one the request’s `aud` names, or that came from another endpoint than one of its check-in, two endpoints being the same when they differ only in the case of the host or in an explicit port 443 (RFC 3986, section 6.2), or in a closing slash.\
*Source: design 6.71; S6.17; RS-8, DI-14, SD5-8, LF-4; decision 0066* · *Verified by: TV-AQ-097, TV-AQ-098, TV-AQ-138, TV-AQ-204*

**SB-0699** A data client SHALL NOT follow a redirect in answer to a query.\
*Source: design 6.71, 7.31; S6.17; SD5-8* · *Verified by: not testable by vector (HTTP behaviour)*

**SB-0693** A data client SHALL drop, as an anomaly, each flight or cooperative zone of an operator not recorded in its latest receipt to the OIS.\
*Source: design 6.72; S6.18; RS-8, AC-3, SD5-10; decision 0017* · *Verified by: TV-AQ-099, TV-AQ-146*

**SB-0694** A data client SHALL drop, as an anomaly, each flight that does not pass the altitude band of its request, as SB-0612 has a flight pass it, or the area tests of SB-0663 and SB-0664, within 0.25 NM (P-30) outward of each shape, through at least one chain whose root credential the flight is tagged with, the chains rebuilt from the authorizations accepted as for an identification answer (SB-0743), or whose credential tags are not among the authorizations accepted.\
*Source: design 6.72; S6.18; RS-8, SD6-4, SD6-8; decision 0061, 0065, 0066* · *Verified by: TV-AQ-023, TV-AQ-024, TV-AQ-027, TV-AQ-028, TV-AQ-106, TV-AQ-143, TV-AQ-157, TV-AQ-158, TV-AQ-179, TV-AQ-180, TV-AQ-187, TV-AQ-188, TV-AQ-201, TV-AQ-202*

**SB-5609** A data client SHALL rerun each chain of an answer, the cut of SB-5617 included, against the statement of the state authority that issued its credential, holding for this the statement of each state whose credentials it carries.\
*Source: design 6.72; S6.18; AU-9; decision 0028, 0032, 0055* · *Verified by: TV-AQ-027, TV-AQ-143*

**SB-5610** A data client SHALL rerun each chain of `area_applied` in the boundary-map version the chain names, and count for nothing a chain naming a version that the statement of the state authority that issued its credential does not pin at a hash the client configured (SB-0536).\
*Source: design 6.72, 6.54; S6.18; CK-14; decision 0006, 0033, 0044* · *Verified by: TV-AQ-028*

**SB-5611** A data client SHALL count for nothing, in its rerun, a chain whose state does not list it, or whose listing its certificate fails (SB-0354), a chain of which a link does not grant `positions`, and a chain of which a link is not in date at the answer’s `iat`.\
*Source: design 6.72; decision 0042, 0043, 0066* · *Verified by: TV-AQ-106, TV-AQ-201, TV-AQ-202*

**SB-5620** A data client SHALL, when it holds another copy of a list than the one the answer names in `relied_on` for that issuer and kind, apply its own copy to what it shows, log the difference, fetch the list at once when the copy the answer names is the newer (SB-0515), and send no fault report for what the difference explains: a flight or cooperative zone outside the chains’ shapes, or an item dropped that its chains would keep.\
*Source: design 6.72; SD8-5; decision 0055, 0066* · *Verified by: TV-AQ-145, TV-AQ-146, TV-AQ-203*

**SB-5606** A data client SHALL drop, as an anomaly, each cooperative zone that does not pass the tests of SB-0673 and SB-0674 within 0.25 NM (P-30) outward of each shape, or that is past its end time at the answer’s `iat` (SB-5612).\
*Source: design 6.72; S6.18; RS-8, SD6-8; decision 0008, 0061, 0066* · *Verified by: TV-AQ-104, TV-AQ-105, TV-AQ-134, TV-AQ-159, TV-AQ-200*

**SB-5613** A data client SHALL show a superseded cooperative zone as superseded, never as one its operator stands behind.\
*Source: design 6.56; decision 0047* · *Verified by: not testable by vector (display)*

**SB-0695** A data client SHALL drop, as an anomaly, each flight or cooperative zone whose payload fails its schema, and each cooperative zone whose outline has crossing edges, a repeated vertex or a last vertex equal to its first (SB-0662).\
*Source: design 6.72; S6.18; RS-8; decision 0066* · *Verified by: TV-AQ-100, TV-AQ-101, TV-AQ-128, TV-AQ-177, TV-AQ-208, TV-AQ-209, TV-AQ-210, TV-AQ-212, TV-AQ-214, TV-AQ-216, TV-AQ-217*

**SB-0696** A data client SHALL treat as an anomaly an entry of `area_applied.items` that names no item of its request, an item of its request that `area_applied.items` does not name, a chain of `area_applied` naming an authorization that the request did not carry or whose authorizations form no chain, and a request item dropped that the client, classifying it as the OIS does (SB-0659) but with every shape it is tested against taken 0.25 NM (P-30) inward, its own shape staying as drawn, would find kept or partly outside.\
*Source: design 6.72, 6.73; S6.18; SD6-4, DF-3; decision 0026, 0051, 0064, 0066* · *Verified by: TV-AQ-102, TV-AQ-103, TV-AQ-131, TV-AQ-170, TV-AQ-171, TV-AQ-198, TV-AQ-199, TV-AQ-205*

**SB-0697** A data client SHALL send a signed fault report to the fault-reports address of the OIS that checked in, at the endpoint it last used with success when the latest check-in names it and else at that check-in’s first, when an answer fails SB-5615, SB-5621, SB-0690 to SB-0696, SB-5606 or SB-5609 to SB-5611, as [section 9](09-errors.md) sets out, except as SB-5620 says and unless the answer’s `jti` cannot be read: there is then nothing to name, and the client logs the rejection (SB-0933).\
*Source: design 6.74, 9.27, 9.31; S9.10; SD9-6; decision 0049, 0055, 0066* · *Verified by: TV-AQ-024, TV-AQ-028, TV-AQ-091, TV-AQ-092, TV-AQ-093, TV-AQ-094, TV-AQ-095, TV-AQ-097, TV-AQ-098, TV-AQ-099, TV-AQ-100, TV-AQ-101, TV-AQ-102, TV-AQ-103, TV-AQ-105, TV-AQ-106, TV-AQ-117, TV-AQ-118, TV-AQ-119, TV-AQ-120, TV-AQ-121, TV-AQ-122, TV-AQ-123, TV-AQ-128, TV-AQ-131, TV-AQ-138, TV-AQ-139, TV-AQ-143, TV-AQ-145, TV-AQ-146, TV-AQ-147, TV-AQ-158, TV-AQ-159, TV-AQ-177, TV-AQ-179, TV-AQ-184, TV-AQ-187, TV-AQ-198, TV-AQ-199, TV-AQ-200, TV-AQ-201, TV-AQ-202, TV-AQ-203, TV-AQ-205, TV-ENV-003, TV-ENV-004, TV-ENV-028, TV-ENV-033*

**SB-0698** A data client SHALL keep each signed request and answer with the result of its checks.\
*Source: design 6.75; S6.19; LG-2* · *Verified by: not testable by vector (storage)*

**SB-5601** A data client SHALL show a flight as stale once the answer’s time, less the flight’s measured time, exceeds the flight’s expected minimum freshness.\
*Source: design 6.75; S6.19; RS-3, SD11-2* · *Verified by: not testable by vector (display)*

**SB-5602** A data client SHALL show the data of an answer with each operator’s completeness, each flight’s age, the items dropped, and the `credential-rejected` and `truncated` warnings, and any other warning it does not know, each as given.\
*Source: design 6.75; S6.19; RS-2, RS-3; decision 0055, 0064* · *Verified by: not testable by vector (display)*

**SB-5618** A data client SHALL show an operator of its latest receipt to an OIS that an answer does not report as not reported since that receipt, never as complete.\
*Source: design 6.59, 6.75; S6.19; RS-2; decision 0017, 0055* · *Verified by: not testable by vector (display)*

**SB-5603** A data client SHALL send its next area query to an OIS no sooner than 5 s (P-32) after its last one to that OIS, and not before the suggested next poll.\
*Source: design 6.76; S6.19; TM-2* · *Verified by: not testable by vector (timing)*

**SB-5604** A data client SHALL keep and log both reports, each with its time, when two OISs report one flight ID, and flag them only when both are current and disagree.\
*Source: design 6.77; RS-9, SD8-4* · *Verified by: not testable by vector (several answers)*

## Messages

| Message | Typ | Schema | Example |
| --- | --- | --- | --- |
| Area query | `sb-area-query+jwt` | [area-query.json](schemas/messages/area-query.json) | [claims](examples/sb-area-query/client-v-two-regions.claims.json), [JWS](examples/sb-area-query/client-v-two-regions.jws) |
| Area response | `sb-area-response+jwt` | [area-response.json](schemas/messages/area-response.json) | [claims](examples/sb-area-response/ois-x-one-region-kept.claims.json), [JWS](examples/sb-area-response/ois-x-one-region-kept.jws) |
| Signed error | `sb-problem+jwt` | [problem.json](schemas/messages/problem.json) | [claims](examples/sb-problem/credential-invalid.claims.json), [JWS](examples/sb-problem/credential-invalid.jws) |
| Unsigned error | `application/problem+json` | [unsigned-problem.json](schemas/common/unsigned-problem.json) | [body](examples/problem-details/clock-skew.json) |

The endpoint is `{base}/statebridge/v0/area-queries`, in the [OpenAPI file](api/openapi.yaml). The authorizations a request carries are described by [authorization.json](schemas/messages/authorization.json), and the lists the OIS checks by [list.json](schemas/lists/list.json).

## Errors

| Where | Code | HTTP | Signed |
| --- | --- | --- | --- |
| Gate 1 | `request-too-large` | 413 | No |
| Gate 1, gate 6 | `rate-limited` | 429, with `Retry-After` | No |
| Any gate, overload | `unavailable` | 503 | No |
| Gate 2 | `malformed` | 400 | No |
| Gate 2 | `unsupported-version` | 400 | No |
| Gate 2 | `clock-skew` | 401 | No |
| Gates 2 to 5 | `unauthenticated`, whichever check failed | 401 | No |
| Gate 6 | `too-complex` | 413 | Yes |
| At the end of gate 6, a polygon whose edges cross | `malformed` | 400 | Yes |
| Gate 7 | `credential-invalid` | 403 | Yes |
| Area applied | `scope-not-granted` | 403 | Yes |
| Area applied | `area-outside-scope` | 403 | Yes |

An answer that succeeds in part carries three kinds of warning: `region-dropped`, `credential-rejected` and `truncated`. [Section 9](09-errors.md) gives every code’s class, and what the client does next.

## Rationale

- **Cheapest first.** Unauthorized parties must be blocked before any heavy exchange or computation, so the order of the gates blocks a flood effectively (CK-1, TS-12).
- **A cap of its own for a query.** A query carries its credentials by value, about 4 kB each, and a third-party client adds a delegation to each, so 64 credentials with their delegations come to about 520 kB. A cap of 256 kB, as for a check-in, would refuse a query from its 61st credential and the limit of 64 could never be reached; 2,048 kB holds the worst legal request, measured at 567 kB with the test certificates, with certificates up to about 3.6 times their size, and is still a small body to read before any signature is checked (decision 0053, decision 0062).
- **The client list names the client, not its certificate.** A key change then needs no list update. Checking the certificate before a request counts against the client’s allowance closes the gap a fake certificate with a real name would open (SD6-1).
- **POST with a signed body.** For size, since credentials travel by value; for logs, since nothing sensitive sits in an address; and for evidence, since one signed object can be kept (TS-3).
- **Unsigned until gate 5.** Until the certificate and signature validate, the OIS does not know who is asking, and signing for strangers would make it a free signing service (SD6-6, SD9-1).
- **A fixed order of refusals.** A request that fails in two ways gets one answer from any OIS, though each may run its cheap checks in the order it likes (SB-0621): the same holds for an answer at the client (SB-5616; decision 0055).
- **One area rule, with no buffer.** A named region is its own shape, from one common file, and a polygon is taken as drawn, so a delegation and a request read the same shapes. Each position falls under one state’s terms: the buffer crossed every border it met, and the state overflown had no right to the record. A state learns of a platform coming towards it from its cooperative zone, which is what air traffic control deconflicts from, and a zone that intersects a region is still returned (SB-0673). The buffer may return in a later version (SD6-2; decision 0056).
- **A polygon never grants more than a region.** A polygon in an authorization counts only inside the shapes its authority’s current regions give, so a state cannot grant by polygon what it could not grant by naming regions (design 3.29; decision 0055).
- **Barometric limits that leak, on purpose.** Cooperative zones serve air traffic control, which works in barometric altitudes, so a cooperative zone’s floor and ceiling, a vertical limit and an altitude band are barometric, in both bounds. Under the standard atmosphere the two altitudes of one position are close, so a position is tested on either against the same numbers, with no conversion code. A limit or a band is not a sharp edge: a flight outside it by one altitude and inside by the other is returned, so it leaks by the gap between the two altitudes, a few thousand feet in the stratosphere. One platform too many on a controller’s screen is better than one missing. An area in another reference can no longer vanish without a word: an authorization that names one is dropped with `limit-not-evaluable`, and a request that does is `malformed` (decision 0061).
- **One view per request.** The OIS judges a request on the copies of the lists it held when the request passed gate 5, and says which; a client that holds another copy applies its own to what it shows, fetches the list when the answer’s is the newer, and does not report an OIS that was right by what it knew (decision 0055).
- **An expression, not a polygon.** Clipping costs work a client can force, and would distort an operator’s statement; inside and intersects tests do not. The OIS and the client share one edge model, so honest flights are not dropped (SD6-4, CK-5).
- **The latest position, however old.** The answer is always current: a position 30 minutes old is still the latest, and a client sees its age (RQ-5).
- **Three layers of silence.** The check-in lease says whether an OIS is present; completeness, whether it vouches for an operator’s whole picture; and each position’s freshness, how fresh each flight is. An OIS out of contact with its fleet never looks like an empty sky (RS-2).
- **Several credentials, one request.** An entity holding several states’ credentials asks once for the whole region; each flight names every root credential covering it, for each state’s audit and retention (AU-9).
- **Each chain in its own state’s terms.** The OIS and the client both count a chain only for a client its state lists, cut it to its own authority’s statement where the common map assigns the regions to that state, and read it in the version that statement pins, so a multi-state answer never judges one state’s chain by another state’s rules (decisions 0028, decision 0032, decision 0033, decision 0042, decision 0044).
- **A level judged at the door.** A state’s minimum level guards against a stranger getting in, and the way in is the check-in, which arrives uninvited; an answer only ever comes back on the client’s own request, from the address the OIS checked in with. A new certificate that is valid, names the OIS and is only below the level is therefore no reason to empty the picture: the answer is kept, the two technical teams are told, and the next check-in, at most a lease away, applies the level in full (decision 0065, point 1).
- **A flight is held to its own tags.** The tags say under which state’s grant the client holds a flight, so whose retention and whose audit apply. A flight that passes only a chain it is not tagged with makes the answer contradict itself, and the client cannot tell whether the tag or the position is wrong; it drops the flight and reports it, as it does for an identification answer. An OIS that tags every chain a flight passes never meets the rule (decision 0065, point 6).
- **Closed shapes, measured on a sphere.** A point on an edge is inside and two shapes that only touch intersect, so a flight on the border two states share passes both states’ chains, not neither. Distances, the 0.25 NM tolerance among them, are measured on a sphere of the Earth’s mean radius; an implementation that measures on the ellipsoid differs by less than half a percent, far inside what the tolerance is for (decision 0066).
- **The CRLs behind an answer.** `relied_on` names the CRL of every CA on a path the OIS checked, the paths of the lists’ signers included: a list counts only while its signer’s CA has a good CRL, so the answer rested on it, and an audit looks for it (decision 0066).
- **No identification in the area query.** Answers every 5 s stay lean, and each identification shows in the logs as its own request (SD7-7).

## Design rules kept informative

| Design rule | Why |
| --- | --- |
| 6.25, 6.50 | In part: the design’s reference per bound of a vertical limit, a band and a cooperative zone’s volume (Appendix A; SD6-8), set aside in V0 by decision 0061: each is barometric in both bounds, and a position passes on either of its two altitudes. Which barometric reference stays Appendix A’s open question |
| 6.47 | The design’s buffer around every named region (principle 15, 3.9, 6.47, 7.22; CK-7), set aside in V0 by decision 0056: a region is its own shape |
| 6.1, 6.2, 6.3, 6.4, 6.5 | The preconditions of the walk-through, 6.3 as decisions 0028, 0032 and 0042 rewrite it; sections 2, 3 and 5 state them as requirements |
| 6.28, 6.56 | In part: V0 returns no cooperative zone after its end time, and superseded ones until then (decisions 0045, 0047); the rest is stated above |
| 6.63 | A design size for implementers, not a cap; SB-0688 states the load an OIS sustains |
| 6.36 | In part: the design’s “or privately configured” is left out of V0 (decision 0065, point 7); SB-0640 names the lists alone |
| 6.71 | In part: the minimum level among the checks of an answer’s certificate. The level is judged at a check-in, as design 2.32 has it, and an answer below it is kept and reported (SB-5623; decision 0065, point 1); the rest is stated above |
