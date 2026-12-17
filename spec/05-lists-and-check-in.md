# 5. Lists and check-in

*Normative. Working draft for discussion.*

## Purpose

Every participant keeps current copies of the signed lists it needs, fetched every hour and checked before use, so that no request ever waits on a lookup. An OIS finds the data clients of the states it serves on those lists, a client that several states authorize on each of their lists, and checks in once with each one whose regions its traffic reaches. The check-in opens the client’s polling, for a 24 h lease that the OIS renews every 12 h and ends with a check-out.

## The concepts

| Concept | In plain words |
| --- | --- |
| Authority statement | A state authority’s own signed file ([section 3](03-authorization.md)). It is the one file whose address a participant configures by hand, and it gives the addresses of the others. |
| Data-client list | A state authority’s signed list of the data clients it authorizes, each with its regions and its check-in address, of the entities it credentials, and of its state’s OIS policy. |
| Entity client list | An entity’s own signed list of the third-party clients it delegates to. It counts only when a state’s data-client list names it. |
| Hourly refresh | Every participant fetches every list it needs once an hour, at its own random offset, and checks each new copy before it replaces the old one. |
| Last good copy | What a receiver keeps when a fetch fails, or when a new copy fails its checks. It counts until its own expiry. |
| Check-in | An OIS’s signed message to a data client: its endpoints, and the operators with traffic in the client’s regions. |
| Lease | The 24 h for which a check-in holds. The OIS renews it every 12 h. |
| Receipt | The client’s signed answer to a check-in: the end of the lease, the operators it recorded, and its version manifest. |
| Check-out | A check-in that ends the lease at once. The client checks it for identity only, so it is never refused over policy or versions. |

## The flow

```mermaid
sequenceDiagram
    participant I as Issuers
    participant H as List hosts
    participant P as Operator
    participant O as OIS
    participant C as Data client
    Note over I,C: Phase 1, the hourly refresh
    I->>H: Statements and lists, signed, online or offline
    loop Every hour, at its own random offset
        H->>O: For each state it serves, the statement from its configured address, and the lists it names
        H->>C: The statement and lists of each state that lists it, the revocation lists of their testers, and the statement of each state whose credentials it carries
        Note over O,C: Check the address scheme, the signer, the sequence number, the expiry and any hash, then swap in
    end
    Note over I,C: Phase 2, the check-in, per data client
    P-)O: Flights and cooperative zones, outside the protocol
    Note over O: Traffic inside a region the client covers
    O->>C: Check-in, signed, 24 h lease
    Note over C: Size, rate, format, version, audience, time, replay, lease, endpoints, certificate, signature, then one a minute
    Note over C: Then the OIS policy and a version of its manifest, not past its sunset
    C-->>O: Receipt, signed, with the client manifest
    Note over C: Record durably, then poll with area queries
    loop Every 12 h, or at once on a change
        O->>C: Renewal check-in, signed
        C-->>O: Receipt, signed
    end
    alt Traffic gone, or the client delisted
        O->>C: Check-out, signed, identity checks only
        C-->>O: Receipt, signed, the lease ends
    else No renewal and no check-out
        Note over C: The lease lapses, stop polling, warn of no data, alert
    end
```

*Figure: Lists and check-in, flow SD-5. Phase 1 runs every hour, whatever the traffic; phase 2 runs per data client, and only a check-out ends it quietly.*

```mermaid
flowchart LR
    CFG[Set by hand, for each state: the address of its statement, its trust anchors and its CA names]
    ST[Authority statement]
    DCL[Data-client list: the clients, the entities, the OIS policy]
    RL[Authority revocation list: withdrawn credentials]
    TRL[Tester revocation list: withdrawn compliance certificates]
    BM[Boundary-map file, checked against a hash set by hand]
    ERL[Entity revocation list: withdrawn delegations]
    ECL[Entity client list: the third-party clients it delegates to]
    CFG --> ST
    ST -->|client_list| DCL
    ST -->|revocation_list| RL
    ST -->|testers| TRL
    ST -->|boundary_maps| BM
    DCL -->|entities| ERL
    DCL -->|entities| ECL
```

*Figure: How one file leads to the next. A participant sets one address per state by hand; every other address comes from a signed list, and each file counts by its signature, never by where it was fetched.*

```mermaid
flowchart LR
    N[Not checked in: the client does not poll this OIS]
    C[Checked in: a lease of 24 h, the client polls]
    E[Ended: the client stops polling, and retires what it held from this OIS]
    L[Lapsed: the client stops polling, shows no data from this OIS with its last positions ageing, and alerts its team]
    N -->|traffic of its operators reaches a region the client covers, check-in then receipt| C
    C -->|every 12 h, or at once when its endpoints or operators change, renewal| C
    C -->|no traffic left there, or the client delisted, check-out| E
    C -->|no renewal and no check-out within 24 h| L
```

*Figure: The life of a check-in, for one OIS and one data client.*

## Walk-through

1. **Each issuer signs and publishes its own lists**: a state authority its statement, its data-client list and its revocation list; an entity that delegates its revocation list, and its client list if its state names one; a tester its revocation list. The HAPS Alliance hosts the common boundary-map file, which gives each region the state ICAO assigns it to; each statement pins it by its hash, and each receiver configures the same hashes. List hosts serve files and sign nothing.
2. **Every hour, at its own random offset, each participant fetches what it needs**, whole, with a conditional GET: an OIS, the statements of the states it serves and every list they name; a data client, the statement and lists of each state that lists it, the statement of each state whose credentials it carries, and the revocation lists of the testers of each state that lists it and requires or flags compliance. Each statement comes from the address configured for its state ([section 2](02-identity.md)).
3. **Before using a new copy, the receiver checks it**: that it came from an https address, who signed it and that the signer’s certificate passes, that its sequence number is higher than the copy held, whether or not that copy still counts, that it is not already past its expiry, and, for the boundary-map file, its hash against the one the receiver configured. Where a list was fetched from confers no trust: it counts by its signature. A new copy that fails is discarded and the old one kept; a copy held that has run out of its expiry counts as absent.
4. **An OIS checks in with each listed data client** of a state it serves once a flight or cooperative zone of its operators lies inside the shape of a region that state’s list covers for the client, read where the boundary map assigns it to that state. A client on several lists gets one check-in.
5. **The check-in names** the OIS’s endpoints, the operators with traffic in the client’s regions, its versions, its contacts and any compliance certificate a state that lists the client requires, for a lease of 24 h.
6. **The client checks it cheapest first**, who is checking in before what it claims: the OIS’s certificate, under the anchors of the state its ID names and at the minimum level of at least one list that names the client, then the OIS policy of each state that lists it ([section 4](04-compliance.md)) and a version of its manifest that the check-in lists and that is not past its sunset. An OIS keeps the identity its home state issued, wherever it operates, so a client that has not configured that state’s anchors refuses its check-in as a certificate failure, unsigned; an OIS that a state does not recognize takes a second ID under a state it does.
7. **It answers with a signed receipt** naming the operators it recorded and its version manifest, keeps the check-in durably, and polls the OIS with area queries while the lease holds.
8. **The OIS renews every 12 h**, and at once when its endpoints or operators change, and checks out when no traffic is left in the regions that the lists naming the client cover, or the client leaves those lists. The client alerts when a check-in names an endpoint it has not seen from that OIS, and stops polling an OIS whose lease lapses, keeping its last positions on show, ageing, under a “no data” warning.

## Worked example

