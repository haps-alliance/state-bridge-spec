# 13. Versions

*Normative. Working draft for discussion.*

## Purpose

Data clients and OISs on different versions keep working together, and everyone moves to a new version without a flag day. A version has a core part, owned by the working group, and optional national profiles, each a state’s add-on to a core version. Each data client announces the versions it accepts, as the states that list it require; each OIS picks the highest version both accept; and a client retires a version by announcing a sunset date ahead of time. V0 is core 0.0, with no profiles.

## The concepts

| Concept | In plain words |
| --- | --- |
| Core version | The version of the protocol itself, numbered major.minor.patch. A major may change anything; a minor only adds optional fields and codes; a patch changes nothing on the wire. |
| National profile | A state’s optional add-on to one core major, with a version of its own. V0 has none. |
| `sb_ver` | The field of every message, authorization and list that says which core and profile versions it was written in. |
| Manifest | A data client’s list of the versions it accepts, newest first, each preferred or deprecated. Each receipt carries the current one. |
| Negotiation | The OIS’s choice of the highest version that the client’s manifest holds and the OIS supports. |
| Sunset | The date from which a client no longer uses a version it deprecated. |

## The flow

```mermaid
sequenceDiagram
    participant WG as Working group
    participant S as State
    participant C as Data client
    participant O as OIS
    WG-)S: Publishes a core version, major, minor or patch, outside the protocol
    S-)C: Mandates versions, profile, test vectors and dates by regulation, outside the protocol
    Note over C: Updates its manifest, accepted, preferred, deprecated with a sunset
    O->>C: Check-in in a version from the latest manifest, listing the versions of the OIS
    Note over C: No common version, a signed refusal listing the manifest
    C-->>O: Signed receipt carrying the current manifest
    Note over O: Picks the highest version both accept, plans its upgrade before any sunset
    C->>O: Requests in a version from the check-in list
    Note over C,O: Every message, authorization and list carries sb_ver, handled in that version
    Note over C,O: A core major or a profile’s major the receiver does not support, refused unsigned, with its versions
    Note over C: A version at or past its sunset is not used, and with no other a signed error lists the manifest
```

*Figure: Versions and migration, flow SD-13. Publishing and mandating versions are outside the protocol; everything after repeats at each check-in renewal, so a change in a client’s manifest reaches every OIS within one lease.*

```mermaid
flowchart TB
    M[A message arrives, other than a check-out]
    Q1{Does its sb_ver pass its own schema}
    Q2{Does it name a core major, and a major of each of its profiles, that the receiver supports}
    R1[Refused as malformed]
    R2[Refused as unsupported-version, with the versions the receiver supports]
    H[Handled in that version: any minor of that major, a field the receiver does not know ignored]
    M --> Q1
    Q1 -->|no| R1
    Q1 -->|yes| Q2
    Q2 -->|no| R2
    Q2 -->|yes| H
```

*Figure: What a receiver does with the version of a message, before it reads the rest. An authorization is the exception to the last box: a claim the receiver does not know rejects it.*

## Walk-through

1. **The working group publishes core versions**, numbered major.minor.patch: a major may change anything and gets its own path, a minor only adds optional fields and codes, a patch changes nothing on the wire.
2. **A state mandates by regulation** the versions the data clients it lists accept, with a national profile where it needs one, and the dates from which each applies.
3. **Each data client keeps a manifest** of the versions it accepts, newest first, each preferred or deprecated, a deprecated one with its sunset date. Each list entry naming it carries a starting copy, the same on each; each receipt carries the current one.
4. **The OIS checks in in a version of the client’s latest manifest**, lists the versions it supports, and picks the highest both accept. The client’s requests then use a version of that list.
5. **Every message, authorization and list carries `sb_ver`**, the core and profile versions it was written in, and is handled in those versions. A receiver supports every minor of a core major it supports, and ignores fields it does not know, except in an authorization, which it rejects for an unknown claim.
6. **From a sunset date, the client no longer uses that version**; when the check-in lists no other version of its manifest, it refuses with a signed error listing the manifest. The state decides the notice; 90 days is recommended.

