# 3. Authorization

*Normative. Working draft for discussion.*

## Purpose

A certificate says who a participant is; an authorization says what it may see. A state authority grants a state entity a credential, and the entity may delegate it once to a third-party data client, which carries both links in every query. The OIS checks the chain on its own, against the authority’s own signed statement and the revocation lists it fetched beforehand, and answers only within the overlap of what the links allow.

## The concepts

| Concept | In plain words |
| --- | --- |
| Authorization | A signed statement by which one party lets another see part of the airspace. There is one type: a credential and a delegation are both authorizations. |
| Credential | The first link. A state authority lets a state entity, such as an air navigation service provider, see named regions or polygons, for named scopes, between two dates. |
| Delegation | The second and last link. The entity passes all or part of a credential on to a third-party data client, such as a vendor’s system. It can narrow the credential, never widen it. |
| Chain | What a query carries: a credential alone, when the client signs as the entity, or a credential and the delegation derived from it. |
| Overlap | What a chain allows: only what every one of its links allows, in airspace, scopes, dates and limits. |
| Authority statement | The authority’s own signed list of the regions it may grant. A receiver reads it only where the common boundary map assigns those regions to the authority’s state. |
| Cap | A line of the statement that narrows a region to named scopes, for every chain at once, with no authorization reissued. |
| Series | An ID that an authorization keeps across reissues, so that a delegation survives each reissue of its credential. |
| Withdrawal | An issuer’s early end to an authorization, or to a whole series, by an entry in its revocation list, which every OIS fetches within the hour. |
| Sub-reason | The one code an OIS gives for an authorization that does not count, such as `expired` or `revoked`. |

## The flow

```mermaid
sequenceDiagram
    participant A as State authority
    participant E as State entity
    participant C as Data client
    participant H as List host
    participant O as OIS
    Note over A,O: Granting, outside the protocol
    A-)E: Credential
    E-)C: Delegation, with its credential
    Note over A,O: Publishing, fetched every hour
    A->>H: Authority statement, data-client list and revocation list, signed
    E->>H: Entity revocation list, and any client list, signed
    loop Every hour, at its own offset
        H->>O: For each state it serves, the statement and the lists it names
    end
    Note over A,O: Asking, at every query
    C->>O: Query carrying the credential and the delegation, signed
    Note over O: Each authorization checked on its own, in the order of the next figure
    Note over O: Chains assembled, each counted only for a client listed by the state of its credential
    Note over O: Each chain cut to the statement of its authority
    alt At least one valid chain
        O-->>C: Answer within the overlap of the links, with a warning for each item dropped
    else No valid chain
        O-->>C: 403 credential-invalid, signed, listing each authorization and why
    end
```

*Figure: Authorization, flows SD-3 and SD-4, in three phases. Granting is outside the protocol. The OIS learns of a withdrawal only through the lists it fetches every hour, which sets the one-hour limit on a withdrawal.*

```mermaid
flowchart LR
    subgraph S1[Stage 1: can it be read]
        direction TB
        F[A compact JWS of typ sb-authorization+jwt, with an allowed algorithm, and a header that SB-0138 and SB-5101 accept. Fails: malformed]
        B[Its sb_ver valid against the sb_ver schema. Fails: malformed]
        K[No claim the schema does not name, in the claims or in the airspace. Fails: unknown-claim]
        P[Purpose state-bridge. Fails: wrong-purpose]
        S[The rest of the claims valid against the schema. Fails: malformed]
        F --> B --> K --> P --> S
    end
    subgraph S2[Stage 2: who signed it]
        direction TB
        T[A credential: its authority has a statement from a state the OIS serves. Fails: issuer-not-trusted]
        C[Signing certificate passes the check of section 2, a delegation’s CA test apart, which waits for the delegation’s check of stage 4. Fails: revoked, crl-stale or signature-invalid]
        G[Signature verifies. Fails: signature-invalid]
        T --> C --> G
    end
    subgraph S3[Stage 3: is it in force]
        direction TB
        D[In date, with 30 s of leeway. Fails: not-yet-valid or expired]
        V[Inside the validity of its signing certificate. Fails: outlives-signer]
        M[A credential: the statement of its authority pins, at a hash the OIS configured, the boundary-map version its chain is read in. Fails: boundary-map-unknown]
        L[Its limits can be applied, a vertical limit being barometric in both bounds. Fails: limit-not-evaluable]
        D --> V --> M --> L
    end
    subgraph S4[Stage 4: is it withdrawn, or without a parent]
        direction TB
        R[A credential: not withdrawn, by an unexpired revocation list of its authority. Fails: no-revocation-list or revoked]
        Q[A delegation: a valid parent credential of its series, delegable, its entity named by the data-client list of that parent, its signer certified through a CA that list names for the entity, not withdrawn by its entity. Fails: no-valid-parent, not-delegable, no-revocation-list, signature-invalid or revoked]
        R --> Q
    end
    subgraph S5[Stage 5: does its chain reach this client]
        direction TB
        W[In a valid chain that ends at the client. Fails: wrong-subject]
        N[The state of the credential lists the client, whose certificate passes that listing. Fails: client-not-listed]
        W --> N
    end
    S1 --> S2 --> S3 --> S4 --> S5
```

*Figure: The checks of one authorization, in order: the five stages from left to right, and the checks of each stage from top to bottom. The first that fails gives the authorization its sub-reason, and its checks stop there.*

## Walk-through