This example is informative. It uses the cast of [section 0](00-introduction.md#the-example-used-throughout).

**The lists.** OIS X serves State A, so it configured State A’s statement address, anchors and CA names by hand. At each hourly fetch it gets Authority A’s [statement](examples/sb-list/authority-statement.claims.json), version 7, and from the addresses the statement gives, Authority A’s [data-client list](examples/sb-list/data-client-list.claims.json), version 12, and its revocation list. The data-client list names Client V, for regions XAAA, XAAB and XAAC, with its check-in address, and names Entity E with the address of its revocation list, which OIS X fetches too.

**The check-in.**

| Time (UTC) | What happens |
| --- | --- |
| 2 November, 13:40 | Flights and a cooperative zone of Operators A and B lie in regions that State A’s list covers for Client V. OIS X checks in with Client V ([claims](examples/sb-check-in/ois-x-check-in.claims.json)): its two endpoints, Operators A and B, core 0.0, its contacts, its compliance certificate, and a lease to 13:40 on 3 November. |
| 13:40:01 | Client V runs its checks, cheapest first, and all pass. It answers with a signed receipt ([claims](examples/sb-check-in-receipt/client-v-receipt.claims.json)), bound to the check-in by its ID and hash: the same lease end, both operators recorded, and its manifest. It keeps the check-in, and starts polling OIS X with area queries. |
| 3 November, 01:40 | OIS X renews: a new check-in, and a new lease of 24 h. It renews again at 13:40. |
| 3 November, 18:20 | No traffic of its operators is left in Client V’s regions. OIS X checks out ([claims](examples/sb-check-in/ois-x-check-out.claims.json)): `check_out` true, and only the claims every message carries. Client V checks it for identity only, ends the lease, and answers with a receipt. |

**What changes the outcome.** Each row changes one thing, and names the vector that tests it.

| What changes | What happens | Vector |
| --- | --- | --- |
| A new copy of a list has a sequence number no higher than the copy held | The receiver discards it, and keeps the copy held | TV-LIST-010 |
| A fetch fails, and the copy held expired 31 s ago | Nothing usable is held: what the list covers is refused | TV-LIST-022 |
| State A’s data-client list, as fetched, is signed by Authority B | The receiver discards it, and keeps the copy held | TV-LIST-001 |
| The check-in’s lease ends 1 s short of 24 h | Client V refuses with an unsigned 400 `malformed` | TV-CI-015 |
| The check-in names five endpoints | Client V refuses with an unsigned 400 `malformed` | TV-CI-018 |
| A second check-in comes 59 s after the last one from OIS X | Client V refuses with an unsigned 429 and a `Retry-After` | TV-CI-024 |
| The check-in lists no version that Client V accepts | Client V refuses with a signed 400 `unsupported-version` that lists its manifest | TV-CI-074 |
| A renewal names an endpoint Client V has not seen from OIS X | Client V accepts, alerts its team, and sends an `endpoints-changed` fault report to the endpoint it last used with success | TV-CI-075 |
| A renewal only drops an endpoint | Client V accepts, and sends no report | TV-CI-077 |
| The check-out is in a core version Client V does not know | Client V accepts: a check-out is checked for identity only | TV-CI-069 |
| The receipt is bound to another check-in | OIS X discards it, and sends a `request-mismatch` fault report | TV-CI-084 |
| A cooperative zone reaches into a region of Client V while its flight is still outside | OIS X owes Client V a check-in | TV-CI-092 |

## Requirements

### The published files

| File | Signed by | Found at | Holds | Fetched by |
| --- | --- | --- | --- | --- |
| Authority statement, one per authority | That authority | The address each participant configures for its state | Its CAs, the regions it may grant with their basis and caps, the addresses of its other lists, its state’s testers, the boundary-map files it pins, its policy levels | An OIS, for each state it serves; a data client, that of each state that lists it or whose credentials it carries |
| Data-client list, one per authority | That authority | `client_list`, in its statement | Its clients, each with the entities it serves, its regions within its state’s FIRs, check-in address, version manifest and contacts; the CAs that certify them; its entities, each with its own CAs when they differ and the addresses of its revocation list and any client list; its state’s OIS policy and minimum level | An OIS, for each state it serves; a data client, each that lists it |
| Authority revocation list | That authority | `revocation_list`, in its statement | Withdrawn credentials and series | An OIS, for each state it serves; a data client, that of each state that lists it |
| Entity revocation list | That entity | `entities`, in the data-client list of each state that credentials it | Withdrawn delegations and series | An OIS |
| Entity client list | That entity | `entities`, in the data-client list of each state that names it | The third-party data clients it delegates to, each as a data-client list names a client | An OIS, for each state it serves; a data client it names |
| Tester revocation list | That tester | Its entry in the `testers` of a statement | Withdrawn compliance certificates | A data client that a state listing it holds to compliance |
| Boundary-map file | No one: each receiver configures the SHA-256 of each version, and each statement that uses it pins it | Hosted by the HAPS Alliance, each version at its own address | Each region’s shape and the state ICAO assigns it to | Any receiver, for each version that a statement it holds pins |
| CRL | Each CA | Its certificates’ CRL distribution point | Revoked certificates | Every participant ([section 2](02-identity.md)) |

Every list is one signed object of typ `sb-list+jwt`, whatever its kind: issuer, kind, `sb_ver`, sequence number, issued-at and entries, with a next update and an expiry that its issuer sets, both optional except that a revocation list always expires. CRLs keep their X.509 form.

**SB-0500** An issuer SHALL sign each list it publishes itself, as a compact JWS of typ `sb-list+jwt` whose claims are valid against [the list schema](schemas/lists/list.json).\
*Source: design 5.1, 3.33; S5.1; SD5-2, SD5-3, DI-4; decision 0028* · *Verified by: TV-LIST-025, TV-LIST-026*

**SB-0501** An issuer SHALL publish the lists of its role: as a state authority, its statement, its data-client list and its revocation list; as a state entity that delegates, its revocation list, and its client list when a state names one; as a tester, its revocation list.\
*Source: design 5.2, 3.33; S5.1; SD5-2, SD5-4, DI-1; decision 0028, 0043* · *Verified by: not testable by vector (a publication)*

**SB-0502** An issuer SHALL, as a state authority, list the data clients it authorizes, whichever state issued their identity, in a data-client list of its own, at the address its statement gives in `client_list`.\
*Source: design 5.3; S5.1; SD5-2, DI-14; decision 0028, 0042* · *Verified by: not testable by vector (a publication)*

**SB-0503** An issuer SHALL give in its data-client list, for each client, its participant ID, the entities it serves, the regions it covers among those the boundary map assigns to its state, its check-in address, a starting copy of its version manifest and its 24/7 operations and security contacts; once for the list, the CAs that certify its clients, an entry naming its own only when they differ; and in `entities`, each entity it credentials that delegates, with its revocation list’s address, its own CAs when they differ from the list’s, and the address of its client list if it keeps one.\
*Source: design 5.4; S5.1; DI-3, SD6-1, SD4-1, SD1-2, SD2-1, SD13-1; decision 0041, 0042, 0043, 0044* · *Verified by: TV-LIST-027*

**SB-0509** A data client SHALL hold one participant ID per system, from the state that issued its identity, however many states list it, and give each of them the same check-in address, version manifest and contacts.\
*Source: design 5.16, 1.31, 2.30; decision 0042* · *Verified by: not testable by vector (how a client is listed)*

**SB-0516** An issuer MAY, as a state entity that delegates, publish a client list of kind `entity-clients`, signed by itself and valid against [the list schema](schemas/lists/list.json), naming the third-party data clients it delegates to as a data-client list names its clients, at the address that each data-client list naming it gives in `entities`.\
*Source: design 3.31, 5.8; SD5-4; decision 0043* · *Verified by: TV-AQ-045*

**SB-0517** A receiver SHALL read an entity’s client list with the minimum level, OIS policy and testers of the data-client list that names the entity.\
*Source: decision 0043* · *Verified by: TV-AQ-189, TV-CI-063, TV-CI-064, TV-CI-065, TV-CI-066*

**SB-0504** An issuer SHALL name no certificate in a list, and name each CA by its subject name, written as an RFC 4514 string.\
*Source: design 5.4, 5.5; SD10-5, SD6-1; decision 0005* · *Verified by: not testable by vector (an issuer’s duty; SB-0247 tests the comparison)*

**SB-0505** An issuer SHALL give every revocation list an expiry, `exp`.\
*Source: design 5.7, 3.34, 4.11; SD5-3, DI-4* · *Verified by: TV-LIST-026*

**SB-0506** An issuer SHALL pin in its statement’s `boundary_maps` each boundary-map file it uses, the current version first and the previous one second, by version, address and SHA-256.\
*Source: design 5.9, 3.9; S5.1; DI-11, SD6-2, SD5-1; decision 0006, 0028, 0034* · *Verified by: TV-LIST-029*

**SB-0507** An issuer SHALL pin a new boundary-map version from an AIRAC date, and keep the previous version pinned for one cycle, 28 days (P-09), after it.\
*Source: design 5.10; S5.2; DI-12; decision 0006* · *Verified by: not testable by vector (a publication over time)*

The signature, not the channel, makes a list valid: an issuer publishes online, at the address its statement or a data-client list that names it gives, or offline, such as in its Aeronautical Information Publication (AIP). A state adds or removes a data client on its own, with no one else’s signature, and may list a client whose identity another state issued, naming that state’s CA. An entity’s client list counts only within that entity’s credentials from the state whose list names it, in that state’s FIRs, at that state’s minimum level and under its OIS policy, and names no entities: lists chain one level deep. Data-client lists are public, and in V0 an OIS serves only the clients they name: a client that no list names gets no check-in and no answer (SB-0640). No list of OISs is published, and being listed confers no trust. In trials, mock states’ files are hosted wherever the trial chooses.

In V0 the boundary-map file is one common, frozen file of flight information regions, each with its own shape, with no buffer, and the state that ICAO’s regional air navigation plans assign it to, computed once and used by every participant. The HAPS Alliance hosts it, each version at its own address, and its publication of each version states the AIRAC date from which that version takes effect; it copies ICAO’s assignment without deciding any; the host signs nothing, each receiver configures each version’s hash itself, and a changed file matches no pin. Whether its region shapes may be shared is ICAO’s call: if not, each participant fetches the release from ICAO, and the file pins only its version and hash.

### The hourly refresh

**SB-0510** A receiver SHALL fetch each list whole, with a conditional GET, so that an unchanged file costs nothing.\
*Source: design 5.14; S5.2; DI-2* · *Verified by: not testable by vector (HTTP behaviour)*

**SB-0511** The OIS SHALL fetch every hour (P-06), at its own random offset within the hour, for each state it serves: each authority’s statement from the address configured for that state, the data-client list and revocation list at the addresses the statement gives, and each entity’s revocation list and client list at the addresses the data-client list gives.\
*Source: design 5.15, 3.35; S5.2; SD5-3, SD5-4, DI-6, TM-5; decision 0028, 0036, 0043* · *Verified by: not testable by vector (timing)*

**SB-0512** A data client SHALL fetch every hour (P-06), at its own random offset within the hour: the statement, data-client list and revocation list of each state that lists it, a state whose data-client list names an entity whose client list names the client included, and the client list of each entity that names it; the statement of each state whose credentials it carries; and, for each state that lists it and requires or flags compliance, the revocation list of each tester that state’s statement names.\
*Source: design 5.16, 3.35, 4.23; S5.3; SD5-3, SD2-1; decision 0028, 0032, 0042, 0043, 0055* · *Verified by: not testable by vector (timing)*

**SB-0513** A receiver SHALL fetch a boundary-map file only when a statement it holds pins a version at a SHA-256 it configured (SB-0536) for which it holds no file.\
*Source: design 5.15, 5.16; S5.2; DI-11; decision 0006, 0044* · *Verified by: not testable by vector (timing)*

**SB-0514** A receiver SHALL load by hand a list its issuer publishes offline, and check it as it checks a fetched one.\
*Source: design 5.17, 5.1; SD5-3, DI-6* · *Verified by: not testable by vector (an operating procedure)*

**SB-0518** An issuer SHALL, when it publishes a list offline, set a `next_update` and an expiry that fit its publication cycle.\
*Source: design 5.17, 5.21; SD5-3; decision 0055* · *Verified by: not testable by vector (a publication)*

**SB-0515** A receiver MAY fetch a list sooner than its hourly turn, on a tip for instance.\
*Source: design 5.17; SD5-3, SD10-3* · *Verified by: not testable by vector (a permission)*

**SB-0519** A receiver SHALL, after a change to what it configures for a state (SB-1024), fetch that state’s lists at once.\
*Source: design 10.23; SD10-3; decision 0036, 0055* · *Verified by: not testable by vector (timing)*

The random offset keeps receivers from all reaching a host at once, and the hourly fetch sets the one-hour limit on a withdrawal from a list published online; a list published offline lands when its receivers load it, within the cycle its issuer sets (SB-0518). CRLs are fetched every hour too, and a CA’s certificates refused once its last good CRL is 24 h (P-08) past its next update ([section 2](02-identity.md), SB-0260 to SB-0264).

### Checking and keeping copies

**SB-0535** A receiver SHALL use a list only when it is a compact JWS of typ `sb-list+jwt` whose claims are valid against [the list schema](schemas/lists/list.json), of the issuer and kind it was fetched or loaded as.\
*Source: design 5.19, 5.23, 3.36; S5.4; SD5-3, SD5-4* · *Verified by: TV-ENV-023, TV-ENV-034, TV-LIST-025, TV-LIST-026, TV-LIST-027, TV-LIST-028, TV-LIST-029, TV-LIST-033, TV-VER-007, TV-VER-008*

**SB-0520** A receiver SHALL fetch lists and boundary-map files only from addresses that meet the rule SB-0546 sets for endpoints.\
*Source: design 5.19, 5.31; S5.4; SD5-8, LF-5* · *Verified by: TV-LIST-024*

**SB-0521** A receiver SHALL use an authority statement only when its signer is the authority configured for its state and passes the certificate check of section 2.\
*Source: design 5.19, 3.36; S5.4; SD5-3; decision 0028, 0035, 0036* · *Verified by: TV-AQ-030, TV-AQ-033, TV-CI-138, TV-LIST-030, TV-LIST-031*

**SB-0522** A receiver SHALL use an authority’s data-client list or revocation list only when it is signed by that authority, as its statement is, and only while it holds a statement of that authority that counts (SB-0521): without one, neither list counts, as if it had never been fetched, a copy fetched meanwhile being held and counting once a statement does.\
*Source: design 5.19, 3.36; S5.4; SD5-3; decision 0028, 0065, 0066* · *Verified by: TV-AQ-185, TV-CI-138, TV-CI-139, TV-LIST-001, TV-LIST-002, TV-LIST-003, TV-LIST-011, TV-LIST-012, TV-PKI-014*

**SB-0523** A receiver SHALL use an entity’s revocation list or client list only when it is signed with a valid certificate carrying the participant ID under which the data-client list that names it files it, through a CA that list names for it (SB-0247), wherever it was fetched from: the address that list gives says where to look and confers no trust.\
*Source: design 5.19, 3.36; S5.4; SD5-4; decision 0041, 0043, 0050* · *Verified by: TV-LIST-004, TV-LIST-005, TV-LIST-006, TV-LIST-042*

**SB-0524** A data client SHALL use a tester’s revocation list only when it is signed by that tester, through a CA its tester entry names.\
*Source: design 5.19, 4.24; S5.4; SD5-3, SD2-1* · *Verified by: TV-LIST-007, TV-LIST-008*

**SB-0525** A receiver SHALL hold one copy of a list per issuer and kind, wherever it fetched or loaded it, and use a new copy only when its `seq` is higher than that of the copy it holds, whether or not that copy still counts.\
*Source: design 5.19, 3.36, 4.24; S5.4; SD5-3; decision 0050, 0055* · *Verified by: TV-LIST-009, TV-LIST-010, TV-LIST-012, TV-LIST-016, TV-LIST-031, TV-LIST-038, TV-LIST-039, TV-LIST-045, TV-LIST-046, TV-LIST-047, TV-LIST-048, TV-LIST-061*

**SB-0538** A receiver SHALL raise an alert when two copies of one issuer and kind carry the same `seq` and differ in their claims, a copy signed again with the same claims not differing, and keep the copy it held.\
*Source: design 5.19; SD5-4; decision 0055, 0066* · *Verified by: TV-LIST-045, TV-LIST-061*

**SB-0526** A receiver SHALL use a boundary-map file for a statement’s pin only when the file’s SHA-256 matches that pin and the file is valid against [the boundary-map schema](schemas/lists/boundary-map.json), and alert its team when a file that matches the pin is not.\
*Source: design 5.19, 5.9; S5.4; DI-11; decision 0006, 0034, 0066* · *Verified by: TV-LIST-034, TV-LIST-035, TV-LIST-036, TV-LIST-037, TV-LIST-055, TV-LIST-056*

**SB-0536** A receiver SHALL configure the SHA-256 of each version of the common boundary-map file it accepts, checked as SB-0201 checks an anchor, count a statement’s pin of that version only when its hash matches, and alert its team when it does not.\
*Source: design 5.9, 5.11; DI-11; decision 0044* · *Verified by: TV-AQ-044, TV-LIST-036, TV-LIST-037*

**SB-0539** A receiver SHALL stop accepting a version of the common boundary-map file 28 days (P-09) after a newer version takes effect, by removing the hash it configured for the older version (SB-0536).\
*Source: design 5.10; decision 0060* · *Verified by: not testable by vector (a change of configuration over time; TV-AUTH-021 tests a pin whose hash is not configured)*

**SB-5506** A receiver SHALL alert its team when a shape of a boundary-map file it uses has crossing edges, a repeated vertex or a last vertex equal to its first (SB-0662), and go on using the file: the shape is its editor’s to correct, in a new version.\
*Source: decision 0044, 0066* · *Verified by: TV-LIST-055*

**SB-0537** A receiver SHALL read the regions a list entry covers for a client only where the boundary map, in the current version of the listing state’s statement, assigns them to that state, and ignore the others.\
*Source: design 5.25; decision 0042, 0044* · *Verified by: TV-CI-089*

**SB-0527** A receiver SHALL use a list whose core major version it supports, ignoring the fields and profiles it does not know, and discard one whose core major version it does not support.\
*Source: design 13.3, 13.11; decision 0010* · *Verified by: TV-LIST-013, TV-LIST-014, TV-VER-013*

**SB-0528** A receiver SHALL discard a new copy that fails any check of SB-0520 to SB-0527 or SB-0535, the want of a statement that counts apart (SB-0522), that is already past its expiry (SB-0531), or whose signer’s certificate fails the check of section 2 for any reason, and keep the copy it held.\
*Source: design 5.20; S5.4; LF-6; decision 0050, 0066* · *Verified by: TV-ENV-034, TV-LIST-001, TV-LIST-002, TV-LIST-009, TV-LIST-010, TV-LIST-011, TV-LIST-013, TV-LIST-024, TV-LIST-025, TV-LIST-032, TV-LIST-033, TV-LIST-035, TV-LIST-038, TV-LIST-039, TV-LIST-040, TV-LIST-043, TV-LIST-044, TV-LIST-060, TV-LIST-062, TV-VER-007, TV-VER-008*

**SB-0529** A receiver SHALL keep its last good copy of a list when a fetch fails, until that copy’s own expiry, if it has one.\
*Source: design 5.21, 3.37; S5.2; SD5-3, DI-6, LF-6* · *Verified by: TV-LIST-021, TV-LIST-022, TV-LIST-023*

**SB-0530** A receiver SHALL raise an alert when a list’s next update passes with no new version fetched.\
*Source: design 5.21, 3.37; S5.2; LF-6* · *Verified by: not testable by vector (an alert)*

**SB-0531** A receiver SHALL count a copy of a list it holds that is past its expiry as absent, and refuse what it covers; a new copy already past its expiry is discarded (SB-0528).\
*Source: design 5.21, 5.7, 3.34; S5.2; SD5-3; decision 0050* · *Verified by: TV-AQ-039, TV-LIST-040, TV-LIST-041*

**SB-0532** A receiver SHALL count a copy of a list it holds as absent once its signer’s certificate has expired, unless its issuer has signed it again, as a new copy with a higher `seq` (SB-0525).\
*Source: design 5.7, 3.34; SD5-3, DI-4; decision 0050* · *Verified by: TV-LIST-015, TV-LIST-016, TV-LIST-062*

**SB-0533** A receiver SHALL count as absent at once a copy it holds whose signer’s certificate, or a CA certificate on its path, is revoked, and keep its `seq` (SB-0525), unless, for each certificate revoked, it fetched the copy before the invalidity date that the certificate’s CRL entry gives, or, when the entry gives none and its reason is superseded or cessation of operation, before its revocation time (SB-1022).\
*Source: design 5.22; S5.2; SD10-2, LF-6; decision 0050, 0055, 0058, 0065* · *Verified by: TV-LIST-017, TV-LIST-018, TV-LIST-019, TV-LIST-020, TV-LIST-047, TV-LIST-048, TV-LIST-049, TV-LIST-050, TV-LIST-051, TV-LIST-052, TV-LIST-053, TV-LIST-054, TV-LIST-057, TV-LIST-058, TV-LIST-059, TV-LIST-062, TV-PKI-044*

**SB-0534** A receiver SHALL keep its list fetch times across restarts.\
*Source: design 5.22; CK-13, SD10-2* · *Verified by: not testable by vector (behaviour across a restart)*

A copy with no expiry never runs out, but stops counting when its signer’s certificate expires unless its issuer signs it again with a higher `seq`. A list is fetched where its statement or data-client list says, but the address says only which state vouches for it: a receiver holds one copy of each issuer and kind, whichever address it came from. A new copy is another matter: whatever its signer’s certificate fails, it is discarded and the copy held kept (SB-0254); SB-0532 and SB-0533 are about a copy already held, as is SB-0263: a copy whose signer’s CA has a CRL past its grace counts as absent too, and counts again once a good CRL arrives (SB-0266). What a list covers is refused once it counts as absent: a statement’s credentials count for nothing, a data-client list’s clients are unknown at gate 3 unless another list names them, and every authorization whose issuer has no revocation list counts for nothing (SB-0335). Delisting a client stops that state’s credentials for it (SB-0354) and its check-ins for that state’s regions; once no list names it, the OIS checks out (SB-0577) and gate 3 turns its queries away within the hour (SB-0640). Credentials and revocation still decide what a listed client may see.

### When an OIS checks in

**SB-0540** The OIS SHALL check in with each data client that a list of a state it serves names, that state’s data-client list or an entity’s client list it names, once a flight of an operator it answers for lies inside, or a cooperative zone of one, current or superseded and not yet ended, intersects, the shape of a region that list covers for the client (SB-0537), in the current boundary-map version of that state’s statement.\
*Source: design 5.25, 5.26; S5.6; SD5-5, DI-7, DI-14; decision 0042, 0043, 0055, 0056* · *Verified by: TV-CI-088, TV-CI-089, TV-CI-091, TV-CI-092, TV-CI-094, TV-CI-095, TV-CI-096, TV-CI-097, TV-CI-098, TV-CI-129, TV-CI-130, TV-CI-133, TV-CI-134*

Checking in is the OIS’s duty in every state where it operates: there is no global list of OISs, and an OIS that fails to check in is in breach, as an aircraft that fails to call air traffic control is today. Which states an OIS serves is its own choice, under those states’ rules. A cooperative zone covers the coming hours, so it usually triggers the check-in before its flights arrive, and a superseded one keeps the check-in until its end time as a current one does; a flight without one triggers it once it is inside the region. Discovery stays behind this interface, which a later directory could replace without changing the query interface (SB-0126).

### What a check-in carries

**SB-0541** The OIS SHALL send each check-in by POST to the check-in address of the client’s list entries (SB-0574), as a compact JWS of typ `sb-check-in+jwt` with the header of section 1, in `application/jose`.\
*Source: design 5.28; S5.7; SD6-10, TS-4; decision 0042* · *Verified by: TV-CI-088, TV-CI-090*

**SB-0542** The OIS SHALL give every check-in, other than a check-out, claims valid against [the check-in schema](schemas/messages/check-in.json): issuer, audience, issued-at, ID and version; the lease end; its endpoints; the versions it supports; any compliance certificate that a state listing the client requires or flags; the operators it answers for there; and its 24/7 operations and security contacts.\
*Source: design 5.29; S5.7; SD5-5, SD5-6, SD2-1, S13.4, VT-1; decision 0011, 0042* · *Verified by: TV-CI-088, TV-CI-089, TV-CI-090, TV-CI-091, TV-CI-092, TV-CI-094, TV-CI-095, TV-CI-096, TV-CI-097, TV-CI-098, TV-CI-133*

**SB-0543** The OIS SHALL set the `lease_until` of every check-in, other than a check-out, to exactly its `iat` plus 24 h (P-18).\
*Source: design 5.29; S5.7; SD5-6* · *Verified by: not testable by vector (an OIS’s duty; SB-0556 tests the refusal)*

**SB-0544** The OIS SHALL name in a check-in only the operators it answers for that have a flight inside, or a cooperative zone, current or superseded and not yet ended, intersecting, the client’s regions, each as its own shape.\
*Source: design 5.55, 5.29; S5.6; SD5-5, DI-5, SD11-1; decision 0055, 0056* · *Verified by: TV-CI-091, TV-CI-129, TV-CI-133, TV-CI-134*

**SB-0545** The OIS MAY give an operator of its check-in a default expected minimum freshness, `freshness_s`, which each of that operator’s positions overrides.\
*Source: design 5.30; S5.7; TM-3, SD11-2* · *Verified by: not testable by vector (a permission)*

**SB-0546** The OIS SHALL name in every check-in, other than a check-out, 1 to 4 (P-20) endpoints, in failover order, each an https address on port 443 by host name, none resolving to a loopback, link-local or private address.\
*Source: design 5.31; S5.8; SD5-8, LF-5* · *Verified by: TV-CI-017, TV-CI-018, TV-CI-019*

**SB-0547** A receiver MAY allow other ports, and loopback, link-local or private addresses, in endpoints and list addresses, when its only trust anchors are test anchors, for local and continuous-integration testing.\
*Source: design 5.31; PK-13* · *Verified by: not testable by vector (a permission)*

**SB-0548** The OIS SHALL write each check-in in a version of the client’s latest manifest: the first time, that of one of its list entries, and after that, the one of the latest receipt.\
*Source: design 5.32; S13.4; SD13-1, VT-1; decision 0042* · *Verified by: not testable by vector (an OIS’s choice over time)*

**SB-0549** The OIS SHALL retry a check-in that got no answer or whose receipt it discarded (SB-0566), or a refusal of class Wait, waiting one minute (P-21) between tries, or the time a `Retry-After` gives when that is longer, act on any other refusal as its class says ([section 9](09-errors.md)), and log each failure.\
*Source: design 5.33, 4.28; S5.7; SD9-4; decision 0011, 0055, 0066* · *Verified by: not testable by vector (timing)*

### What the client checks

The client checks a check-in cheapest first, so that a stranger costs it one certificate check and one signature verification at most. Until the OIS’s certificate and signature validate, every refusal is unsigned and terse: the client does not yet know who is checking in. Time and replay follow section 1 (SB-0150, SB-0151). Of an endpoint, the client tests only its written form before then; where it resolves is tested once the signature has validated (SB-0557, SB-5502).

```mermaid
flowchart TB
    R[A check-in arrives]
    subgraph U[Refused unsigned: the client does not yet know who is checking in]
        C1[Size and per-address rate. Fails: 413 or 429]
        C2[In this order: format, version, the rest of the claims, audience, time, replay, lease, endpoints. Fails: 400 or 401]
        C3[OIS certificate, under the anchors of its ID’s state, at the minimum level of a list naming the client. Fails: 401]
        C4[Signature. Fails: 401]
    end
    C5[At most one check-in a minute from this OIS. Fails: 429, unsigned]
    subgraph S[Refused signed, bound to the check-in]
        C6[Blocked list, then the compliance certificate. Fails: 403]
        C7[A version of the manifest, not past its sunset. Fails: 400]
    end
    A[Receipt, signed, and the check-in recorded]
    R --> C1 --> C2 --> C3 --> C4 --> C5 --> C6 --> C7 --> A
```

*Figure: The client’s checks of a check-in, cheapest first. A check-out gets only its size, per-address rate, format, audience, time, replay, certificate and signature checks (SB-0578).*

**SB-0550** A data client SHALL check a check-in in the order of the figure of the client’s checks of a check-in: size and per-address rate; then format, version, the rest of the claims, audience, time, replay, lease and endpoints, in that order (as SB-0624 sets for a request); then the OIS’s certificate, its signature, the limit of one check-in a minute from that OIS, what the lists that name the client say of the OIS, and a version of the client’s manifest; a check-out only as far as SB-0578 sets out; and stop at the first check that fails.\
*Source: design 5.34, 5.36; S5.8; SD5-9; decision 0055* · *Verified by: TV-CI-002, TV-CI-022, TV-CI-026, TV-CI-027, TV-CI-028, TV-CI-029, TV-CI-067, TV-CI-099, TV-CI-132, TV-ENV-016, TV-ENV-017, TV-ENV-018, TV-ENV-019, TV-ENV-020, TV-ENV-021, TV-ENV-022*

**SB-0551** A data client SHALL refuse a check-in whose body exceeds 256 kB (P-23) with 413 `request-too-large`, before parsing it.\
*Source: design 5.34; S5.8; SD5-9* · *Verified by: TV-CI-002*

**SB-0552** A data client SHALL refuse a check-in from a network address over its per-address rate limit with 429 `rate-limited` and a `Retry-After` header, before parsing it.\
*Source: design 5.34; S5.8; SD5-9* · *Verified by: TV-CI-003*

**SB-0553** A data client SHALL refuse with 400 `malformed` a check-in that is not a compact JWS of typ `sb-check-in+jwt` with an allowed algorithm, or whose claims are not valid against the check-in schema once SB-0554’s version test has passed.\
*Source: design 5.34, 5.28, 5.29; S5.8; SD6-10; decision 0055* · *Verified by: TV-CI-004, TV-CI-005, TV-CI-006, TV-CI-007, TV-CI-017, TV-CI-131, TV-ENV-021, TV-ENV-022, TV-VER-006*

**SB-0554** A data client SHALL refuse with 400 `unsupported-version`, unsigned and listing the versions it supports, a check-in, other than a check-out, whose `sb_ver` names a core major, or a profile’s major, it does not support, whatever else in it fails its schema, before the OIS is authenticated; a check-in whose versions it cannot use is refused signed, as SB-0926 sets out, after the OIS policy.\
*Source: design 5.34, 5.36, 13.15; S5.8; decision 0010, 0052, 0055* · *Verified by: TV-CI-008, TV-CI-069, TV-CI-072, TV-CI-103, TV-CI-131, TV-VER-012, TV-VER-015, TV-VER-017*

**SB-0555** A data client SHALL refuse with 401 `unauthenticated` a check-in whose `aud` is not its own participant ID.\
*Source: design 5.34; S5.8; CK-12* · *Verified by: TV-CI-009, TV-CI-068, TV-CI-132*

**SB-0556** A data client SHALL refuse with 400 `malformed` a check-in, other than a check-out, whose `lease_until` is not exactly its `iat` plus 24 h (P-18).\
*Source: design 5.29, 5.34; S5.8; SD5-6* · *Verified by: TV-CI-015, TV-CI-016*

**SB-0557** A data client SHALL refuse with 400 `malformed`, before the OIS is authenticated, a check-in naming an endpoint whose written form breaks the rule of SB-0546.\
*Source: design 5.31, 5.34; S5.8; SD5-8, LF-5; decision 0055* · *Verified by: TV-CI-018, TV-CI-019*

**SB-5502** A data client SHALL test where each endpoint of a check-in resolves, against the rule of SB-0546, only once the signature has validated and before it applies the per-OIS limit (SB-0560), and refuse a check-in that fails it with a signed 400 `malformed`.\
*Source: design 5.31, 5.34; LF-5; decision 0055, 0066* · *Verified by: not testable by vector (the verifier models no name resolution)*

**SB-0558** A data client SHALL refuse with 401 `unauthenticated`, before verifying the signature, a check-in whose signing certificate fails the certificate check of section 2, under the anchors of the state its `iss` names (SB-0257) and, for a check-in other than a check-out, at the minimum level that at least one list naming the client sets (SB-0517), naming `iss` as its one participant ID, a client that no list names refusing here every check-in but a check-out.\
*Source: design 5.34; S5.8; SD5-9, SD1-2, CK-13; decision 0042, 0043, 0054, 0055, 0066* · *Verified by: TV-CI-020, TV-CI-021, TV-CI-022, TV-CI-065, TV-CI-104, TV-CI-105, TV-CI-119, TV-CI-127, TV-CI-138, TV-CI-139, TV-PKI-003, TV-PKI-026*

**SB-5504** A data client SHALL, when it refuses a check-in because it holds no anchors for the state the sender’s ID names, log it with that state’s code, unverified, and alert its team.\
*Source: design 5.34; decision 0054, 0055* · *Verified by: TV-CI-119*

**SB-0559** A data client SHALL refuse with 401 `unauthenticated` a check-in whose signature does not verify with the key of the first certificate of its `x5c`.\
*Source: design 5.34; S5.8; SD5-9* · *Verified by: TV-CI-023, TV-CI-027, TV-CI-071*

**SB-0560** A data client SHALL refuse with 429 `rate-limited`, unsigned and with a `Retry-After` header, a check-in, other than a check-out, that comes less than a minute (P-21) after the last check-in from the same OIS that it did not refuse for rate, a check-out not counting.\
*Source: design 5.34; S5.8; SD5-9; decision 0011, 0055* · *Verified by: TV-CI-024, TV-CI-025, TV-CI-070*

**SB-0561** A data client SHALL refuse a check-in whose `versions` hold no version that its manifest holds and that is not past its sunset with the signed 400 `unsupported-version` of SB-0926, listing its version manifest.\
*Source: design 5.35, 5.36; S5.8, S13.4; decision 0010, 0052, 0055* · *Verified by: TV-CI-074, TV-CI-101, TV-CI-102, TV-ERR-025*

**SB-0562** A data client SHALL answer each refusal of a check-in unsigned until the OIS’s certificate and signature have validated, and signed after that, bound to the check-in, except a 429 or a 503.\
*Source: design 5.36; S5.8; SD9-1, SD9-3* · *Verified by: TV-CI-002, TV-CI-003, TV-CI-004, TV-CI-005, TV-CI-006, TV-CI-007, TV-CI-008, TV-CI-009, TV-CI-010, TV-CI-011, TV-CI-013, TV-CI-015, TV-CI-016, TV-CI-017, TV-CI-018, TV-CI-019, TV-CI-020, TV-CI-021, TV-CI-022, TV-CI-023, TV-CI-024, TV-CI-026, TV-CI-027, TV-CI-028, TV-CI-065, TV-CI-068, TV-CI-071, TV-CI-072, TV-CI-074, TV-CI-104, TV-ENV-016, TV-ENV-017, TV-ENV-018, TV-ENV-019, TV-ENV-020, TV-ENV-021, TV-ENV-022, TV-PKI-003, TV-VER-006, TV-VER-012, TV-VER-017*

**SB-0563** A data client SHALL raise an alert when a check-in names an operator that another OIS’s check-in, still within its lease, also names.\
*Source: design 5.37, 5.56; S5.8; SD5-10, AC-2, AC-3, SD8-7* · *Verified by: not testable by vector (an alert)*

**SB-5503** The OIS SHALL, when it holds two participant IDs, check in with any one data client under one of them only.\
*Source: design 5.37; decision 0054, 0055* · *Verified by: not testable by vector (an OIS’s duty)*

### The receipt and what is recorded

**SB-0565** A data client SHALL answer a check-in it accepts with 200 and a compact JWS of typ `sb-check-in-receipt+jwt`, whose claims are valid against [the receipt schema](schemas/messages/check-in-receipt.json): the binding to the check-in, the lease end, the operators it recorded, which only a check-out’s receipt leaves out, and its version manifest.\
*Source: design 5.39; S5.9; SD5-7, SD13-1; decision 0055* · *Verified by: TV-CI-001, TV-CI-067, TV-CI-144*

**SB-0566** The OIS SHALL check a receipt as an answer is checked (SB-5616): its header, its claims against the receipt schema and its `sb_ver`, then its signature and its signer’s certificate, under the anchors of the state its signer’s ID names and, while a list names the client, through a CA and at the level of at least one such list, as gate 4 holds its requests (SB-0641), the anchors alone once no list names it, that its signer is the client checked in with, its audience, its binding to the check-in and its time (SB-0150), and a signed error received in place of a receipt as the receipt it stands in for (SB-0152).\
*Source: design 5.41, 5.39; S5.9; SD9-6; decision 0049, 0054, 0055, 0065* · *Verified by: TV-CI-080, TV-CI-081, TV-CI-082, TV-CI-083, TV-CI-084, TV-CI-085, TV-CI-086, TV-CI-087, TV-CI-100, TV-CI-107, TV-CI-108, TV-CI-109, TV-CI-110, TV-CI-111, TV-CI-112, TV-CI-113, TV-CI-114, TV-CI-115, TV-CI-117, TV-CI-118, TV-CI-120, TV-CI-124, TV-CI-125, TV-CI-136, TV-CI-137, TV-CI-141*

**SB-0564** The OIS SHALL discard a receipt as `content-invalid` whose lease end is not the check-in’s, or whose operators are not those the check-in named, compared as whole entries, each with the `freshness_s` the check-in gave it, in any order, a check-out’s receipt giving its own `iat` as its lease end and no operators.\
*Source: design 5.41, 5.39; decision 0011, 0055, 0066* · *Verified by: TV-CI-121, TV-CI-122, TV-CI-123, TV-CI-124, TV-CI-125, TV-CI-126, TV-CI-135, TV-CI-140, TV-CI-141, TV-CI-144*

**SB-0567** The OIS SHALL send a signed fault report, when a receipt fails its checks, to `{base}/statebridge/v0/fault-reports`, its base being the address the check-in went to, less `/statebridge/v0/check-ins`, as [section 9](09-errors.md) sets out: `malformed` for a receipt that is not the message expected, and none for a signed error, for a receipt whose `jti` cannot be read (SB-0933), or when the address the check-in went to does not end in `/statebridge/v0/check-ins`.\
*Source: design 5.41, 9.29; SD9-6; decision 0049, 0066* · *Verified by: TV-CI-081, TV-CI-082, TV-CI-083, TV-CI-084, TV-CI-085, TV-CI-086, TV-CI-087, TV-CI-107, TV-CI-108, TV-CI-110, TV-CI-117, TV-CI-118, TV-CI-120, TV-CI-121, TV-CI-122, TV-CI-123, TV-CI-126, TV-CI-135, TV-CI-136, TV-CI-140, TV-CI-142*

**SB-0568** The OIS SHALL take the manifest of each receipt in place of any copy it held of that client’s manifest, those of the lists that name it included.\
*Source: design 5.40; S5.9, S13.5; SD13-1, VT-1* · *Verified by: not testable by vector (an OIS’s state over time)*

**SB-0569** A data client SHALL record the OIS’s participant ID, endpoints and operators from each check-in it accepts, and hold the OIS to them, not to the certificate it signed with.\
*Source: design 5.42, 5.44; S5.10; SD5-8, DI-14, LF-1, SD10-1* · *Verified by: not testable by vector (a client’s state)*

**SB-0570** A data client SHALL keep its check-ins in durable storage, resume polling from them after a restart, and alert its staff when it restarts with none.\
*Source: design 5.43; S5.10; SD12-1* · *Verified by: not testable by vector (behaviour across a restart)*

**SB-0571** The OIS SHALL keep in full each check-in it sends and each receipt it receives.\
*Source: design 5.43; S5.10; SD12-1* · *Verified by: not testable by vector (storage)*

**SB-0572** A data client SHALL keep in full each check-in it accepts and each receipt it sends.\
*Source: design 5.43; S5.10; SD12-1* · *Verified by: not testable by vector (storage)*

**SB-0573** A data client SHALL receive check-ins at `{base}/statebridge/v0/check-ins`, the check-in address its list entries give.\
*Source: design 5.28, 9.29; S5.7; RQ-1; decision 0042* · *Verified by: not testable by vector (an endpoint’s presence)*

**SB-0574** The OIS SHALL keep one check-in with each data client, however many lists name it, and, when those lists give different check-in addresses and subject to SB-5501, try each address in turn until one returns a valid receipt, a refusal or no answer from one not stopping it from trying the next, and alert its team.\
*Source: design 5.28; decision 0042, 0055* · *Verified by: TV-CI-090*

**SB-5501** The OIS SHALL, once a valid receipt has come back from one of the check-in addresses of a client, send its renewals and its check-out to the address whose receipt it last validated, and try each address in turn again (SB-0574) only when that address fails or a list changes the addresses.\
*Source: design 5.28; decision 0050* · *Verified by: not testable by vector (where an OIS sends: the verifier models the check-ins an OIS owes, not the addresses it has used)*

The manifest in each receipt replaces any earlier copy, so a version change reaches every OIS within one lease. While the lease holds, the client polls the OIS with area queries ([section 6](06-area-query.md), SB-0600), and the OIS answers only for the operators of the latest receipt (SB-0671). Answers must come from an endpoint of the check-in, signed under the OIS’s participant ID (SB-0692), so the OIS can change keys without checking in again: the new chain travels in each message.

### Renewal, check-out and a lease that lapses

**SB-0575** The OIS SHALL renew its check-in with a client every 12 h (P-19), with a new check-in and a new 24 h lease, while its traffic still passes the test of SB-0540.\
*Source: design 5.45; S5.11; SD5-6, SD5-5* · *Verified by: not testable by vector (timing)*

**SB-0576** The OIS SHALL renew at once when its endpoints change, when an operator it answers for enters the client’s regions, or when it stops answering for an operator it named, and drop an operator that has left those regions at its next renewal at the latest.\
*Source: design 5.45, 5.56; S5.11; SD5-6, SD5-5, AC-2, SD8-7; decision 0055, 0056* · *Verified by: not testable by vector (timing)*

**SB-0577** The OIS SHALL check out, with a check-in carrying `check_out` true and only the claims every message carries, when no operator is left whose traffic passes the test of SB-0540, as when the lists of the states it serves no longer name the client, or it stops serving those states.\
*Source: design 5.46; S5.12; SD5-5, SD5-6, SD6-10, DI-8; decision 0011, 0042, 0055* · *Verified by: TV-CI-093, TV-CI-094, TV-CI-095, TV-CI-130*

**SB-0578** A data client SHALL check a check-out for identity only: its size, per-address rate, format, audience, time, replay, certificate, at no minimum level, and signature, with no check of its version, its OIS policy or the per-OIS limit.\
*Source: design 5.38, 5.47, 4.26, 13.21; S5.8, S5.12; SD5-6; decision 0055* · *Verified by: TV-CI-067, TV-CI-068, TV-CI-069, TV-CI-070, TV-CI-071, TV-CI-099, TV-CI-127, TV-CI-128, TV-CI-139, TV-VER-006*

**SB-0579** A data client SHALL end an OIS’s lease at once on a check-out it accepts, stop polling that OIS, and answer with a receipt whose `lease_until` is its own `iat`, naming no operators, even when it holds no check-in from that OIS.\
*Source: design 5.47; S5.12; SD5-6; decision 0011, 0055* · *Verified by: TV-CI-067, TV-CI-128*

**SB-0580** A data client SHALL, when a check-in it accepts names an endpoint it has not seen from that OIS, an endpoint seen being one named by any check-in it holds from that OIS, and it holds an earlier check-in from it, raise an alert, and send an `endpoints-changed` fault report (SB-0940) naming the new check-in and all the endpoints it names to the endpoint it last used with success, or else to the first endpoint of the latest earlier check-in.\
*Source: design 5.48, 9.32; S5.11; SD10-4, SD9-6; decision 0011, 0050, 0055, 0066* · *Verified by: TV-CI-075, TV-CI-076, TV-CI-079, TV-CI-116*

**SB-0581** A data client SHALL NOT send `endpoints-changed` for a check-in that only drops an endpoint, or brings back one it has seen from that OIS (SB-0580).\
*Source: design 5.48; S5.11; SD10-4; decision 0050* · *Verified by: TV-CI-077, TV-CI-078*

**SB-0582** The OIS SHALL, before maintenance on an endpoint, renew without that endpoint, and renew with it once the maintenance is done.\
*Source: design 5.49; S5.11, S11.7, S11.8; SD11-4, LF-8* · *Verified by: not testable by vector (an operating procedure)*

**SB-0583** A data client SHALL stop using an endpoint at once when a renewal drops it.\
*Source: design 5.49; S5.11; SD11-4* · *Verified by: not testable by vector (a client’s behaviour over time)*

**SB-0584** A data client SHALL keep an OIS that stops answering checked in, and keep polling it, until its lease runs out, unless a check-out, the OIS policies of the states that list it (SB-0435) or the revocation of the certificate it checked in with ([section 10](10-rotation-and-revocation.md)) ends the check-in first, the certificate’s later expiry not ending it.\
*Source: design 5.50, 4.29, 10.33; S5.13; SD5-6, LF-4, SD8-2; decision 0042, 0055* · *Verified by: not testable by vector (a client’s behaviour over time)*

**SB-0585** A data client SHALL, when a lease runs out on its own clock, with 30 s (P-01) of leeway, with no renewal and no check-out, end the check-in: it stops polling the OIS (SB-0600), logs an alert, and shows what SB-1016 and SB-1116 set out.\
*Source: design 5.51; S5.13; SD5-6, SD8-3; decision 0055, 0065* · *Verified by: not testable by vector (a client’s behaviour over time)*

**SB-0586** The OIS SHALL keep its logs and evidence for their retention period after it stops checking in.\
*Source: design 5.52; S5.12; LF-9* · *Verified by: not testable by vector (storage)*

A check-in is judged on its signing certificate when it is received: the certificate’s later expiry does not end it, its revocation does (SB-0584, SB-1011); a sunset is applied at each check-in and each renewal (SB-1325). An OIS never goes dark on purpose: one with a single endpoint keeps it up. A crashed OIS stays checked in, and once it stops answering it shows as “no data from OIS X since T” after 3 failed polls or 30 s (P-36, P-37), never as an empty sky ([section 8](08-fan-out.md)). The real OIS ignores an `endpoints-changed` report about a change it made itself; a thief who checks in with a stolen key and endpoints of its own is found out within seconds, and revocation undoes it.

### Operators

Operators send their flights’ data and cooperative zones to their OIS under their own arrangement, outside the protocol, and the OIS answers for them: checking who they are is its own business. V0 has no operator designations and no operator certificates. The client takes the OIS’s word for the operators its check-in names, and a false claim is misconduct, answered by revoking the OIS’s certificate. One OIS may serve many operators; an operator uses one OIS at a time, and a client alerts while two OISs claim one (SB-0563). Operators reveal themselves only where they fly. The Operator Bridge keeps its own operator discovery, and shares with the State Bridge the certificate profile, the message envelope and the flight ID.

## Messages

| Message | Typ | Schema | Example |
| --- | --- | --- | --- |
| Check-in | `sb-check-in+jwt` | [check-in.json](schemas/messages/check-in.json) | [claims](examples/sb-check-in/ois-x-check-in.claims.json), [JWS](examples/sb-check-in/ois-x-check-in.jws) |
| Check-out | `sb-check-in+jwt` | [check-in.json](schemas/messages/check-in.json) | [claims](examples/sb-check-in/ois-x-check-out.claims.json), [JWS](examples/sb-check-in/ois-x-check-out.jws) |
| Receipt | `sb-check-in-receipt+jwt` | [check-in-receipt.json](schemas/messages/check-in-receipt.json) | [claims](examples/sb-check-in-receipt/client-v-receipt.claims.json), [JWS](examples/sb-check-in-receipt/client-v-receipt.jws); for a check-out, [claims](examples/sb-check-in-receipt/client-v-check-out-receipt.claims.json), [JWS](examples/sb-check-in-receipt/client-v-check-out-receipt.jws) |
| Signed error | `sb-problem+jwt` | [problem.json](schemas/messages/problem.json) | [claims](examples/sb-problem/ois-not-authorized.claims.json), [JWS](examples/sb-problem/ois-not-authorized.jws) |
| Unsigned error | `application/problem+json` | [unsigned-problem.json](schemas/common/unsigned-problem.json) | [body](examples/problem-details/clock-skew.json) |
| Statement, data-client list, entity client list, revocation list | `sb-list+jwt` | [list.json](schemas/lists/list.json) | [statement](examples/sb-list/authority-statement.claims.json), [data-client list](examples/sb-list/data-client-list.claims.json), [another state’s listing](examples/sb-list/data-client-list-another-state.claims.json), [a list naming an entity’s client list](examples/sb-list/data-client-list-naming-client-list.claims.json), [entity client list](examples/sb-list/entity-client-list.claims.json), [revocation list](examples/sb-list/revocation-list.claims.json) |
| Boundary-map file | None: unsigned, pinned by SHA-256 | [boundary-map.json](schemas/lists/boundary-map.json) | In the test kit |

The check-in address is `{base}/statebridge/v0/check-ins`, in the [OpenAPI file](api/openapi.yaml). The example check-in from OIS Y is signed with ES384 and carries no compliance certificate; the signed error refuses it under a policy that requires one.

## Errors

| Where | Code | HTTP | Signed |
| --- | --- | --- | --- |
| Size | `request-too-large` | 413 | No |
| Per-address rate; one check-in a minute per OIS | `rate-limited` | 429, with `Retry-After` | No |
| Any check, overload | `unavailable` | 503 | No |
| Format, lease, the written form of an endpoint | `malformed` | 400 | No |
| Where an endpoint resolves | `malformed` | 400 | Yes |
| Format: a core major, or a profile’s major, the client does not support | `unsupported-version` | 400 | No |
| Time | `clock-skew` | 401 | No |
| Audience, replay, certificate (an OIS below the level of every list included), signature | `unauthenticated`, whichever check failed | 401 | No |
| OIS policy | `ois-blocked`, `ois-not-authorized` | 403 | Yes |
| A version of the manifest, not past its sunset | `unsupported-version`, with the client’s manifest | 400 | Yes |

An OIS reports a receipt that fails its checks, and a client a check-in that names a new endpoint, with a signed fault report ([section 9](09-errors.md)).

## Rationale

- **A check-in, not a directory of OISs.** Data clients are easier to discover than operators, which come and go; as on calling air traffic control on entry, the OIS announces itself where its traffic is. Only client lists signed by a state, or by an entity a state names, are published, so flights are never revealed to a rogue client, and operators reveal themselves only where they fly (DI-14, DI-7, DI-5, SD5-5).
- **One client list per authority, a client on each that authorizes it.** Each state says who speaks for it and which clients it authorizes, without waiting for anyone else, and publishes where it chooses, in regulations, its AIP or elsewhere. A client that several states authorize keeps one identity and one check-in, and each listing is read in its own state’s terms (SD5-2; decision 0028, decision 0042).
- **Lists one level deep.** An entity lists the vendors it delegates to, as it already withdraws its delegations, so its state need not list each one; one level keeps every chain short (decision 0043).
- **The issuer sets freshness.** A state may publish offline and decides when its lists expire, if at all; the protocol does not control that (SD5-3).
- **No statement, no lists.** An authority’s lists are read through its statement, which gives the boundary-map version that decides which regions an entry covers, what the list’s minimum level means and which testers stand behind its OIS policy. A list whose statement does not count is therefore treated as one never fetched, which leaves one case to build and test, not two (decision 0065, point 4).
- **No list, no trust.** A takedown never cuts a copy a receiver already holds, so hiding a file can delay a new withdrawal but never undo an old one, with no central host for these lists (SD5-4, SD4-1).
- **The region triggers the check-in, with no buffer.** Cooperative zones are optional, so the trigger cannot rest on them alone: a flight inside the region triggers it. Each position falls under one state’s terms, and a state learns of a platform coming towards it from its cooperative zone, which is what air traffic control deconflicts from; a zone that intersects the region still triggers the check-in (SB-0540). The buffer may return in a later version (SD5-5; decision 0056).
- **A long lease and an explicit check-out.** A crashed OIS cannot renew and would vanish, so the lease is long and only an explicit check-out says it has gone; the check-out skips policy and version checks, so it is never refused (SD5-6).
- **A signed receipt.** Checking in is the OIS’s duty, and the receipt is its proof; the client already signs its requests, so it needs no new key (SD5-7).
- **Names, not keys.** The client holds the OIS to its participant ID, so a key change needs no one but the holder to act (SD5-8, SD10-1).
- **Certificate before signature.** No list names a checking-in OIS in advance, so there is no cheap name check; checking the certificate path first means a stranger costs one verification at most (SD5-9).
- **No operator designations.** As in Network Remote ID (ASTM F3411), each provider authenticates its own operators, and trust rests on the OIS’s certificate; the cost is that a client cannot verify an OIS’s claim to serve an operator, hence the alert when two claim the same one (SD5-10).
- **The endpoint-change alert.** A thief with an OIS’s key could check in naming its own endpoints; the report to the previous address tells the real OIS within seconds. Confirming a change through an old endpoint was declined, since it would block replacing a dead one (SD10-4).
- **Several check-in addresses, a small exposure accepted.** When the lists naming a client give it different check-in addresses, the OIS tries them in no stated order (SB-0574), so a stale address can receive the OIS’s endpoints and contacts and the operators in the client’s regions, though no positions; V0 accepts this small leak, and the order is left to V1 (the open items; decision 0042).
- **Maintenance by renewal.** An OIS cannot drop offline for maintenance; it names another endpoint, or stays up (SD11-4).
- **The manifest rides in the receipt.** A state decides by regulation which versions its clients accept, and every OIS learns of a change within one lease (SD13-1).

## Design rules kept informative

| Design rule | Why |
| --- | --- |
| 5.25 | The design’s buffer around every named region (principle 15, 3.9, 6.47, 7.22; CK-7), set aside in V0 by decision 0056: a region is its own shape |
| 5.6 | Which clients a state lists is its own choice: a note under “The published files”. The design’s unlisted client, arranged privately with an OIS, is left out of V0 by decision 0065, point 7: a state’s credentials count only for a client it lists (decision 0042), so V0 serves listed clients only |
| 5.11 | Whether ICAO allows the region shapes to be shared, outside the protocol: a note under “The published files” (decision 0034) |
| 5.13 | Superseded by decision 0028: where a trial hosts its files is the trial’s choice, and a list host signs nothing |
| 5.18 | Section 2 states CRLs: SB-0260 to SB-0264, and P-07 |
| 5.24 | A consequence of SB-0577 and SB-0640, noted under “Checking and keeping copies” |
| 5.27 | An architecture principle, which SB-0126 states |
| 5.53, 5.54 | What V0 leaves outside the protocol, operator designations included: a note under “Operators” |
| 5.57 | The Operator Bridge’s own discovery, outside this specification |
