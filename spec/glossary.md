# Glossary

*Normative. Working draft for discussion.*

One term per concept, used the same way in every section.

## Terms

| Term | Meaning |
| --- | --- |
| 4D Operating Zone (4DOZ) | The name Europe gives a cooperative zone. |
| Anomaly | A difference that a data client finds between a verified answer and its own rerun of what the chains allow: a flight, cooperative zone or request item that does not belong, or one dropped that the chains would keep, with its reason: `operator`, `area`, `credentials`, `payload`, `area-applied` or `dropped`. It may lead to a fault report. |
| Area applied | What an OIS answers for: the request items kept or partly outside, within what the valid chains allow. The OIS states it as an expression the client can rerun, not as a polygon. |
| Authority statement | A state authority’s own signed statement: its CAs, the regions it may grant with their basis and caps, which count only where the boundary map assigns them to its state, the addresses of its other lists, the testers its state recognizes, and the boundary-map versions it uses. An OIS trusts the statements of the states it chose to serve. |
| Authorization | A signed statement of rights, of typ `sb-authorization+jwt`: a credential or a delegation. |
| Boundary-map file | The common reference file of regions: each region’s shape and the state that ICAO’s regional air navigation plans assign it to. It is unsigned, and pinned by its SHA-256 by each receiver and in each authority statement that uses it. |
| Cap | A limit on a region of an authority statement, naming the only scopes its authority may grant there. A state narrows a region this way, such as a high-seas one, with no change to any authorization. |
| Chain | An authorization chain: one or two links, a credential, and the delegation derived from it when the client is a third party. |
| Check-in | An OIS’s signed message telling a data client it has traffic in the client’s regions, with its endpoints and the operators it answers for. It holds for a 24 h lease, renewed every 12 h; a check-out ends it. |
| Check-out | A check-in carrying `check_out` true, which ends the OIS’s lease with a data client at once. The client checks it for identity only, on its certificate and signature, so it is never refused over policy, level or versions. |
| Class | What a code tells its sender to do next: wait and retry, fix its own system, or stop until the next hourly list refresh or a new credential. |
| Completeness | Whether an OIS’s picture of an operator is complete; if not, since when it is sure of it. |
| Compliance certificate | A tester’s signed statement, of typ `sb-compliance+jwt`, that an OIS’s software passed the test suite for the versions it lists. The OIS carries it in its check-ins. |
| Cooperative area | The name the United States gives a cooperative zone. The specification does not shorten it, since CA stands for a certification authority. |
| Cooperative zone (CZ) | An operator’s statement of where a flight, or a group of flights, will stay in the near term. Immutable: a change creates a new zone. It is current or superseded. The United States calls it a cooperative area and Europe a 4D Operating Zone (4DOZ); the cooperative zone is the neutral name drawn from both, and the three names are interchangeable. The wire names follow it: `cooperative_zones`, `zone_id`, `zone_ids` and the CooperativeZone schema. |
| Credential | The first link of a chain: an authorization from a state authority to a state entity. |
| Current cooperative zone | A cooperative zone that its operator has not superseded and whose end time has not passed, including one that has not started yet. |
| Cycle | One round of a data client’s polling: one request to each OIS it asks, all sent at once; the requests of a cycle may share a cycle ID. |
| Data-client list | A state authority’s signed list of the data clients it authorizes in its airspace, whichever state issued their identity, the CAs that certify them, the entities it credentials, with the address of any entity client list, and its state’s OIS policy and minimum assurance level. A client is on the list of each state that authorizes it, or on the client list of an entity that list names. |
| Delegation | The second and last link of a chain: an authorization from a state entity to a third-party data client, naming its credential’s series. |
| Down | An OIS counts as down after 3 failed polls in a row, or 30 s without a verified answer, once every endpoint of its check-in has been tried. The client then shows “no data from OIS Z since T” for its operators, and backs off. |
| Dropped, kept, partly outside | The status of a request item in the area applied. Kept: some valid chain grants the named region by name in every link, or the item lies inside one shape of every link of some chain. Partly outside: for some chain, the item meets a shape of every link without lying inside one. Dropped: neither. The shapes are a link’s regions, each as its own shape, and its polygons, after the cut to its authority’s statement. |
| Entity client list | A state entity’s own signed list of the third-party data clients it delegates to, named in a state’s data-client list. It counts only within that entity’s credentials from that state, under that state’s OIS policy, testers and minimum level, setting none of its own, and names no entities: lists chain one level deep. |
| Expected minimum freshness | A platform’s longest normal reporting interval, set by its operator. A client shows a flight stale once the answer’s time less the flight’s measured time exceeds it. |
| Export record | One line of an evidence export, in JSON Lines: a message record, holding a signed object as it was sent or received, or a light row ([section 12](12-audit.md)). |
| Extrapolated position | A position the OIS projected forward from an older measurement. It says so, with its accuracy widened, and carries its last fix. |
| Failed poll | A poll that brings no verified 200 within 5 s: no answer, a 5xx, a refusal, or an answer that fails its checks. |
| Fault report | A signed report, of typ `sb-fault-report+jwt`, that the receiver of a signed answer or receipt sends its sender when that message fails its checks, both ways. |
| Gate | One of the seven checks an OIS runs on a request, cheapest first. |
| Identification | Who is behind a flight or a cooperative zone: its operator, the operator’s state, its contacts, one of them for operations at any hour, and the aircraft. Only the identification query returns it. |
| Invalidity date | The date, in a CRL entry, from which a key is taken to have been compromised (RFC 5280). The lists and authorizations a receiver held before it stay counted (SB-1022); with no such date, everything the key signed falls (SB-1023), unless the entry’s reason is superseded or cessation of operation, when the revocation time stands in for the date (SB-1022). |
| Issuer | A participant that signs and publishes lists or authorizations: a state authority, a state entity that delegates, or a tester. |
| Last fix | The last measurement of a flight’s place behind an extrapolated position: its time, its point and its two altitudes. |
| Lease | The time a check-in holds: 24 h from its issue, renewed every 12 h, ended at once by a check-out. A client judges it on its own clock, with 30 s of leeway. |
| Light row | The OIS’s log record of one authenticated request: who asked, under which certificate and authorizations, by hash; the outcome; the answer’s hash; the flights returned per operator. |
| Lighter-than-air platform | The craft whose flights the State Bridge reports, balloons and other high-altitude platforms. “Lighter-than-air” is the only category term this specification uses for them. |
| Link | One authorization in a chain. |
| Listing | A list’s entry naming a participant: a data client on a data-client list or an entity’s client list, or an entity on a data-client list. Each listing is read in its own state’s terms. |
| Manifest | A data client’s list of the versions it accepts, newest first, each preferred or deprecated, a deprecated one with its sunset date. Its list entry carries a starting copy, and each receipt the current one. |
| Measured time | When a flight’s place was last measured: the time of the last fix of an extrapolated position, and the position’s own time otherwise. A client judges staleness on it. |
| Message | What an OIS and a data client send each other: queries, answers, check-ins, receipts, fault reports and signed errors. |
| Mock state | A state a trial stands in for, with a code of its own, such as `xa` or `xb`; whether it has a root of its own is the trial’s choice, and one that has lets the rule binding a certificate to the state its ID names be tested (SB-0257). |
| Model 1, model 2 | How a data client signs: in model 1 with an identity of its state entity, carrying the credential alone; in model 2 with its own identity, under the entity’s delegation. |
| Named region | A region named by its code in the boundary-map file, always taken as its own shape, with no buffer. In V0, a flight information region. |
| National profile | A state’s optional add-on to one core major version, versioned the same way. Its fields sit in a space of their own, never in authorizations and never as a list field that restricts rights; V0 has none. |
| Not available | The one answer an identification query gives for an ID the client may not see, one the OIS does not know, and one that has ended, with nothing to tell them apart. |
| OIS policy | A state’s rule, in its data-client list, on the OISs that the clients it lists accept for its credentials: whether a compliance certificate is required, flagged or not checked, and which OISs are blocked. |
| Operational status | Whether a flight goes as its operator plans: nominal, off-nominal or an emergency, the last two with a remark for people to read. A value a client does not know reads as off-nominal. |
| Operator | The party that flies lighter-than-air platforms and sends their flights and cooperative zones to its OIS, outside the protocol. It holds no certificate in V0: the OIS answers for it, and a check-in names the operators with traffic in the client’s regions. |
| Participant | A party that holds a participant ID: an OIS, a data client, an issuer or a tester. |
| Participant ID | A participant’s name, `urn:sb:<assigner>:<name>`, carried in its certificate; the assigner is the code of the state that issued its identity, or in trials `test` or a mock state’s code, such as `xa` or `xb`; every participant’s certificate counts only under that state’s anchors, or a trial’s mock root (SB-0257). |
| Polygon | A shape given by WGS-84 vertices joined by great-circle arcs, its inside being the side of smaller area. |
| Position | The latest known state of one airborne flight, however old: its place, two altitudes, their accuracy, its track and speed, its operational status, and whether it is simulated. |
| Receipt | A data client’s signed answer to a check-in or check-out it accepts: the lease end, the operators it recorded and its version manifest. |
| Receiver, sender | The party that receives a signed message, and the one that signed it. An OIS and a data client are both. |
| Request item | One entry of a query’s areas: a named region or a polygon. |
| Revocation list | A signed list of withdrawn authorization IDs and series, published by each authority, each entity that delegates, and each tester. |
| Root credential | The credential at the start of a chain: the state’s, even when a delegation carried it. |
| Series | An ID an authorization keeps across reissues; a delegation names its credential’s series. |
| Signed object | Any compact JWS the protocol defines: a message, an authorization, a list or a compliance certificate. |
| Simulated flight | A flight that no craft is flying, made up for a demonstration, an exercise or a test. Its positions and cooperative zones say so, and a data client marks it wherever it shows it. |
| Sub-reason | Why one request item was dropped or one authorization did not count. |
| Sunset | The date from which a data client no longer uses a version it deprecated. A check-in is refused, with a signed `unsupported-version` listing its manifest, only when no usable version remains. |
| Superseded cooperative zone | A cooperative zone its operator no longer stands behind, replaced or not. An area query returns it, marked superseded, until its end time. |
| Trust anchor | A root certificate a participant sets by hand, and checks out of band, for a state it deals with; every certificate it accepts chains to one of its anchors. |
| Trust framework instance | In Doc 10169, a group of entities whose PKIs interoperate, run by a trust governance authority through a trust validation anchor: a bridge CA, a signed trust list, or both (§1.3.1.2). |
| `typ` | The header of a signed object that names its kind, such as `sb-area-query+jwt`. |
| Unverified cooperative zone | A current cooperative zone whose operator has not looked at it again by the time it said it would. |
| Warning | An item a signed answer dropped, with its sub-reason: `region-dropped`, `credential-rejected` or `truncated`. |
| Withdrawal | An issuer’s early end to an authorization, a series or a compliance certificate it issued, by an entry in its own revocation list, published at once and final. A delisting or a block can be undone; a CA revokes a certificate under its own policy. |
| Wildcard `all` | A query for everything the valid chains allow. |

## Abbreviations

| Abbreviation | Meaning |
| --- | --- |
| ACCP | The Aviation Common Certificate Policy, ICAO Doc 10169: ICAO’s reference certificate policy, which each participating entity tailors into its own |
| AEAD | Authenticated encryption with associated data, a class of TLS cipher suites |
| AIRAC | Aeronautical information regulation and control: the 28-day cycle on which aeronautical data changes |
| CA | Certificate authority |
| CRL | Certificate revocation list |
| EKU | Extended key usage, of a certificate |
| FIR | Flight information region |
| IATF | The International Aviation Trust Framework of ICAO; Doc 10169 itself does not use the name |
| ICAO | The International Civil Aviation Organization |
| JWS | JSON Web Signature (RFC 7515) |
| JWT | JSON Web Token (RFC 7519) |
| NM | Nautical mile, 1,852 m |
| OIS | Operator Information Server |
| TLS | Transport Layer Security |
| UTM | The traffic-management architecture whose API ASTM F3548 defines |
| UUID | Universally unique identifier (RFC 9562) |