1. **Each state authority publishes its own statement.** It names the regions the authority may grant, each with its basis and any cap; they count only where the common boundary map assigns them to its state. It also gives the addresses of the authority’s data-client list and revocation list, the testers its state recognizes, the boundary-map files it uses, and the levels it maps its CAs’ own policies to. The authority signs it under the trust anchors and CAs that participants configured for its state ([section 2](02-identity.md)).
2. **The authority issues a credential to a state entity**, outside the protocol: the entity, the airspace, the scopes, the dates, whether the entity may delegate it, and the state’s rule on how long data may be kept. A reissue keeps the credential’s series and gets a new ID.
3. **The entity may delegate it once**, to a third-party data client, naming the credential’s series as its parent, and passes the client both links. A delegation never widens what its credential grants.
4. **Each issuer publishes a revocation list.** The authority publishes its own at the address its statement gives; the entity, at the address that each state that credentials it gives in its data-client list. An entity may also keep a client list of the clients it delegates to, at an address that each state that names it gives the same way. A withdrawal published at once in a list that is online takes effect within the hour (P-42).
5. **The data client carries its chain by value** in every query: the credential alone when it signs as the entity, the credential and the delegation when it signs as itself.
6. **The OIS checks each authorization** in the order of the figure of the checks, with only what it fetched beforehand: the statements of the states it chose to serve, and the lists they name. The first check that fails gives the sub-reason.
7. **It assembles the chains**: a credential whose subject is the client, or a credential and the delegation derived from it, whose subject is the client. A chain counts only for a client that the credential’s state lists, on its data-client list or on the entity’s client list, through a CA and at a level that listing accepts.
8. **It answers within the overlap** of each valid chain’s links, cut to the regions and caps of its authority’s own statement, read where the common boundary map assigns them to that authority’s state, and warns of everything it drops. With no valid chain, it refuses with a signed `credential-invalid` listing each authorization and why ([section 6](06-area-query.md), gate 7).

## Worked example