## Worked example

This example is informative. It uses the cast of [section 0](00-introduction.md#the-example-used-throughout).

**Today, in V0.** Everything is core 0.0. The vectors bring a V0 receiver the cases a later version will bring it.

| What arrives | What the receiver does | Vector |
| --- | --- | --- |
| A query with a field that OIS X does not know | OIS X answers as if the field were not there | TV-VER-001 |
| A query in a newer minor of core 0 | OIS X answers, and ignores what it does not know | TV-VER-014 |
| A query in a core major that OIS X does not support, whose other claims fail the schema too | OIS X refuses with an unsigned 400 `unsupported-version` that lists its versions | TV-VER-016 |
| A query whose `sb_ver` is a string | OIS X refuses with an unsigned 400 `malformed` | TV-VER-005 |
| An authorization with a claim the schema does not name | OIS X rejects that authorization as `unknown-claim`, and names the claim and its `sb_ver` | TV-VER-004 |
| A check-in whose only version in common has its sunset exactly at Client V’s clock | Client V refuses with a signed 400 `unsupported-version` that lists its manifest | TV-VER-018 |
| The same check-in, with the sunset one second later | Client V accepts | TV-VER-019 |

**Later, a migration.** Suppose State A publishes version 1.3 of a national profile and requires it from 1 June 2027. Client V’s manifest follows, newest first:

```json
[
  {"core": "1.1", "profiles": {"xa": "1.3"}, "status": "preferred"},
  {"core": "1.0", "profiles": {"xa": "1.2"}, "status": "deprecated", "sunset": 1811808000}
]
```

1. Client V puts the manifest in its next receipt to OIS X, which therefore sees it within one lease.
2. OIS X upgrades, and from then on checks in and answers in core 1.1 with profile `xa` 1.3, the highest version both accept.
3. From 1 June 2027, Client V no longer uses core 1.0 with `xa` 1.2. An OIS whose check-in lists only that version is refused with a signed `unsupported-version` that lists the manifest.

No flag day was needed: both versions worked side by side until the sunset.

## Requirements

### Versions and profiles

| Part | What it may change | Negotiated |
| --- | --- | --- |
| Core major | Anything; it gets its own path, such as `/statebridge/v1/` | Yes |
| Core minor | Optional fields, in envelopes and lists, and codes: error codes, warnings, sub-reasons of an authorization and fault-report codes ([section 9](09-errors.md)). Receivers ignore a field they do not know and act on a code they do not know as section 9 says. Authorization claims, and list fields that restrict rights, such as a cap, a block or a minimum level, change only with a major | No: any two minors of one major work together |
| Core patch | Wording and fixes; nothing on the wire | No, and not announced |
| National profile | A state’s add-on to one core major, versioned major.minor the same way; its fields sit in a space of their own, in envelopes and lists, never in authorizations, and never as a list field that restricts rights; it may tighten the core rules for that state’s clients, never change core fields or relax core checks | Its major, as for the core |

**SB-1300** A receiver SHALL serve each core major version it supports under a path of its own, `{base}/statebridge/v<major>/`.\
*Source: design 13.1, 13.8; S13.1; VT-1* · *Verified by: not testable by vector (an endpoint’s presence)*

**SB-1301** A participant SHALL write every V0 message, authorization, list and compliance certificate with `sb_ver` giving core `0.0` and no profile.\
*Source: design 13.8; S13.1; VT-1* · *Verified by: TV-VER-011, TV-VER-012*

**SB-1302** A sender SHALL put the fields of a national profile only in a space of their own, `ext` and the profile’s code, of a message or a list, never in an authorization, and never as a list field that restricts rights, such as a cap, a block or a minimum level.\
*Source: design 13.10, 13.4; S13.2; SD13-2, VT-1, VT-2, SD4-3* · *Verified by: not testable by vector (a sender’s duty; SB-0342 tests the refusal of a claim)*

**SB-1303** A receiver SHALL ignore a field it does not know in a message, other than in the authorizations and compliance certificates it carries, and act on the rest.\
*Source: design 13.3; S13.1, S13.7; VT-2* · *Verified by: TV-AQ-213, TV-CI-103, TV-VER-001, TV-VER-002, TV-VER-003, TV-VER-014, TV-VER-015*

**SB-1304** A receiver SHALL support every minor of each core major it supports, and refuse a message with `unsupported-version` only for a core major, or a profile’s major, it does not support, or, from a data client, for a check-in that lists no version of its manifest that is not past its sunset.\
*Source: design 13.3, 13.9, 13.15; S13.1; VT-2; decision 0010, 0052* · *Verified by: TV-VER-014, TV-VER-015*

A national profile is a state’s optional add-on to one core major, at most one per state or region, named by its code; a state may have none and accept the core as it is. Which versions the clients a state lists accept is its regulation, outside the protocol, with the profile’s test vectors and the date from which each applies. The HAPS Alliance is proposed to keep the profile registry, with the specification; that is for the working group to settle (PENDING SD13-5). A list a receiver reads in a core major it supports is used, its unknown fields and profiles ignored (SB-0527); an unknown claim in an authorization is rejected instead, and named (SB-0342), since ignoring a limiting claim would give a client more than its state granted. New codes come only with a new minor version, which section 9’s lists name: a sender sends only the codes of the version its `sb_ver` names (SB-0915), and a receiver acts on a code it does not know by its HTTP status for an error code (SB-0916), as an answer in part for a warning (SB-0923), as a rejection shown as given for a sub-reason (SB-0924), as a report to accept and log for a fault-report code (SB-0942), and as dropped, shown as given, for the reason of a dropped region or item (SB-0925).

### The version in every message

**SB-1310** A sender SHALL give every message, authorization, list and compliance certificate `sb_ver`, the core and profile versions it was written in, as an object, never as a string to parse.\
*Source: design 13.14; S13.7; VT-1, SD4-3, DI-4* · *Verified by: TV-CI-145, TV-VER-005, TV-VER-006, TV-VER-007, TV-VER-008, TV-VER-009, TV-VER-020*

**SB-1311** A receiver SHALL, for a message other than a check-out, read the `sb_ver` before the rest of its claims: a message whose `sb_ver` fails its schema is `malformed`, and a message whose `sb_ver` passes it and names a core major, or a profile’s major, the receiver does not support is refused `unsupported-version`, whatever else in it fails the message schema.\
*Source: design 13.9, 13.15, 13.14; S13.7; VT-1, VT-2; decision 0010, 0048, 0052, 0055* · *Verified by: TV-VER-005, TV-VER-006, TV-VER-016, TV-VER-017, TV-VER-020*

A receiver handles each object in the versions it states. A message in a core major the receiver does not support is refused with an unsigned `unsupported-version` listing its versions, at gate 2 of a query (SB-0631, SB-0710) and at a check-in’s format check (SB-0554), whatever else in it is wrong, since another major may change anything. So is a message written under a profile whose major the receiver does not support: a profile’s major is negotiated as the core’s, and a profile the receiver does not know is one it does not support at any major, which in V0 is every profile (SB-1301). The check-in settles the versions two parties use (SB-1321, SB-1323), so such a message is its sender’s mistake, and the refusal sends it back to a version the receiver lists. A list is another matter: it is used whatever profiles it names (SB-0527). An authorization is never refused for the version its well-formed `sb_ver` names (SB-0310), and one whose `sb_ver` fails its schema is `malformed` (SB-0341). A compliance certificate names the versions it covers in the same form (SB-0412).

### The manifest and negotiation

**SB-1320** A data client SHALL keep one manifest of the versions it accepts, as the states that list it require: newest first, each `preferred` or `deprecated`, and each deprecated version with its sunset date, given with at least the notice each of those states requires.\
*Source: design 13.17; S13.3; SD13-1, SD13-3; decision 0042* · *Verified by: TV-CI-072, TV-CI-073, TV-VER-018*

**SB-1321** The OIS SHALL use, with each data client, the highest version both accept: the highest of the client’s latest manifest that is one of the versions the OIS lists as supported in its check-in (SB-0542), by core major and then core minor, whatever the manifest’s order.\
*Source: design 13.23; S13.6; decision 0066* · *Verified by: TV-CI-098, TV-CI-143, TV-CI-145*

**SB-1322** The OIS SHOULD plan its upgrade before any sunset that affects a client it checks in with.\
*Source: design 13.23; S13.6* · *Verified by: not testable by vector (planning)*

**SB-1323** A data client SHALL send each request to an OIS in the highest version, as SB-1321 counts it, that the OIS’s latest check-in lists and that its own manifest holds, not past its sunset (SB-1325).\
*Source: design 13.24; S13.7; VT-1; decision 0066* · *Verified by: not testable by vector (a sender’s duty; SB-0631 tests the refusal)*

**SB-1324** A data client SHOULD announce a version’s sunset at least 90 days (P-46) ahead, counted from the first receipt that carries it, unless the rule of a state that lists it sets a longer notice.\
*Source: design 13.26; S13.3; SD13-3* · *Verified by: not testable by vector (a notice over time)*

**SB-1325** A data client SHALL count a manifest entry as past its sunset when its sunset time is at or before the data client’s clock, and use only a version that its manifest holds, that the check-in lists and that is not past its sunset, at each check-in and each renewal (SB-0561, SB-0926).\
*Source: design 13.17, 13.25; S13.3; SD13-3; decision 0052, 0055* · *Verified by: TV-VER-018, TV-VER-019*

A data client’s list entry carries a starting copy of its manifest (SB-0503), and each receipt the current one, which replaces any earlier copy (SB-0565, SB-0568), so a change reaches every OIS within one lease. The OIS writes each check-in in a version of the client’s latest manifest and lists the versions it supports, without status or sunset (SB-0542, SB-0548). With no version in common, the client refuses the check-in with a signed `unsupported-version` listing its manifest (SB-0561), which the OIS acts on as class Fix (SB-0919); from a sunset date, which is past when it is at or before the client’s clock, it refuses a check-in that lists no other version the same way (SB-0926). A check-out gets no version check at all (SB-0578). In V0 a state publishes no minimum versions in its list: OISs act on the client’s manifest, and the state checks that its own clients comply. An OIS may show its versions on its optional status page, which no client behaviour depends on (SB-0123, SB-0124).

### Conformance and testing

**SB-1330** The OIS SHALL run a test instance, with synthetic flights in a test region, under a test trust anchor.\
*Source: design 13.33; VT-5* · *Verified by: not testable by vector (an operating condition)*

Every requirement carries an SB-nnnn ID and a “Verified by” line, and the traceability matrix ties each to its vectors ([section 0](00-introduction.md)). The test vectors are sets of valid and invalid signed objects, each with its expected outcome, one set per core and profile version ([`test-vectors/`](test-vectors/README.md)). A small open reference implementation, with the trial’s signing tools, is proposed to be kept with the specification, under the HAPS Alliance’s IP policy. Trials run their own mock CA and mock states, each mock authority signing its own files; prototypes are tested against the test vectors before any operator connects, and one plugfest per milestone is scripted from the sequence diagrams.

## Messages

This section adds no message. `sb_ver` is [sb-ver.json](schemas/common/sb-ver.json), and a manifest [version-manifest.json](schemas/common/version-manifest.json): in a data-client list entry ([list.json](schemas/lists/list.json)) and in each receipt ([check-in-receipt.json](schemas/messages/check-in-receipt.json)). Written for people, a version reads like `1.1.2_FR1.3`, core 1.1.2 with a French profile 1.3; on the wire it is always the object, such as `{"core": "1.1", "profiles": {"fr": "1.3"}}`.

## Errors

| Where | Code | HTTP | Signed |
| --- | --- | --- | --- |
| A message, other than a check-out, in a core major, or a profile’s major, the receiver does not support | `unsupported-version`, with its versions | 400 | No |
| A message, other than a check-out, whose `sb_ver` fails its schema | `malformed` | 400 | No |
| A check-in with no version in common, or listing only versions past their sunset | `unsupported-version`, with the client’s manifest | 400 | Yes |

## Rationale

- **The client announces, the state decides.** A state decides by regulation which versions its clients accept; the client’s manifest, in its signed receipt, carries that to every OIS within one lease (SD13-1).
- **Profiles optional and contained.** A state can accept the core as it is, and a profile’s fields sit in a space of their own and never in authorizations, so a profile changes no core field and a receiver that does not know it can still use a list written under it (SB-0527). A message is refused instead, the profile’s major being negotiated as the core’s: answered in the core alone, its sender could believe the profile’s rules had been applied (SD13-2; design 13.9; decision 0010).
- **No silent widening of rights.** Ignoring a limiting claim would give a client more than the issuing state granted, so an unknown authorization claim is rejected, and new claims, like list fields that restrict rights, come only with a major. `sb_ver` lets an OIS tell a newer version from a forgery (SD4-3, VT-2).
- **What a minor adds, and never changes.** A minor adds optional fields and codes. An unknown claim in an authorization is rejected, and an unknown field elsewhere is ignored (SB-1303); the meaning of an existing field or code, what is signed, an authorization’s claims and the list fields that restrict rights never change in a minor. The codes are open sets so that an implementation built on V0 does not refuse the first minor that adds one, and the vectors give a V0 receiver each extension point once, an unknown optional field, error code, warning, sub-reason and fault-report code, with an unknown claim as the control (TV-VER-001 to TV-VER-004, TV-AQ-161 to TV-AQ-168, TV-ERR-004; design 13.3, 13.4, 13.7; decision 0064).
- **Sunset notice.** States decide; 90 days is a reasonable recommendation (SD13-3).
- **Existing practice throughout.** Numbering follows Semantic Versioning, with the major in the path; deprecation and sunset follow the IETF’s Deprecation and Sunset headers (RFC 9745, RFC 8594); national profiles follow FIXM and AIXM extensions in aviation; agreeing on the highest version both support follows TLS 1.3 (RFC 8446). Only carrying the manifest in the signed check-in receipt is new.
- **Built to be tested from the start.** Teams build in parallel, so a version rule, test vectors and a test environment come with the first version (VT-1 to VT-9).

## Design rules kept informative

| Design rule | Why |
| --- | --- |
| 13.2, 13.4, 13.6 | How the protocol evolves, in the table under “Versions and profiles”; SB-0342 states what a receiver does now with an unknown claim, and section 9 what it does with an unknown code (design 13.7: SB-0915, SB-0916, SB-0923, SB-0924, SB-0942) |
| 13.5 | SB-0342 states it |
| 13.9, 13.12, 13.13, 13.29 | Profiles are each state’s regulation, and the registry is the working group’s to settle (open item SD13-5) |
| 13.16 | SB-0412 states it |
| 13.18, 13.19, 13.20, 13.22 | Section 5 states them, noted under “The manifest and negotiation” |
| 13.27 | What V0 leaves out, minimum versions in a list (decision 0019) |
| 13.28 | SB-0123 and SB-0124 state it |
| 13.30, 13.31, 13.32, 13.34, 13.35, 13.36 | How the specification is tested, and the trials’ arrangements, outside the protocol; 13.34 as decision 0028 reads it |
