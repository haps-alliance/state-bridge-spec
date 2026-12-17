# 7. The identification query

*Normative. Working draft for discussion.*

## Purpose

A data client asks one OIS who is behind given flights or cooperative zones: the operator, its 24/7 contact and the aircraft. The query is the area query’s twin, with the same signed envelope, authorization chain and gates; only the last step differs, since with no area to trim the OIS tests each ID on its own. An ID the client may not see, one the OIS does not know, and one that has ended all get the same answer, “not available”, so the answer reveals nothing about flights elsewhere.

## The concepts

| Concept | In plain words |
| --- | --- |
| Identification | Who is behind a flight or a cooperative zone: its operator, the operator’s 24/7 contact, and the aircraft. Only this query returns it. |
| The `identification` scope | What a chain must grant, in every link, for this query. A chain that grants positions only does not count here. |
| The test per ID | With no area to trim, the OIS tests each ID on its own against what the kept chains allow. |
| Identified by position | The flight’s own latest position lies inside what a chain allows. |
| Identified by cooperative zone | The flight itself is outside, but a current cooperative zone of it reaches into what a chain allows. This is how a flight that is still on its way in can be identified. |
| Not available | The one answer for an ID the client may not see, one the OIS does not know, and one that has ended. Nothing tells the three apart. |

## The flow

```mermaid
sequenceDiagram
    participant C as Data client
    participant O as OIS
    Note over C: IDs to identify, ask the OIS that reported them, or every OIS checked in
    Note over C: Build the claims, up to 500 IDs, sign, chain in x5c
    C->>O: POST identification-queries, signed
    Note over O: Gates 1 to 5 as for an area query, refusals unsigned
    Note over O: Gate 6, one query each 5 s, at most 500 IDs, then record the request ID
    Note over O: Gate 7, keep the valid chains granting identification in every link
    alt No valid chain, or none grants identification
        O-->>C: 403 credential-invalid or scope-not-granted, signed
    else At least one chain kept
        Note over O: Test each ID on its own, by position or by cooperative zone
        Note over O: One result per ID, sign the answer, log one row
        O-->>C: 200 with the answer, signed, even when nothing is identified
    end
    Note over C: Verify as an area answer, one result per ID, check each result
    Note over C: Keep the pair, show who is behind the flight, ask again at most hourly
```

*Figure: The identification query, flow SD-7. Gates 1 to 5 are the area query’s, gate 6 has limits of its own, and the test of each ID takes the place of the area applied.*

```mermaid
flowchart TB
    S[A flight ID of the query]
    K{Does the OIS hold this flight, still flying, of an operator recorded in the latest receipt}
    P{Does its latest position lie inside what a kept chain allows}
    A{Does a current cooperative zone of the flight reach into what a kept chain allows}
    L1{Is the flight, on its own position, within the vertical and operator limits of that chain}
    L2{Is the flight, on its own position or, when the OIS holds none, on the range of that zone, within the vertical and operator limits of that chain}
    I1[Identified, by position]
    I2[Identified, by cooperative zone]
    NA[Not available: one answer for an ID that is unknown, out of scope or ended]
    S --> K
    K -->|no| NA
    K -->|yes| P
    P -->|yes| L1
    P -->|no| A
    L1 -->|yes| I1
    L1 -->|no| NA
    A -->|yes| L2
    A -->|no| NA
    L2 -->|yes| I2
    L2 -->|no| NA
```

*Figure: The test of one flight ID. A cooperative-zone ID is simpler: the zone is identified when it is current and reaches into what a kept chain allows, within that chain’s limits.*

## Walk-through