This example is informative. It uses the cast of [section 0](00-introduction.md#the-example-used-throughout), at 14:00 UTC on 2 November 2026, and every object it names is in the test kit.

**What was granted.** Authority A’s statement names three regions, XAAA, XAAB and XAAC, and caps none. Authority A gave Entity E the credential C1 for all three, for positions and identification, and lets Entity E delegate it. Entity E gave Client V, a vendor’s data client, the delegation D1: two of the three regions, and positions only.

| | [Authority A’s statement](examples/sb-list/authority-statement.claims.json) | [Credential C1](examples/sb-authorization/credential-c1.claims.json) | [Delegation D1](examples/sb-authorization/delegation-d1.claims.json) | What the chain allows |
| --- | --- | --- | --- | --- |
| From, to | Authority A, to every receiver | Authority A, to Entity E | Entity E, to Client V | — |
| Regions | XAAA, XAAB, XAAC | XAAA, XAAB, XAAC | XAAA, XAAB | XAAA, XAAB |
| Scopes | No cap | `positions`, `identification` | `positions` | `positions` |
| Valid | — | 30 October to 6 November | 21 October to 20 November | To 6 November, and beyond it with the next issue of C1’s series |
| Tied together by | — | Its `series` | Its `parent`, which is C1’s series | — |

```mermaid
flowchart LR
    M[Boundary map: XAAA, XAAB and XAAC are assigned to State A]
    S[Authority A’s statement: it may grant XAAA, XAAB and XAAC, with no cap]
    C[Credential C1, to Entity E: XAAA, XAAB and XAAC, positions and identification]
    D[Delegation D1, to Client V: XAAA and XAAB, positions only]
    R[What Client V may see: positions and cooperative zones in XAAA and XAAB]
    M --> S --> C --> D --> R
```

*Figure: The chain of the example. Each layer can only narrow the one before it, and the answer lies within all of them.*

**What Client V gets.** Client V asks OIS X for region XAAA, and carries C1 and D1 in its query. OIS X takes each through the checks of that figure, and both pass. D1 derives from C1: Entity E signed it, Entity E is the subject of C1, and its `parent` is C1’s series. The chain ends at Client V, and State A’s data-client list names Client V. OIS X therefore answers for one chain, which allows positions in XAAA and XAAB.

- Flight F1, in XAAA, is returned. It names C1 as its root credential, although it was D1 that carried the right to Client V.
- Flights F2 and F3 are in XAAC. C1 covers XAAC but D1 does not, so the chain does not.
- Flight F4 is in XAAB, which the chain allows, but this query asked for XAAA only.
- An identification query with the same chain is refused with a signed 403 `scope-not-granted`: D1 grants positions only.

Vector TV-AQ-001 is this query and its answer, and TV-ID-017 is the refused identification query.

**What changes the answer.** Each row changes one thing in the example, and names the vector that tests it.

| What changes | What OIS X does | Vector |
| --- | --- | --- |
| Entity E’s delegation also names XBBA, a region that C1 does not grant | It does not reject the delegation. It answers for the overlap, XAAA, and gives a `region-dropped` warning, sub-reason `outside-authorization`, that names XBBA | TV-AQ-036 |
| Client V also carries a chain from State B, whose statement claims XAAA besides its own region, XBBA | The boundary map assigns XAAA to State A, so State B’s chain counts for XBBA only. XAAA is cut from it with a `region-dropped` warning, sub-reason `capped`, and flight F1 names C1 alone | TV-AQ-026 |
| State B credentials Entity E but does not list Client V | State B’s chain counts for nothing, each of its links with `client-not-listed`, and OIS X answers for State A’s chain | TV-AQ-042 |
| An expired issue of C1’s series travels with the current one | The expired issue gets a `credential-rejected` warning, sub-reason `expired`, and D1 counts through the current issue | TV-AQ-037 |
| Authority A withdraws C1’s series | Once OIS X holds the new revocation list, C1 is `revoked` and D1 has `no-valid-parent`. No valid chain is left, so the answer is a signed 403 `credential-invalid` that lists both | TV-AQ-038 |
| The credential forbids delegation, and Entity E delegates it all the same | The delegation is `not-delegable`. The credential is then in no chain that ends at Client V, so it is `wrong-subject`, and the query is refused in the same way | TV-AQ-041 |

## Requirements

### The authorization

Credentials and delegations are one signed type, the authorization: a JWT signed as a compact JWS of typ `sb-authorization+jwt`, with its signer’s chain in `x5c` ([section 1](01-architecture.md#the-signed-envelope)). A credential is the first link, from a state authority to a state entity; a delegation is the second and last, from that entity to a third-party data client. Its claims:

| Claim | What it says | Credential | Delegation |
| --- | --- | --- | --- |
| `iss` | Who signed it: the authority, or for a delegation the entity | Required | Required |
| `sub` | Whom it is for, by participant ID: the entity, or for a delegation the client | Required | Required |
| `jti` | Its own ID, new at every issue | Required | Required |
| `sb_ver` | The core and profile versions it was written in; it limits nothing | Required | Required |
| `series` | An ID kept across reissues | Required | Required |
| `parent` | The series of the credential it derives from | — | Required |
| `purpose` | Always `state-bridge`, so that nothing made for another system counts here | Required | Required |
| `iat`, `nbf`, `exp` | Issued at, valid from, valid until | Required | Required |
| `airspace` | Named regions, each as its own shape in the boundary-map file, and polygons, exactly as drawn, and no boundary-map version | Required | Required |
| `scopes` | `positions` (positions and cooperative zones), `identification`, or both | Required | Required |
| `delegable` | Whether the entity may delegate it to a third-party data client | Required | — |
| `retention` | A reference to the state’s rule on how long data clients may keep the data | Required | Optional |
| `vertical` | Lowest and highest altitude, both barometric. Not a sharp edge: a flight outside it by one of its two altitudes and inside by the other is returned (see the rationale) | Optional | Optional |
| `operators` | Limits it to these operators’ flights | Optional | Optional |
| `use` | What it is for, such as air traffic services, defence or border control | Optional | Optional |
| `legal_basis` | A reference to the agreement or regulation behind it | Optional | Optional |

**SB-0300** An issuer SHALL issue every credential and every delegation as an authorization whose claims are valid against [the authorization schema](schemas/messages/authorization.json): those of the table above, required or optional as it marks them for its kind.\
*Source: design 3.1, 3.3, 3.8, 3.15; S3.1, S3.2; AU-1, AU-2, AU-3, SD4-5* · *Verified by: TV-AUTH-004*

**SB-0301** An issuer SHALL name an authorization’s issuer and subject by participant ID, never by key.\
*Source: design 3.4; AU-2, AU-4, SD3-4* · *Verified by: not testable by vector (an issuer’s duty; the schema admits nothing else)*

**SB-0302** An issuer SHALL give every authorization a new `jti` at each issue, and a `series` that every reissue of it keeps.\
*Source: design 3.5, 3.18; S10.2; SD3-1, AU-2, AU-13* · *Verified by: not testable by vector (a property of several issues)*

**SB-0303** An issuer SHALL give a delegation, in `parent`, the series of the credential it derives from, never one credential’s `jti`.\
*Source: design 3.5; SD3-1, AU-13* · *Verified by: not testable by vector (an issuer’s duty; SB-0349 tests the effect)*

**SB-0304** An issuer SHALL write `purpose` as `state-bridge` in every authorization.\
*Source: design 3.6; S3.7; AU-17, PK-14* · *Verified by: not testable by vector (an issuer’s duty; SB-0343 tests the refusal)*

**SB-0305** An issuer SHALL give every credential `delegable`, `true` or `false`, and no delegation.\
*Source: design 3.7; SD3-5, AU-11, AU-14* · *Verified by: not testable by vector (an issuer’s duty; SB-0350 tests the effect)*

**SB-0306** An issuer SHALL state an authorization’s airspace as named regions, polygons or both, and name no boundary-map version.\
*Source: design 3.9; SD6-2, SD6-4, CK-7, AU-2; decision 0006, 0028, 0056, 0060* · *Verified by: TV-AQ-148, TV-AUTH-022, TV-AUTH-031*

**SB-0307** An issuer SHALL give every credential `retention`: a reference, such as a link or a document ID, to its state’s rule on how long data clients may keep the data.\
*Source: design 3.10; SD3-7, SD4-4; decision 0013* · *Verified by: not testable by vector (an issuer’s duty; the schema tests its presence)*

**SB-0308** A data client SHALL keep the data a chain covered no longer than its credential’s `retention` rule allows, nor, when the chain’s delegation carries one, than the delegation’s rule allows, and data that several chains covered no longer than the longest that any one of those chains allows.\
*Source: design 3.10; SD3-7, SD4-4; decision 0013, 0063* · *Verified by: not testable by vector (storage)*

**SB-0309** An issuer SHALL give every authorization `sb_ver`, the core and profile versions it was written in.\
*Source: design 3.12; S13.7; SD4-3, AU-2* · *Verified by: not testable by vector (an issuer’s duty; the schema tests its presence)*

**SB-0310** The OIS SHALL NOT refuse or limit an authorization for the version its well-formed `sb_ver` names: a credential or delegation applies to every version.\
*Source: design 3.12; S13.7; SD4-3; decision 0010, 0048* · *Verified by: TV-AUTH-010*

**SB-0311** An issuer SHALL set an authorization’s validity, from `nbf` to `exp`, inside that of the certificate it signs it with.\
*Source: design 3.14; S3.7; AU-16* · *Verified by: not testable by vector (an issuer’s duty; SB-0347 tests the refusal)*

`retention` governs the data, not the evidence a client keeps, which [section 12](12-audit.md) governs; no OIS checks it, so in V0 it serves audit. `vertical` and `operators` limit the flights a chain covers, in every link that carries them; the OIS applies them as SB-0664 and SB-0665 set out, and never ignores one. A state that wants no expiry of its own sets `exp` to its signing certificate’s expiry; an authorization issued near the end of its signer’s certificate must end before it (SB-0347), and its signer reissues it under the new certificate.

### Issuing and carrying authorizations

How an authorization is asked for, decided, delivered, how long it lasts and when it is reissued are each issuer’s own process, outside the protocol. In the V0 demo, credentials are valid for 7 days (P-13) and reissued every 5 days (P-15), so each is renewed at least 48 h (P-14) before it expires; delegations last as long as their entity chooses, 30 days (P-16) in the trial.

A data client signs in one of two ways. In model 1 it signs with an identity of the state entity and carries the credential alone: one link. In model 2 it signs with its own identity under the entity’s delegation: two links. A third party may still run a model 1 client holding the entity’s key; the entity then answers for every signature made with it. A state authority that asks for data does so as a state entity, under a credential it issued to itself or to a named body.

**SB-0315** An issuer SHALL pass a delegation to its data client together with the credential it derives from.\
*Source: design 3.19; S3.2* · *Verified by: not testable by vector (outside the protocol)*

**SB-0316** A data client SHOULD, when a third party runs it, sign with its own identity under the entity’s delegation (model 2), rather than with a key of the entity (model 1).\
*Source: design 3.20; AU-19, AU-20* · *Verified by: not testable by vector (how a client is run)*

**SB-0317** A data client SHALL carry at least one credential in every query, also when it acts for a state authority: there is no chain of zero links.\
*Source: design 3.21; AC-7, AU-19* · *Verified by: TV-AQ-055*

A query carries the chain by value: up to 64 credentials (P-17), with their delegations, for exactly one state entity ([section 1](01-architecture.md#the-signed-envelope), SB-0140 to SB-0142). An issuer may also publish its authorizations in a directory; no receiver relies on one.

### The authority statement

Each state authority publishes its own signed statement, the root link of every chain that starts with its credentials; there is no list signer and no central list. An OIS configures the states it serves, each as one unit of code, authorities, statement addresses, trust anchors and CAs (SB-0205), and takes an authority’s right to grant a region only from its statement (SB-0208). A credential whose authority has no statement from a state the OIS serves counts for nothing (SB-5607). Overlapping claims are settled by ICAO’s assignment, which the common boundary map records: a statement’s regions count only where the map assigns them to its state (SB-0325), so no state grants another state’s flight information region.

**SB-0320** An issuer SHALL, as a state authority, publish its own authority statement: a list of kind `authority-statement`, signed by itself, whose claims are valid against [the list schema](schemas/lists/list.json).\
*Source: design 3.24, 3.25; S2.6; PK-3, PK-16; decision 0028* · *Verified by: TV-LIST-028, TV-LIST-030*

**SB-0321** An issuer SHALL give in its authority statement the regions its authority may grant, the addresses of its data-client list and revocation list, the testers its state recognizes, the boundary-map files it uses, and the CAs that certify it and its state’s participants.\
*Source: design 3.25, 2.16; PK-3, PK-16, SD5-1, SD5-2; decision 0028* · *Verified by: TV-LIST-028*

**SB-0322** An issuer SHALL claim in its statement only regions that the common boundary map assigns to its state, each with a basis: `ats` for a region whose air traffic services ICAO assigns to its state, as the map records; `sovereign`, for its state’s own territory, is reserved, and in V0 every region is a flight information region, with the basis `ats`.\
*Source: design 3.27, 5.12; SD5-1, PK-3; decision 0028, 0044* · *Verified by: not testable by vector (an issuer’s duty; SB-0325 tests the cut)*

**SB-0323** An issuer MAY cap a region of its statement, by naming in its `cap` the only scopes its authority may grant there.\
*Source: design 3.28; SD5-1* · *Verified by: not testable by vector (a permission)*

**SB-0324** An issuer SHOULD, when its data-client list sets a minimum level, map in its statement’s `policy_levels` the own policies of each CA whose certificates that minimum applies to and which assert no Doc 10169 level.\
*Source: design 2.34; SD1-2; decision 0040* · *Verified by: not testable by vector (an issuer’s choice; SB-0230 tests the count)*

**SB-0325** A receiver SHALL read an authority statement’s regions only where the boundary-map version a chain is evaluated in assigns them to that authority’s state, with the basis `ats`, and ignore the statement’s other regions.\
*Source: design 3.26, 3.27, 5.12; SD5-1; decision 0044* · *Verified by: TV-AQ-026, TV-AQ-029, TV-AQ-148*

**SB-0326** The OIS SHALL alert its team when an authority statement it holds claims a region that the boundary map assigns to another state.\
*Source: decision 0044* · *Verified by: not testable by vector (an alert)*

The protocol sets no ban of its own on identification over the high seas, where a state holds only an ICAO-assigned responsibility: a state that wants one caps those regions. Which regions a state may grant is ICAO’s assignment, which the common boundary map records and every receiver applies; a claim to a region the map assigns to another state counts for nothing. A region taken out of a statement drops from every chain at each receiver’s next hourly fetch.

### Revocation lists

**SB-0330** An issuer SHALL, as a state authority, publish one revocation list, of the credentials and series it has withdrawn, at the address its statement gives in `revocation_list`.\
*Source: design 3.30; S3.3; AU-8, SD3-1, SD3-4; decision 0028* · *Verified by: not testable by vector (a publication)*

**SB-0331** An issuer SHALL, as a state entity that delegates, publish one revocation list, of the delegations and series it has withdrawn, empty if need be, at the address that each state that credentials it gives in the `entities` of its data-client list.\
*Source: design 3.31, 5.8; S3.4, S2.6; AU-15, SD4-1, SD5-4* · *Verified by: not testable by vector (a publication)*

**SB-0332** The OIS SHALL look for an entity’s revocation list at the address that the data-client list of the authority that issued its delegation’s parent credential gives for that entity, that address saying which state vouches for the list and not which copy is used (SB-0525), and give a delegation whose entity that list does not name the sub-reason `no-revocation-list`.\
*Source: design 3.32; SD4-1, SD5-4; decision 0055* · *Verified by: TV-AQ-085*

**SB-0333** An issuer SHALL withdraw an authorization by adding its `jti` to its revocation list, or a whole series by adding the series, and publish the new version at once, with a higher sequence number, without waiting for its next update.\
*Source: design 3.38; S3.7, S10.5, S10.6; AU-8, AU-15, SD3-1, SD10-3, LF-3* · *Verified by: not testable by vector (an issuer’s duty; SB-0334 tests the effect)*

**SB-0334** The OIS SHALL count for nothing, with the sub-reason `revoked`, an authorization whose `jti` or series is on its issuer’s revocation list.\
*Source: design 3.38, 3.41, 3.42; S3.7; AU-8, SD3-1* · *Verified by: TV-AQ-017, TV-AQ-038, TV-AUTH-023, TV-ERR-020*

**SB-0335** The OIS SHALL count an authorization only while it holds a revocation list from its issuer that is not past its expiry, and give it otherwise the sub-reason `no-revocation-list`.\
*Source: design 3.37, 3.34, 5.23; S5.2; SD5-4, SD5-3, LF-6* · *Verified by: TV-AQ-039*

**SB-0336** A receiver SHALL keep counting an authorization signed with a certificate its issuer has since replaced, until the authorization expires, unless that certificate is revoked and SB-1022 does not keep the authorization.\
*Source: design 3.39; LF-2, SD10-1, SD10-2; decision 0058* · *Verified by: TV-AUTH-011*

No list, no trust: a list that later disappears changes nothing at once, since the receiver keeps its last good copy until that copy’s own expiry ([section 5](05-lists-and-check-in.md)). Hiding a file can delay a new withdrawal, for as long as the issuer’s expiry allows, but never undo an old one. Withdrawing one credential cuts only that one; withdrawing a series cuts every authorization in it, and every delegation that names it. A new entity’s delegations count from the next hourly fetch (P-06) after the state of their parent credential lists it. What a revoked signing certificate takes with it is in [section 10](10-rotation-and-revocation.md).

### The chain check

The OIS runs these checks at gate 7 of a query, after the request’s own certificate and signature have validated ([section 6](06-area-query.md)). Section 2 states the check of each authorization’s signing certificate: a credential’s signer passes it only under the anchors and through the CAs configured for its authority’s state (SB-0247, SB-0255), a delegation’s signer only under the anchors of the state its ID names (SB-0257) and through a CA that its parent’s data-client list names for it (SB-0355), and SB-0253 gives the sub-reasons of a failure. SB-5607, SB-0668 and SB-0665 give `issuer-not-trusted`, `boundary-map-unknown` and `limit-not-evaluable`. A revoked signing certificate takes its authorizations with it, except those the OIS first verified, by the record it keeps of that time, before the invalidity date of its CRL entry, or, with no such date, before its revocation time when its reason is superseded or cessation of operation, which count until they expire (SB-1022; [section 10](10-rotation-and-revocation.md)).

**SB-0340** The OIS SHALL run the checks of an authorization in the order of the figure of the checks of one authorization: its form and `sb_ver`; its unknown claims, its purpose and the rest of its claims; its issuer and signature; its dates, its authority’s boundary-map pin and its limits; whether it is withdrawn; whether it is in a valid chain; and last, whether the chain’s state lists the client.\
*Source: design 3.41, 3.42; S3.7, S6.11; decision 0027, 0042, 0055, 0060* · *Verified by: TV-AQ-042, TV-AUTH-003, TV-AUTH-012, TV-AUTH-013, TV-AUTH-014, TV-AUTH-015, TV-AUTH-016, TV-AUTH-017, TV-AUTH-018, TV-AUTH-019, TV-AUTH-020, TV-AUTH-021, TV-AUTH-022, TV-AUTH-023, TV-AUTH-024, TV-AUTH-025, TV-AUTH-028, TV-AUTH-030, TV-AUTH-034*

**SB-0341** The OIS SHALL give the sub-reason `malformed` to an authorization that is not a compact JWS of typ `sb-authorization+jwt` with an allowed algorithm and a header that SB-0138, SB-5101 and SB-5102 accept, whose claims fail [the authorization schema](schemas/messages/authorization.json) for another reason than an `sb_ver`, an unknown claim or a wrong purpose, or that holds, among the rest of its claims (SB-0340), a polygon with crossing edges, a repeated vertex or a last vertex equal to its first (SB-0662).\
*Source: design 3.15, 3.41; S3.7; SD4-5; decision 0027, 0048, 0055, 0066* · *Verified by: TV-AUTH-001, TV-AUTH-002, TV-AUTH-003, TV-AUTH-004, TV-AUTH-012, TV-AUTH-015, TV-AUTH-016, TV-AUTH-027, TV-AUTH-032, TV-AUTH-033, TV-AUTH-034, TV-ENV-032*

**SB-0345** The OIS SHALL give the sub-reason `malformed` to an authorization whose `sb_ver` fails its own schema, a string for instance, whatever else in it fails, an unknown claim or a wrong purpose included.\
*Source: design 3.12, 3.41; S3.7; SD4-5; decision 0048, 0055* · *Verified by: TV-AUTH-028, TV-AUTH-030*

**SB-0342** The OIS SHALL give the sub-reason `unknown-claim` to an authorization with a well-formed `sb_ver` that carries a claim the schema does not name, at the top level or within `airspace`, and name the claim, a member of `airspace` as `airspace.` and its name, and the authorization’s `sb_ver`.\
*Source: design 3.13; SD4-3, VT-2; decision 0055, 0060* · *Verified by: TV-AUTH-005, TV-AUTH-013, TV-AUTH-022, TV-AUTH-031, TV-AUTH-034, TV-VER-004*

New claims come only with a new core major version, never with a minor version or a national profile, and no national profile’s field ever appears in an authorization ([section 13](13-versions.md)). An OIS that knows a later version can then tell a claim it does not know from a forgery.

**SB-0343** The OIS SHALL give the sub-reason `wrong-purpose` to an authorization with a well-formed `sb_ver` and no unknown claim, and with no `purpose`, or one that is not `state-bridge`, before it reads the rest of its claims against the schema.\
*Source: design 3.6, 3.41; S3.7; AU-17, PK-14; decision 0048, 0055* · *Verified by: TV-AUTH-006, TV-AUTH-014, TV-AUTH-026*

**SB-0344** The OIS SHALL give the sub-reason `signature-invalid` to an authorization whose signature does not verify with the key of the first certificate of its `x5c`.\
*Source: design 3.41; S3.7; decision 0027* · *Verified by: TV-AUTH-007, TV-AUTH-018*

**SB-0346** The OIS SHALL give the sub-reason `not-yet-valid` to an authorization before its `nbf`, and `expired` after its `exp`, each judged on its own clock when it evaluates the authorization, with 30 s (P-01) of leeway.\
*Source: design 3.41; S3.7; AU-16; decision 0009, 0055* · *Verified by: TV-AQ-037, TV-AQ-046, TV-AQ-047, TV-AQ-048, TV-AQ-049, TV-AUTH-019*

**SB-0347** The OIS SHALL give the sub-reason `outlives-signer` to an authorization whose validity, from `nbf` to `exp`, does not lie inside that of its signing certificate.\
*Source: design 3.14, 3.41; S3.7; AU-16* · *Verified by: TV-AQ-040, TV-AUTH-020*

**SB-0348** The OIS SHALL take a delegation as derived from a credential only when the delegation’s `iss` is the credential’s `sub` and its `parent` is the credential’s series.\
*Source: design 3.40, 3.42; S3.7, S6.11; AU-13, AU-19* · *Verified by: TV-AQ-001, TV-AQ-083*

**SB-0349** The OIS SHALL count a delegation only while the request also carries a valid credential from which it derives, and give it otherwise the sub-reason `no-valid-parent`.\
*Source: design 3.42; S3.7; AU-13, SD3-1, SD4-2* · *Verified by: TV-AQ-017, TV-AQ-034, TV-AQ-037, TV-AQ-044, TV-AQ-047, TV-AQ-049, TV-AQ-083, TV-AUTH-003, TV-AUTH-004, TV-AUTH-005, TV-AUTH-006, TV-AUTH-007, TV-AUTH-008, TV-AUTH-009, TV-AUTH-024, TV-AUTH-026, TV-AUTH-027, TV-AUTH-031*

**SB-0350** The OIS SHALL give the sub-reason `not-delegable` to a delegation whose every valid parent credential has `delegable` false.\
*Source: design 3.42, 3.7; S3.7; SD3-5, AU-11* · *Verified by: TV-AQ-041*

**SB-0351** The OIS SHALL give the sub-reason `wrong-subject` to an authorization that passes its own checks but is in no valid chain: a credential whose subject is not the request’s issuer and from which no valid delegation to that issuer derives, whether the request carries no delegation of it or only delegations to another client, or a delegation whose subject is not the request’s issuer.\
*Source: design 3.40, 3.44; S6.11; AU-19; decision 0027, 0051* · *Verified by: TV-AQ-035, TV-AQ-041, TV-AQ-043, TV-AQ-084, TV-AQ-085, TV-AUTH-025, TV-AUTH-029, TV-PKI-044, TV-PKI-045*

**SB-0352** The OIS SHALL answer for a chain only within what every one of its links allows: airspace, scopes, dates, and any vertical or operator limits.\
*Source: design 3.43; S3.7, S6.11; SD4-2, AU-13, AU-14, SD6-8* · *Verified by: TV-AQ-001, TV-AQ-036, TV-AQ-079, TV-AQ-080, TV-AQ-081*

**SB-0353** The OIS SHALL NOT reject a delegation for naming more than its credential grants: it answers for the overlap, and warns of each region it drops (SB-0669).\
*Source: design 3.43; S3.7; SD4-2, AU-13* · *Verified by: TV-AQ-036*

**SB-0355** The OIS SHALL count a delegation under a parent credential, once the data-client list of the parent’s authority names the delegating entity (SB-0332), only when the delegation’s signing certificate runs through a CA that this list names for the entity (SB-0247), a test made with the chain after the rest of the certificate check (SB-0253), and give a delegation that fails this for every parent the sub-reason `signature-invalid`.\
*Source: design 2.43, 3.42; S3.7; SD6-1; decision 0041, 0055* · *Verified by: TV-AQ-043, TV-PKI-043*

**SB-0354** The OIS SHALL count a chain only when the state of its credential lists the request’s issuer, on the data-client list of the credential’s authority or on the client list of the chain’s delegating entity that this data-client list names, and the issuer’s signing certificate passes that listing: through a CA it names, at the minimum level that data-client list sets; and give the sub-reason `client-not-listed` to each authorization that passes its own checks and is in a chain ending at the issuer, but in none that passes this check.\
*Source: design 3.40, 3.44, 2.43; S6.11; decision 0042, 0043* · *Verified by: TV-AQ-026, TV-AQ-042, TV-AQ-045, TV-AQ-086, TV-AQ-087, TV-AQ-088, TV-AQ-089, TV-AQ-090*

A delegation may outlast any one credential of its series, and counts with whichever valid issue of that series the request carries. It can neither widen what its credential grants nor be passed on: a chain has one or two links (SB-0651). With several valid chains the OIS answers for their union; each authorization that does not count gets a `credential-rejected` warning with its sub-reason (SB-0652), and with no valid chain left the OIS refuses with a signed 403 `credential-invalid` (SB-0653). Each flight returned names every root credential covering it, the state’s credential even when a delegation carried it (SB-0678), and the OIS may cache a chain’s result until a list it relied on changes (SB-0654).

## Messages

| Object | Typ | Schema | Example |
| --- | --- | --- | --- |
| Credential | `sb-authorization+jwt` | [authorization.json](schemas/messages/authorization.json) | [claims](examples/sb-authorization/credential-c1.claims.json), [JWS](examples/sb-authorization/credential-c1.jws) |
| Delegation | `sb-authorization+jwt` | [authorization.json](schemas/messages/authorization.json) | [claims](examples/sb-authorization/delegation-d1.claims.json), [JWS](examples/sb-authorization/delegation-d1.jws) |
| Authority statement | `sb-list+jwt` | [list.json](schemas/lists/list.json) | [claims](examples/sb-list/authority-statement.claims.json), [JWS](examples/sb-list/authority-statement.jws) |
| Revocation list | `sb-list+jwt` | [list.json](schemas/lists/list.json) | [claims](examples/sb-list/revocation-list.claims.json), [JWS](examples/sb-list/revocation-list.jws) |

Authorizations travel inside queries, in `authorizations`; statements and revocation lists are fetched every hour ([section 5](05-lists-and-check-in.md)).

## Errors

Each authorization that does not count gets one sub-reason, the first check it fails in the figure of the checks: in a `credential-rejected` warning when another chain is valid, and in the signed 403 `credential-invalid` when none is.

| Sub-reason | The authorization | Requirement |
| --- | --- | --- |
| `malformed` | Is not a compact JWS of typ `sb-authorization+jwt` with an allowed algorithm and an accepted header, has an `sb_ver` that fails its schema, fails the schema, or holds a polygon that is not one: crossing edges, a repeated vertex or a last vertex equal to its first | SB-0341, SB-0345 |
| `unknown-claim` | Carries a claim the schema does not name | SB-0342 |
| `wrong-purpose` | Is made for another purpose | SB-0343 |
| `issuer-not-trusted` | Is a credential whose authority has no statement from a state the OIS serves | SB-5607 |
| `signature-invalid` | Has a signature, or a signing certificate, that fails, other than by revocation or a CRL past its grace | SB-0253, SB-0344, SB-0355 |
| `crl-stale` | Has a signing certificate under a CA whose CRL is past its grace, or of which the OIS holds none | SB-0253, SB-0263 |
| `revoked` | Is withdrawn, or its signing certificate is revoked | SB-0253, SB-0334 |
| `not-yet-valid`, `expired` | Is not in date | SB-0346 |
| `outlives-signer` | Outlasts its signing certificate | SB-0347 |
| `boundary-map-unknown` | Is a credential whose statement does not pin, at a hash the OIS configured, the boundary-map version its chain is read in | SB-0668, SB-0667, SB-0536 |
| `limit-not-evaluable` | Carries a limit the OIS cannot apply, such as a vertical limit with a bound that is not barometric | SB-0665 |
| `no-revocation-list` | Comes from an issuer of which the OIS holds no unexpired revocation list | SB-0332, SB-0335 |
| `no-valid-parent` | Is a delegation without a valid credential of its series | SB-0349 |
| `not-delegable` | Is a delegation under a credential that forbids it | SB-0350 |
| `wrong-subject` | Passes its own checks but is in no chain that ends at the client | SB-0351 |
| `client-not-listed` | Is in a chain whose state does not list the client, or whose listing the client’s certificate fails | SB-0354 |

A region of a chain that the cut to its authority’s statement removes gives a `region-dropped` warning with the sub-reason `capped` (SB-0657), and a region a delegation names beyond its credential, `outside-authorization` (SB-0669). [Section 9](09-errors.md) gives each code’s class.

## Rationale

- **One type, one chain check.** Either link says “X authorizes Z to do Y”, so one signed type serves both, and one check covers both client models. An authority that asks for data credentials itself, so the check has no exception (AU-1, AU-19, AC-7).
- **Identity is not authority.** A certificate certifies a name, not authority over airspace. Each authority’s own signed statement says which regions it may grant, and each OIS chooses the states it serves (PK-3; decision 0028).
- **Series, not single IDs.** A delegation that named one credential would have to be redone at every reissue; naming the series lets it survive reissues, and a key change by its authority (SD3-1).
- **Overlap, not rejection.** Rejecting a delegation that names more would cut a client off whenever its state narrows a credential, until the entity reissued every delegation (SD4-2).
- **An authorization follows its map.** It names regions and polygons, never a boundary-map version, so it does not die when a new version replaces the old one. A grant by region follows the region as the map redraws it, and an issuer that wants a fixed shape draws a polygon. An issuer reviews its delegations when its authority pins a new version. The state’s statement and the receivers’ retirement of old versions (SB-0539) hold a version to account (decision 0060).
- **A vertical limit is barometric, and it leaks.** Both bounds are barometric, since cooperative zones serve air traffic control, which works in barometric altitudes; a limit in another reference is dropped with `limit-not-evaluable`, never ignored (SB-0665). The OIS passes a flight when either of its two altitudes lies within the limit (SB-0664), so the limit is not a sharp edge: a flight outside it by one altitude and inside by the other is returned, and the limit leaks by the gap between the two altitudes, which can reach a few thousand feet in the stratosphere. One platform too many is better than one missing (decision 0061).
- **Unknown claims fail safe.** Ignoring a limiting claim would give the client more than its state granted; rejecting gives nothing from that authorization and names the claim, so the mismatch shows at once. `sb_ver` tells a newer version from a forgery (SD4-3).
- **No lookups while a request waits.** Authorizations travel by value, so a newly authorized entity can ask at once; revocation-list addresses sit in the lists, fetched hourly, not in the authorizations. One entity holding many states’ credentials still sends one request (AU-5, AU-9, AC-5, SD3-4).
- **No central service.** Entities’ revocation lists are found through their states’ data-client lists, with no central host and no unsigned index: states move slowly and industry faster, and a state free to choose its providers adopts sooner and pays less (SD4-1, SD5-4).
- **States decide where and how long.** A state publishes where it chooses and decides when its lists and credentials expire, if at all. Only revocation lists must expire, so that a missing or stale one ends trust rather than freezing it (SD5-2, SD5-3).
- **A state’s credentials only for the clients it lists.** Each state lists the clients it authorizes, and its credentials count only for them, through the CAs and at the level it accepts; a client trusted by several states keeps one identity, and one request per OIS for each entity it acts for (SB-0141; decision 0042).
- **Claims settled by ICAO’s assignment.** A state could otherwise claim another’s airspace in its own statement; the common map records which state ICAO assigns each region to, and every receiver applies it (decision 0044).
- **Rights by region, in the statement.** In V0 a state grants only the flight information regions ICAO assigns it, on the basis `ats`, and caps in its statement any it narrows, such as a high-seas one, with no change to the authorization. The basis `sovereign` waits for a common map of sovereign territory in V1. A cap binds the chains that name the capped region. Through a cooperative zone that reaches into a region a chain allows, a flight that is itself in a neighbour’s region, or in a region its own state capped, is still identified (SB-0721; SD5-1, SD3-6; decision 0044, decision 0056).
- **A small, standard schema.** JWT, JWS, RFC 8725, JSON Schema 2020-12 and Doc 7910, with `delegable` one yes or no, since V0 allows one delegation, and retention a reference that no OIS enforces (SD4-5, AU-2, SD3-5, SD3-7).

## Design rules kept informative

| Design rule | Why |
| --- | --- |
| 3.9 | The design’s buffer around every named region (principle 15, 3.9, 6.47, 7.22; CK-7), set aside in V0 by decision 0056: a region is its own shape. And the version an authorization names, set aside by decision 0060: it names regions and polygons only |
| 3.16 | Each issuer’s process for issuing, outside the protocol: a note under “Issuing and carrying authorizations” |
| 3.17 | The V0 demo’s validity periods, trial settings rather than protocol requirements (P-13 to P-16) |
| 3.22 | Stated for every query in section 1 (SB-0140 to SB-0142), and capped by SB-0605 and SB-0647 |
| 3.23 | An issuer’s option that no receiver relies on: a note under “Issuing and carrying authorizations” |
| 3.26 | In part, for V1 (the working group’s open items): airspace a state runs but the map assigns to another. V0 cannot serve air traffic services delegated across a border, a state with no region of its own, or a region over another state’s land: such a state cannot grant there (SB-5617) and lists no client there. The route today: the state the map assigns the region to grants to the body that provides the service and lists its client, and that body delegates, the second and last link. V0 also lets a state grant to any of its bodies anywhere in its regions, over the high seas and other states’ land included, which V1 is expected to narrow |