1. **The client picks the OIS.** It asks the OIS that reported the flight or cooperative zone, when it knows it: from an area answer, or from a cooperative zone that reaches into its airspace while its flight is still outside. An ID with no OIS attached, such as one learnt by telephone or from a neighbouring state, goes to every OIS checked in for the airspace, in one request each.
2. **The client builds and signs the request**: the area query’s envelope and its authorization chain by value, with up to 500 flight and cooperative-zone IDs in all, and an optional label for audit.
3. **Gates 1 to 5** are the area query’s: size and rate, format and replay, the data-client and entity client lists, the certificate, the signature. Until here every refusal is unsigned and terse.
4. **Gate 6** applies the client’s limits: one identification query every 5 s, at most 500 IDs and 64 credentials. Only then does the OIS record the request ID against replay.
5. **Gate 7** checks each chain as for an area query, and keeps the valid chains whose every link grants identification. With none, the refusal is signed.
6. **The OIS tests each ID on its own.** A flight passes when its latest position lies inside what a kept chain allows, or its cooperative zone reaches into it; a cooperative zone passes when it reaches into it. Each chain is cut to its authority’s statement, regions whose cap leaves out identification included, and its vertical and operator limits apply.
7. **The OIS answers 200**, with one result per ID: identified, with the payload, the root credentials and why it passed, or “not available”.
8. **The client verifies the answer** as an area answer, checks that it holds one result per ID and that each result is sound, keeps the pair, and shows who is behind the flight until the flight ends.

## Worked example

This example is informative. It uses the cast of [section 0](00-introduction.md#the-example-used-throughout). Entity E has given Client V a second delegation, D3, for the same two regions as D1, XAAA and XAAB, with the `identification` scope. Client V asks OIS X about three flights and one cooperative zone ([query](examples/sb-id-query/client-v-identify.claims.json), [answer](examples/sb-id-response/ois-x-identified.claims.json)).

| ID asked | Result | Why |
| --- | --- | --- |
| Flight F1 | Identified, by position: Operator A, its contact, and the aircraft | F1 is in XAAA, which the chain of C1 and D3 allows |
| Flight F3 | Identified, by cooperative zone | F3 is outside the chain’s regions, but its cooperative zone reaches into them |
| A flight ID that OIS X does not know | `not-available` | The same answer as for a flight Client V may not see |
| Cooperative zone CA1 | Identified, with its aircraft, since it is the zone of one flight | CA1 reaches into XAAA |

The answer is a signed 200, with one result per ID, in the order asked. Vector TV-ID-001 is this query and its answer.

**What changes the answer.** Each row changes one thing, and names the vector that tests it.

| What changes | What happens | Vector |
| --- | --- | --- |
| Client V carries D1, which grants positions only, in place of D3 | OIS X refuses with a signed 403 `scope-not-granted` | TV-ID-017 |
| A flight is outside what the chain allows, and has no cooperative zone | `not-available` | TV-ID-021 |
| State A’s statement caps a region to positions only | The region is cut from the chain with a warning, and a flight in it is `not-available` | TV-ID-018 |
| The cooperative zone asked for has ended | `not-available`, while a current one beside it is identified | TV-ID-029 |
| The cooperative zone asked for holds two flights | It is identified without an aircraft | TV-ID-031 |
| The query holds 501 IDs | OIS X refuses with a signed 413 `too-complex` | TV-ID-013 |
| A second identification query comes 4 s after the last one | OIS X refuses with an unsigned 429 and a `Retry-After` | TV-ID-011 |
| The answer holds no result for one of the IDs asked | Client V discards the answer, and sends OIS X a fault report | TV-ID-039 |

## Requirements

### Which OIS to ask

**SB-0700** A data client SHALL send an identification query about a flight or cooperative zone to the OIS that reported it, when it knows that OIS: from an area answer, or from a cooperative zone that reaches into its airspace while its flight is still outside.\
*Source: design 7.6; S7.1; SD7-3, SD6-9* · *Verified by: not testable by vector (the client’s choice of OIS)*

**SB-0701** A data client SHALL send an ID with no OIS attached to every OIS checked in for the airspace, in one identification query each, as it fans out area queries ([section 8](08-fan-out.md)).\
*Source: design 7.7; S7.1; SD7-3* · *Verified by: not testable by vector (a property of several requests)*

Flight IDs are unique, so at most one OIS holds an ID, and the others answer “not available”. V0 has no lookup service from a flight ID to its OIS. The flight ID, fixed for the whole flight, is a payload field; it can carry a DRIP Entity Tag (RFC 9374), which names its issuer and would let a later version ask the right OIS directly.

### The request

**SB-0702** A data client SHALL send an identification query only to an OIS whose check-in lease is valid.\
*Source: design 7.6, 7.7; S7.1; DI-14, SD5-6* · *Verified by: not testable by vector (the client’s choice of OIS)*

**SB-0705** A data client SHALL give every identification query claims valid against [the identification-query schema](schemas/messages/id-query.json): the envelope of section 1 (SB-0140), with its authorization chain by value, and a query of flight IDs, cooperative-zone IDs or both, with an optional `label`.\
*Source: design 7.10; S7.2; TS-5, RQ-9, SD7-6, SD6-10; decision 0014* · *Verified by: TV-ID-047*

**SB-0703** A data client SHALL carry in each identification query every credential, from every state, that the entity it acts for holds with the `identification` scope, except those whose authority’s data-client list does not allow the OIS (SB-0406), and only the newest valid authorization of each series (SB-0142).\
*Source: design 7.10, 3.22; S7.2; AU-9; decision 0042, 0055* · *Verified by: not testable by vector (a property of the client’s requests)*

**SB-0704** A data client SHALL NOT send an identification query carrying more than 500 IDs (P-26) in all, or more than 64 credentials (P-17).\
*Source: design 7.10, 7.16; S7.2; RQ-9, AU-9; decision 0014* · *Verified by: not testable by vector (a sender’s duty; SB-0712 tests the refusal)*

**SB-0706** A data client SHALL send each identification query by POST to `{base}/statebridge/v0/identification-queries`, `{base}` being the OIS’s current endpoint from its check-in (SB-0806), as a compact JWS of typ `sb-id-query+jwt` in `application/jose`.\
*Source: design 7.12, 7.13; S7.2, S7.3; RQ-2, SD6-10* · *Verified by: TV-ID-005*

**SB-0707** The OIS SHALL NOT let an identification query’s `label` change any decision it takes on the query.\
*Source: design 7.11; S7.2; RQ-10* · *Verified by: TV-ID-002, TV-ID-003*

**SB-0708** A data client SHALL count an identification query that gets no verified answer as a failed poll of that OIS, and send it again only when [section 8](08-fan-out.md) lets it poll that OIS again.\
*Source: design 7.14; S7.3; LF-4, SD8-3* · *Verified by: not testable by vector (behaviour over several polls)*

**SB-0709** A data client SHALL send its next identification query to an OIS no sooner than 5 s (P-32) after its last one to that OIS.\
*Source: design 7.16, 8.10; S7.5; TM-2, SD7-6* · *Verified by: not testable by vector (timing)*

An identification query may carry a cycle ID, as an area query does, and its `exp` is exactly its `iat` plus 30 s (P-04), as for every query.

### Gates 1 to 7

**SB-0710** The OIS SHALL run gates 1 to 5 on an identification query as section 6 runs them on an area query, with its refusals in the order of SB-0624, with the identification query’s typ and schema, and with no check of areas or boundary-map versions.\
*Source: design 7.15; S7.4; TS-12, CK-1; decision 0048, 0053, 0055, 0062* · *Verified by: TV-ID-004, TV-ID-005, TV-ID-006, TV-ID-007, TV-ID-009, TV-ID-010, TV-ID-047, TV-ID-049, TV-ID-050, TV-ID-051, TV-ID-060, TV-ID-065*

**SB-0711** The OIS SHALL refuse with 429 `rate-limited`, unsigned and with a `Retry-After` header, an identification query that comes less than 5 s (P-32) after the previous identification query from the same client that passed gate 5 and that it did not refuse for rate.\
*Source: design 7.16; S7.5; SD7-6, TS-12; decision 0055* · *Verified by: TV-ID-010, TV-ID-011, TV-ID-012, TV-ID-072*

**SB-0712** The OIS SHALL refuse with a signed 413 `too-complex` an identification query that passes the rate limit of SB-0711 and carries more than 500 IDs (P-26) in all, or more than 64 credentials (P-17), counted as SB-0647 counts them.\
*Source: design 7.16; S7.5; SD6-6, SD7-6, RQ-9, AU-9; decision 0014, 0066* · *Verified by: TV-ID-013, TV-ID-014, TV-ID-015, TV-ID-072*

**SB-0713** The OIS SHALL record an identification query’s `jti` against replay only once the query passes gate 6, and keep it for 65 s (P-05).\
*Source: design 7.17; S7.5; TS-6* · *Verified by: TV-ID-007, TV-ID-008*

**SB-0714** The OIS SHALL check the authorization chains of an identification query as section 3 sets out, and refuse with a signed 403 `credential-invalid`, listing every authorization and why it failed, a query with no valid chain.\
*Source: design 7.18; S7.6; AU-10, AU-14; decision 0014* · *Verified by: TV-ID-016*

**SB-0715** The OIS SHALL answer an identification query only for the valid chains whose every link grants the `identification` scope, and refuse with a signed 403 `scope-not-granted` a query with none.\
*Source: design 7.18; S7.6; SD6-5, AU-14* · *Verified by: TV-ID-017*

**SB-0716** The OIS SHALL cut what each kept chain allows to the statement of the state authority that issued its credential as for an area query (SB-0657, SB-5617), reading the chain’s named regions in the current boundary-map version of that statement, since the query names none, and leaving out the regions whose cap does not grant `identification`.\
*Source: design 7.22; S7.7; SD5-1, CK-6, CK-7, SD6-2; decision 0006, 0028, 0033, 0055* · *Verified by: TV-ID-001, TV-ID-006, TV-ID-018, TV-ID-033, TV-ID-073*

**SB-0717** The OIS SHALL give in its answer a `credential-rejected` warning for each authorization that does not count (SB-0652), a `region-dropped` warning for each region that every link of a chain names and the cut of SB-0716 removes, sub-reason `capped`, naming the chain’s root credential by `jti`, or that a delegation names beyond its credential, sub-reason `outside-authorization` (SB-0669), each warning once (SB-0685), and no warning about an ID, nor about the authorizations of a valid chain that does not grant identification.\
*Source: design 7.26, 7.27; S7.8; RS-7, SD7-2; decision 0051, 0066* · *Verified by: TV-ID-018, TV-ID-019, TV-ID-020, TV-ID-033, TV-ID-057, TV-ID-073*

### The test for each ID

**SB-0720** The OIS SHALL test each ID asked on its own, against what the kept chains allow, with no request area.\
*Source: design 7.19; S7.7; SD7-1* · *Verified by: TV-ID-001, TV-ID-021, TV-ID-061, TV-ID-062*

**SB-0721** The OIS SHALL identify a flight that has not ended, of an operator the client’s latest receipt records, when its latest reported position lies inside what a kept chain allows, or a current cooperative zone covering it intersects it, and, by either route, the flight lies within the chain’s vertical limits as SB-0664 sets out, either of its position’s two altitudes being enough, tested on its own position where the OIS holds one and, where it holds none, on the barometric floor-to-ceiling range of the cooperative zone covering it, as SB-0674 tests a zone, and its operator is among those the chain names, if it names any; the position’s uncertainty ignored.\
*Source: design 7.20, 7.22, 7.23; S7.7; SD7-1, CK-4, CK-6, SD6-8; decision 0017, 0045, 0047, 0055, 0056, 0061, 0065* · *Verified by: TV-ID-001, TV-ID-021, TV-ID-022, TV-ID-023, TV-ID-024, TV-ID-025, TV-ID-026, TV-ID-028, TV-ID-030, TV-ID-061, TV-ID-062, TV-ID-063, TV-ID-067, TV-ID-068, TV-ID-069*

**SB-0722** The OIS SHALL identify a current cooperative zone, of an operator the client’s latest receipt records, when it intersects what a kept chain allows and, tested for itself, passes that chain’s vertical and operator limits as SB-0674 sets out.\
*Source: design 7.21, 7.23; S7.7; SD7-4, SD6-8; decision 0017, 0045, 0055, 0061* · *Verified by: TV-ID-001, TV-ID-023, TV-ID-024, TV-ID-025, TV-ID-026, TV-ID-027, TV-ID-028, TV-ID-029, TV-ID-031, TV-ID-048*

**SB-0724** The OIS SHALL answer `not-available`, and nothing more, for an ID it does not know, one whose operator the client’s latest receipt does not record, one that fails the tests of SB-0721 and SB-0722, and one that has ended: V0 keeps no flight answerable after it ends.\
*Source: design 7.26, 7.2; S7.7; SD7-2, CK-8; decision 0017, 0045* · *Verified by: TV-ID-001, TV-ID-003, TV-ID-018, TV-ID-021, TV-ID-022, TV-ID-023, TV-ID-025, TV-ID-026, TV-ID-027, TV-ID-028, TV-ID-029, TV-ID-030, TV-ID-048, TV-ID-061, TV-ID-062, TV-ID-069*

The area tests are those of section 6: named regions as their own shapes, with no buffer, polygons as drawn, and the vertical and operator limits of every link. A flight is tested on its own position by either route, either of its two altitudes within a vertical limit being enough (SB-0664), never on the volume of its cooperative zone while the OIS holds a position for it. A flight with no position yet, filed and about to launch or not yet reporting, is tested on the barometric range of the cooperative zone that covers it, floor to ceiling, as SB-0674 tests a zone: that range is the only altitude known for it, and the answer is then the one a question about the zone itself would get. A zone is tested for itself when its ID is asked. The OIS answers only for the operators of the client’s latest receipt, as in an area answer, so that the client never drops a correct result as an anomaly. Finding the flights inside a cooperative zone is not an identification query: the area query’s cooperative-zone filter does it (SB-0614).

### The answer

**SB-0730** The OIS SHALL answer an identification query that passes gate 7 with 200 and a compact JWS of typ `sb-id-response+jwt`, as `application/jose`, whose claims are valid against [the identification-response schema](schemas/messages/id-response.json), even when it identifies no ID.\
*Source: design 7.27, 7.29; S7.8, S7.9; RS-1, RS-7, SD6-10, SD7-2* · *Verified by: TV-ID-001, TV-ID-014*

**SB-0731** The OIS SHALL bind its answer to the query as an area answer is bound (SB-0681), give in it the lists it relied on (SB-0682) and, as `accepted`, the authorizations of the chains it answered for (SB-0683), none of a valid chain that does not grant identification, and give exactly one result per ID asked: the flight IDs first, then the cooperative-zone IDs, each in the query’s order.\
*Source: design 7.27; S7.8; RS-1, SD6-10; decision 0051* · *Verified by: TV-ID-001, TV-ID-002, TV-ID-008, TV-ID-014, TV-ID-032, TV-ID-057*

**SB-0732** The OIS SHALL give each identified result its Identification payload, with the operator alone when it holds no Identification of the flight or one that gives no aircraft, and the root credential of every kept chain that covers the ID, by its position or by its cooperative zone, by `jti`, in the order of the query, even when a delegation carried it; and, for a flight, `by`: `position` when at least one kept chain covers it by its latest position, else `cooperative-zone`.\
*Source: design 7.28, 7.24, 7.2; S7.8; AU-9, SD7-1, RQ-1; decision 0008, 0051, 0066* · *Verified by: TV-ID-001, TV-ID-024, TV-ID-032, TV-ID-033, TV-ID-056, TV-ID-063, TV-ID-067, TV-ID-068, TV-ID-070, TV-ID-071, TV-ID-074*

**SB-0733** The OIS SHALL give, for a cooperative-zone ID, the zone’s operator and its 24/7 contact, and the aircraft only when the zone belongs to one flight and the OIS holds that flight’s aircraft.\
*Source: design 7.3; S7.1, S7.8; SD7-4, RQ-1; decision 0014, 0066* · *Verified by: TV-ID-001, TV-ID-031, TV-ID-074*

**SB-0734** The OIS SHALL log one light row for each identification query that passes gate 5, as [section 12](12-audit.md) sets out, its area applied being what the kept chains allow, their named regions and their polygons, and show those rows to no one but its own operator and the states whose credentials the query carried.\
*Source: design 7.30; S7.8; LG-1, LG-6, SD12-5; decision 0015, 0066* · *Verified by: not testable by vector (a log, not a message)*

The answer keeps the area answer’s envelope without the area applied: no boundary-map version, since the query names no region, and none of the area answer’s own fields, operators’ completeness, truncation or the suggested next poll. The Identification payload holds only what is fixed for the flight, its operator, contact and aircraft; whatever can change in flight rides with the position. [Section 16](16-payloads.md) says what each of its fields means, with [its schema](schemas/payloads/identification.json).

### At the client

**SB-0740** A data client SHALL discard an identification answer that fails the checks of an area answer, in the order of SB-5616 (SB-5615, SB-5621, SB-0690 to SB-0692), reading it against [the identification-response schema](schemas/messages/id-response.json) and the typ `sb-id-response+jwt`.\
*Source: design 7.31; S7.10; RS-8; decision 0049, 0054, 0055* · *Verified by: TV-ID-034, TV-ID-035, TV-ID-036, TV-ID-037, TV-ID-038, TV-ID-052, TV-ID-053, TV-ID-054, TV-ID-055*

A data client follows no redirect for an identification query either (SB-0699).

**SB-0741** A data client SHALL read the results of an identification answer by their IDs, and discard one that is well formed but does not hold exactly one result for each ID asked, a result missing or one extra, though not one whose results come in another order.\
*Source: design 7.32; S7.10; RS-8; decision 0049, 0055* · *Verified by: TV-ID-034, TV-ID-039, TV-ID-040, TV-ID-059*

**SB-0742** A data client SHALL drop, as an anomaly, an identified result whose operator is not recorded in its latest receipt to that OIS, whose payload fails its schema, or whose credential tags are not among the authorizations accepted.\
*Source: design 7.32; S7.10; RS-8; decision 0017* · *Verified by: TV-ID-034, TV-ID-041, TV-ID-042, TV-ID-043, TV-ID-075, TV-ID-076*

**SB-0743** A data client SHALL rebuild the chains from the authorizations an identification answer accepted, take those whose root credential a flight’s result names, and drop the flight as an anomaly when in every one of them its operator is outside the operator limits or its latest position, held from that OIS, is outside the vertical limits, both its altitudes outside them (SB-0664); with no position held, the vertical limits are not checked.\
*Source: design 7.32; S7.10; SD6-8; decision 0051, 0061* · *Verified by: TV-ID-034, TV-ID-044, TV-ID-045, TV-ID-046, TV-ID-058, TV-ID-064*

An identification answer carries no position, so a client checks a flight’s vertical limits only against a position it already holds from that OIS.

**SB-0744** A data client SHALL send a signed fault report to the OIS that checked in about each identification answer it discards, or whose results it drops, as for an area answer, within the limits of SB-0697, with the code `content-invalid` for an answer whose results are missing or extra, and for results it drops.\
*Source: design 7.32; S7.10; SD9-6; decision 0014, 0049* · *Verified by: TV-ID-035, TV-ID-036, TV-ID-037, TV-ID-038, TV-ID-039, TV-ID-040, TV-ID-041, TV-ID-042, TV-ID-043, TV-ID-044, TV-ID-045, TV-ID-052, TV-ID-053, TV-ID-055, TV-ID-058*

**SB-0748** A data client SHALL treat an identification answer signed with a certificate below the minimum level of a list that names it as SB-5623 treats an area answer: it keeps the answer, logs the fact, alerts its own team and sends the `level-not-met` fault report.\
*Source: design 7.31, 2.32; decision 0065* · *Verified by: TV-ID-066*

**SB-0745** A data client SHALL keep each signed identification query and answer, with the result of its checks.\
*Source: design 7.33; S7.11; LG-2* · *Verified by: not testable by vector (storage)*

**SB-0746** A data client SHALL show the operator, its contact and the aircraft beside the flight, and keep the answer until the flight ends.\
*Source: design 7.34; S7.11* · *Verified by: not testable by vector (display)*

**SB-0747** A data client SHALL, once it holds an answer about a flight’s identification, ask about that flight again at most once an hour (P-31).\
*Source: design 7.34; S7.11; SD7-6* · *Verified by: not testable by vector (a property of several requests)*

## Messages

| Message | Typ | Schema | Example |
| --- | --- | --- | --- |
| Identification query | `sb-id-query+jwt` | [id-query.json](schemas/messages/id-query.json) | [claims](examples/sb-id-query/client-v-identify.claims.json), [JWS](examples/sb-id-query/client-v-identify.jws) |
| Identification response | `sb-id-response+jwt` | [id-response.json](schemas/messages/id-response.json) | [claims](examples/sb-id-response/ois-x-identified.claims.json), [JWS](examples/sb-id-response/ois-x-identified.jws) |
| Signed error | `sb-problem+jwt` | [problem.json](schemas/messages/problem.json) | [claims](examples/sb-problem/credential-invalid.claims.json), [JWS](examples/sb-problem/credential-invalid.jws) |
| Unsigned error | `application/problem+json` | [unsigned-problem.json](schemas/common/unsigned-problem.json) | [body](examples/problem-details/clock-skew.json) |

The endpoint is `{base}/statebridge/v0/identification-queries`, in the [OpenAPI file](api/openapi.yaml). In the example, Client V carries credential C1 with delegation D3, which grants identification. Flight F1 is identified by its position; flight F3, outside the chain’s regions, by its cooperative zone, which reaches in; a third ID is not available; and cooperative zone CA1, of one flight, is identified with its aircraft.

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
| Gate 7 | `credential-invalid` | 403 | Yes |
| Gate 7 | `scope-not-granted` | 403 | Yes |

No refusal says that an ID is not available: an answer whose every result is `not-available` is still a 200. `scope-not-granted` is a gate 7 refusal here, since an identification query applies no area; [section 6](06-area-query.md) gives it as the first refusal of the area applied, which starts from the chains that grant the scope. [Section 9](09-errors.md) gives each code’s class.

## Rationale

- **A query of its own.** There is one way to identification, not two: area answers every 5 s stay lean, a display asks once per new flight and keeps the answer, and each identification shows in the logs as its own request, who identified whom. Network Remote ID (ASTM F3411) splits the same way: positions by area, details per flight on request (SD7-7, LG-6).
- **Tested per ID, cooperative zone included.** With no request area, the test is what the chains allow. A flight still outside, heading in, can be identified through its cooperative zone before any area query returns it: that case is why the query exists (SD7-1, CK-6, SD6-9).
- **One answer for unknown and out of scope.** A client asking about a flight elsewhere gets the answer it would get for an ID the OIS does not know, so it learns nothing about flights outside its rights, not even that they exist (SD7-2, CK-8).
- **500 IDs, one query every 5 s.** 500 is the answer size the design works to, so one query covers a whole area answer; identification rarely changes during a flight, so asking again once an hour is enough (SD7-6, TM-7).
- **Cooperative-zone IDs.** The point is the identity behind a zone; the flights inside it are a different call (SD7-4).
- **No hour after the end in V0.** The hour after a flight ends would collide with check-out, so V0 leaves it to V1: a flight is identified while it flies, and once it ends the question belongs to audit ([section 12](12-audit.md); SD7-5; decision 0045).
- **Through a cooperative zone, past a neighbour’s region or a cap.** A flight is tested on its own position against the regions as their own shapes, but a current cooperative zone that reaches into a region a chain allows identifies it all the same, so a flight that is itself in a neighbour’s region, or in a region its own state capped, is identified through its cooperative zone. A cap binds the chains that name the capped region, not the route by cooperative zone. The audit record of such an identification follows the credential it was made under (section 12; decision 0056).
- **With no position, the zone’s range.** A flight can have a cooperative zone before it has a position. Skipping a chain’s vertical limit then would identify a flight outside a state’s grant, and waiting for a position would refuse a flight whose zone the client already sees and may ask about. Testing the flight on the zone’s range gives exactly what the question about the zone gives, a little early at most (decision 0065, point 5).
- **`by` names the plainer reason.** A flight whose position passes is identified by position, even when its cooperative zone also reaches in, so two OISs never word the same case differently.
- **No lookup service.** Asking the reporting OIS, or every checked-in OIS, is enough for V0; DRIP is the later route, since a DET names its issuer (SD7-3).

## Design rules kept informative

| Design rule | Why |
| --- | --- |
| 7.22 | The design’s buffer around every named region (principle 15, 3.9, 6.47, 7.22; CK-7), set aside in V0 by decision 0056: a region is its own shape |
| 7.1 | SB-0619 states it: the area query returns no identification |
| 7.4 | Finding the flights inside a cooperative zone is the area query’s cooperative-zone filter (SB-0614): a note under “The test for each ID” |
| 7.5 | What the Identification payload holds belongs to the payload formats (Appendix A of the design): a note under “The answer” |
| 7.8 | What V0 leaves out, a lookup service: a note under “Which OIS to ask” |
| 7.9 | The flight ID is a payload field, with its DRIP hook: a note under “Which OIS to ask” |
| 7.25 | What V0 leaves out, the hour after a flight or cooperative zone ends (decision 0045) |
