# 4. Compliance

*Normative. Working draft for discussion.*

## Purpose

A state gets a say in which OISs talk to its data clients without approving each OIS itself or keeping a list of them. A tester that the state’s authority statement recognizes gives an OIS a signed compliance certificate once its software passes the test suite; the OIS carries it in its check-ins; and each data client applies the OIS policy of each state that lists it to that state’s credentials: require the certificate, flag its absence, or ignore it, and in every case refuse the OISs that state blocks.

## The concepts

| Concept | In plain words |
| --- | --- |
| Tester | The party that runs the test suite on an OIS’s software. A state recognizes a tester by naming it in its authority statement. |
| Compliance certificate | The tester’s signed statement that an OIS’s software passed the suite for the versions it lists. The OIS carries it in its check-ins. |
| OIS policy | What a state’s data-client list says about OISs: whether a compliance certificate is `required`, only flagged (`warn`) or not checked (`none`), and which OISs the state blocks. |
| Block | A state’s own refusal of one OIS, by name, whatever that OIS carries. The state can lift it. |
| Minimum level | The assurance level a state’s list asks of certificates ([section 2](02-identity.md)). A list allows an OIS only at that level. |
| Allowed by a list | The outcome of one state’s policy for one OIS. A client accepts a check-in that at least one list naming it allows, and then carries to that OIS only the credentials of the states that allow it. |

## The flow

```mermaid
sequenceDiagram
    participant T as Tester
    participant A as State authority
    participant H as List host
    participant O as OIS
    participant C as Data client
    Note over T,O: Tests the OIS software, outside the protocol
    T-)O: Compliance certificate, typ sb-compliance+jwt, signed
    T->>H: Tester revocation list, signed
    A->>H: Statement naming its testers, data-client list with the OIS policy, signed
    loop Every hour, at its own offset
        H->>C: The statement and lists of each state that lists it, and their testers revocation lists
    end
    O->>C: Check-in carrying the compliance certificate, signed
    Note over C: OIS certificate and signature first
    Note over C: Then, for each state that lists it, the blocked list and the compliance certificate, and a version both accept
    alt Allowed by at least one state that lists it
        C-->>O: Receipt, signed, under warn the data of the OIS marked
    else Allowed by none
        C-->>O: 403 ois-blocked or ois-not-authorized, signed
    end
```

*Figure: Compliance and the OIS policy, within the check-in of [section 5](05-lists-and-check-in.md). Testing is outside the protocol. A data client learns of a withdrawn compliance certificate, or of a new block, at its next hourly fetch.*

```mermaid
flowchart TB
    S[One list that names the client]
    L{Does the certificate of the OIS reach the minimum level of the list}
    B{Does the list block the OIS}
    M{What does the list say about compliance}
    V{Does the check-in carry a valid compliance certificate}
    W{Does the check-in carry a valid compliance certificate}
    N1[The list allows nothing, and does not count as blocking]
    N2[Not allowed: blocked]
    N3[Not allowed]
    Y1[Allowed]
    Y2[Allowed, with the data of the OIS marked]
    S --> L
    L -->|no| N1
    L -->|yes| B
    B -->|yes| N2
    B -->|no| M
    M -->|none, or no policy| Y1
    M -->|required| V
    M -->|warn| W
    V -->|yes| Y1
    V -->|no| N3
    W -->|yes| Y1
    W -->|no| Y2
```

*Figure: What one list says about a check-in. The client asks this of each list that names it, accepts the check-in when at least one allows it, and refuses it otherwise: as blocked when every list blocks the OIS, and as not authorized in every other case.*

## Walk-through

1. **A state names the testers it recognizes** in its authority statement, each with the CAs that certify it and the address of its revocation list. In V0 the suite is the HAPS Alliance’s, with a mock tester in trials.
2. **A tester tests an OIS’s software**, outside the protocol. Once it passes every test of the suite for some versions, the tester issues a compliance certificate: the OIS, the versions passed, the CAs that may certify the OIS, an expiry.
3. **A state sets its OIS policy, if it has one**, in its data-client list: `required`, `warn` or `none`, and the OISs it blocks. With no policy, its clients accept any OIS whose certificate and signature validate. Each state’s policy, testers and minimum level govern that state’s credentials only, and a client on an entity’s client list is held to those of the state whose list names the entity.
4. **The OIS carries its compliance certificate** in every check-in to a client that a state requiring or flagging compliance lists.
5. **The client checks who is checking in first**, the OIS’s certificate, at the minimum level of at least one list that names the client, and its signature (an OIS below the level of every list is refused here, unsigned), then, for each state that lists it, whether the OIS’s certificate meets that state’s minimum level, whether that state blocks the OIS, and the compliance certificate it asks for, then that a version both accept exists ([section 5](05-lists-and-check-in.md)).
6. **It accepts when at least one state that lists it allows the OIS**, marks the data that only the credentials of `warn` states whose compliance certificate the OIS lacks cover, and carries to that OIS only the credentials of the states that allow it; when none allows it, it refuses with a signed 403. A refused OIS alerts its team and tries again only after the next hourly refresh, or with a new compliance certificate.
7. **Every hour (P-06) the client fetches** the statement and lists of each state that lists it, and their testers’ revocation lists. A withdrawn compliance certificate, or a new block, ends a check-in at the next fetch.

## Worked example

This example is informative. It uses the cast of [section 0](00-introduction.md#the-example-used-throughout).

Tester T tested OIS X’s software and gave it a compliance certificate ([claims](examples/sb-compliance/tester-t-ois-x.claims.json)): for core 0.0, valid from 25 October to 30 November 2026, naming the CA that may certify OIS X. Authority A’s statement names Tester T, so the certificate counts for State A. OIS X checks in with Client V, which State A lists. What Client V does depends on the OIS policy in State A’s list.

| State A’s list | The check-in | What Client V does | Vector |
| --- | --- | --- | --- |
| `compliance` is `none`, as in the [example list](examples/sb-list/data-client-list.claims.json) | With or without the certificate | Checks no certificate, and accepts | TV-CI-034 |
| `compliance` is `required` | Carries the certificate | Accepts | TV-CI-031 |
| `compliance` is `required` | Carries none | Refuses with a signed 403 `ois-not-authorized` | TV-CI-030 |
| `compliance` is `warn` | Carries none | Accepts, and marks the data from OIS X that only State A’s credentials cover | TV-CI-032 |
| `compliance` is `required` | Carries the certificate, which Tester T has since withdrawn | Refuses with a signed 403 `ois-not-authorized`: a withdrawn certificate is not valid | TV-CI-057 |
| Blocks OIS X | Carries the certificate | Refuses with a signed 403 `ois-blocked` | TV-CI-036 |

When two states list Client V, each state’s policy governs its own credentials.

| The two lists | What Client V does | Vector |
| --- | --- | --- |
| One allows OIS X, the other blocks it | Accepts the check-in, and carries to OIS X only the credentials of the state that allows it | TV-CI-039 |
| Both block OIS X | Refuses with a signed 403 `ois-blocked` | TV-CI-040 |
| One blocks OIS X, the other requires a certificate that the check-in lacks | Refuses with a signed 403 `ois-not-authorized`, since not every list blocks it | TV-CI-041 |

## Requirements

### The state’s OIS policy

Compliance and authorization are kept apart. Compliance is a fact about software, which a tester certifies; authorization is a state’s trust decision about an organization. In V0 the protocol carries compliance only, and a state that refuses an OIS which passes every test blocks it. Each state’s OIS policy and minimum level govern that state’s credentials only: a client that several states list accepts a check-in that any of them allows, and carries to the OIS only the credentials of the states that allow it. A client on an entity’s client list is held to the policy, testers and level of the state whose list names the entity (SB-0517). What one list allows:

| `ois_policy` | A check-in without a valid compliance certificate | A check-in from a blocked OIS |
| --- | --- | --- |
| `compliance` is `required` | Not allowed | Not allowed: blocked |
| `compliance` is `warn` | Allowed, the OIS’s data marked | Not allowed: blocked |
| `compliance` is `none` | Allowed | Not allowed: blocked |
| No `ois_policy` | Allowed | Nothing is blocked |

A list allows an OIS only at the minimum level it sets (SB-0407). An OIS whose certificate is below the minimum level of every list is refused earlier, at the certificate check, unsigned (SB-0558). The client accepts a check-in that at least one list allows, and refuses one that none allows: with `ois-blocked` when every list blocks the OIS, and with `ois-not-authorized` otherwise: a list that refuses the OIS only for its level does not block it (SB-0432).

**SB-0400** An issuer SHALL set its state’s OIS policy, if it has one, in the `ois_policy` of its data-client list: `compliance`, as `required`, `warn` or `none`, and `blocked`, the participant IDs of the OISs its state refuses.\
*Source: design 4.13; SD2-1, DI-3* · *Verified by: not testable by vector (an issuer’s choice)*

**SB-0401** A data client SHALL count a check-in as allowed by a list that names it and sets `compliance` to `required` only if the check-in carries a compliance certificate valid as SB-0420 to SB-0425 set out.\
*Source: design 4.14; S5.8; SD2-1; decision 0042* · *Verified by: TV-CI-030, TV-CI-031, TV-CI-042, TV-CI-046, TV-CI-047, TV-CI-048, TV-CI-049, TV-CI-050, TV-CI-051, TV-CI-052, TV-CI-053, TV-CI-054, TV-CI-055, TV-CI-056, TV-CI-057, TV-CI-058, TV-CI-059, TV-CI-060, TV-CI-061, TV-CI-066, TV-VER-009, TV-VER-010*

**SB-0402** A data client SHALL count a check-in as allowed by a list that names it and sets `compliance` to `warn`, whether or not it carries a valid compliance certificate, and mark as unauthorized the OIS’s data that only the credentials of such lists, for which the OIS holds no valid compliance certificate, cover.\
*Source: design 4.15, 4.29; S2.7, S5.8; SD2-1; decision 0042* · *Verified by: TV-CI-032, TV-CI-033, TV-CI-045, TV-CI-062, TV-CI-064*

**SB-0403** A data client SHALL check no compliance certificate for a list that names it and sets `compliance` to `none` or sets no `ois_policy`, and count a check-in as allowed by that list.\
*Source: design 4.2, 4.16; S2.6; SD2-1; decision 0042* · *Verified by: TV-CI-034, TV-CI-035*

**SB-0404** A data client SHALL count a check-in from an OIS that a list’s `blocked` names as allowed by that list in no case, whatever its `compliance` mode and whatever the OIS carries.\
*Source: design 4.17; S5.8; SD2-1; decision 0042* · *Verified by: TV-CI-036, TV-CI-037, TV-CI-038, TV-CI-039, TV-CI-040, TV-CI-063*

**SB-0405** A data client SHALL count a check-in as passing its OIS policy checks when at least one list naming it allows it, and refuse one that none allows.\
*Source: design 4.13, 4.25; decision 0042* · *Verified by: TV-CI-001, TV-CI-030, TV-CI-039, TV-CI-041, TV-CI-042, TV-CI-044*

**SB-0406** A data client SHALL carry to an OIS only the credentials whose authority’s data-client list allows that OIS.\
*Source: decision 0042, 0043* · *Verified by: not testable by vector (a property of the client’s requests)*

**SB-0407** A data client SHALL count a check-in as allowed by a list only when the OIS’s signing certificate passes the certificate check of section 2 at the minimum level that list sets.\
*Source: design 2.41, 4.25; decision 0040, 0042* · *Verified by: TV-CI-044, TV-CI-045, TV-CI-046*

V0 offers no allow-list: a state can block an OIS, and rely on testers withdrawing compliance certificates, but cannot name the only OISs it accepts. A block acts on a participant ID, so against a stolen key it also stops the real OIS until the state lifts it.

### The compliance certificate

A compliance certificate is a signed object of its own, apart from the OIS’s certificate and from authorizations, and the only signed object that lists the versions it applies to.

| Claim | What it says |
| --- | --- |
| `iss` | The tester that issued it, by participant ID |
| `sub` | The OIS it is for, by participant ID |
| `jti` | Its own ID, which its tester’s revocation list names when it is withdrawn |
| `iat`, `nbf`, `exp` | Issued at, valid from, valid until |
| `sb_ver` | The core and profile versions it was written in |
| `versions` | The core and profile versions the OIS’s software passed |
| `ca` | The CAs that may certify the OIS |

**SB-0410** A tester SHALL issue a compliance certificate to an OIS only once the OIS’s software has passed every test of the suite, for each version the certificate lists.\
*Source: design 4.3; S2.7; SD2-1* · *Verified by: not testable by vector (a tester’s process)*

**SB-0411** A tester SHALL sign each compliance certificate as a compact JWS of typ `sb-compliance+jwt`, with its chain in `x5c`, whose claims are exactly those of [the compliance schema](schemas/messages/compliance.json).\
*Source: design 4.4, 4.5; SD2-1, SD6-10, SD2-2, AU-1* · *Verified by: TV-CI-049, TV-CI-050*

**SB-0412** A tester SHALL name the OIS in a compliance certificate’s `sub`, the versions its software passed in `versions`, the CAs that may certify the OIS in `ca`, and an expiry in `exp`.\
*Source: design 4.6; SD2-1* · *Verified by: not testable by vector (a tester’s duty; SB-0422 and SB-0425 test the effect)*

### Testers and their revocation lists

A tester need not be a state body: in V0 it is the HAPS Alliance suite, with a mock tester in trials. A state recognizes it in its own statement, so each state chooses its testers. A client checks a tester’s certificate as it checks any other, under the anchors of the state its participant ID names (SB-0257), so it needs a trust anchor of that state on the tester’s path.

**SB-0415** An issuer SHALL name in its authority statement’s `testers` each tester its state recognizes, with the tester’s participant ID, the CAs that certify it, and the address of its revocation list.\
*Source: design 4.9, 2.62; S2.6; SD2-1; decision 0012, 0028* · *Verified by: not testable by vector (an issuer’s choice)*

**SB-0416** A tester SHALL publish one revocation list, of the compliance certificates it has withdrawn, by `jti`, with an expiry, at the address its tester entries give.\
*Source: design 4.11; SD2-1, SD5-3, DI-4* · *Verified by: not testable by vector (a publication)*

**SB-0417** A tester SHALL withdraw a compliance certificate when a test proves wrong or the OIS’s software changes, by publishing at once a new revocation list naming it, with a higher sequence number, without waiting for its next update.\
*Source: design 4.12; S10.5, S10.6; SD2-1, SD10-3* · *Verified by: not testable by vector (a tester’s duty)*

### At check-in

A data client runs these checks after the OIS’s certificate and signature have validated ([section 5](05-lists-and-check-in.md)), for each state that lists it and requires or flags compliance.

**SB-0420** A data client SHALL count a compliance certificate as valid, for a list that names it, only when its issuer is a tester named in the `testers` of the authority statement of that list’s state.\
*Source: design 4.21; S5.8; SD2-1; decision 0012, 0028, 0042* · *Verified by: TV-CI-043, TV-CI-047, TV-CI-066*

**SB-0421** A data client SHALL count a compliance certificate as valid only when it is a compact JWS of typ `sb-compliance+jwt` valid against its schema, its signature verifies, and its signer passes the certificate check of section 2 through a CA its tester entry names, under the anchors of the state its participant ID names (SB-0257).\
*Source: design 4.21, 4.4, 4.5, 4.8; S5.8, S1.6; SD2-1; decision 0054* · *Verified by: TV-CI-048, TV-CI-049, TV-CI-050, TV-CI-051, TV-PKI-028, TV-PKI-029, TV-VER-009*

**SB-0422** A data client SHALL count a compliance certificate as valid only when its `sub` is the check-in’s `iss`, and the path of the check-in’s signing certificate runs through a CA its `ca` names, compared as parsed names.\
*Source: design 4.21, 4.6; S5.8; SD2-1; decision 0005* · *Verified by: TV-CI-052, TV-CI-053*

**SB-0423** A data client SHALL count a compliance certificate as valid only when it is in date, with 30 s (P-01) of leeway.\
*Source: design 4.21; S5.8; SD2-1; decision 0009* · *Verified by: TV-CI-054, TV-CI-055, TV-CI-060, TV-CI-061*

**SB-0424** A data client SHALL count a compliance certificate as valid only when it holds its tester’s revocation list, not past its expiry, and that list does not name the certificate’s `jti`.\
*Source: design 4.21, 4.11; S5.8; SD2-1, SD5-3* · *Verified by: TV-CI-057, TV-CI-058, TV-CI-059, TV-CI-062*

**SB-0425** A data client SHALL count a compliance certificate as valid only when its `versions` hold an entry equal to the check-in’s `sb_ver`, core and profiles alike.\
*Source: design 4.21, 4.7; S5.8; decision 0012* · *Verified by: TV-CI-056*

**SB-0430** The OIS SHALL carry its compliance certificate in the `credentials` of every check-in, new or renewing, to a data client that a list setting `compliance` to `required` or `warn` names.\
*Source: design 4.22; S5.7, S2.7, S5.11; SD2-1; decision 0042* · *Verified by: TV-CI-096, TV-CI-097*

**SB-0431** A data client SHALL run its OIS policy checks only once the OIS’s certificate and signature have validated: for each list that names it, first the `blocked` list, then the compliance certificate; then that a version both accept exists.\
*Source: design 4.25, 5.35; S5.8; SD5-9, SD1-2; decision 0012, 0042* · *Verified by: TV-CI-029, TV-CI-038*

**SB-0432** A data client SHALL refuse a check-in that no list naming it allows with a signed error of typ `sb-problem+jwt`, bound to the check-in by its `jti` and SHA-256, giving the lists it relied on in `relied_on`: 403 `ois-blocked` when every such list blocks the OIS by its `blocked`, and 403 `ois-not-authorized` otherwise, a list the OIS’s certificate fails on level not being one that blocks it, and an OIS below the level of every list never reaching this refusal (SB-0558).\
*Source: design 4.27, 5.36; S5.8; SD9-1, SD9-3, SD6-10; decision 0009, 0042, 0050, 0055* · *Verified by: TV-CI-029, TV-CI-030, TV-CI-036, TV-CI-037, TV-CI-038, TV-CI-040, TV-CI-041, TV-CI-043, TV-CI-046, TV-CI-063, TV-CI-106, TV-ERR-023, TV-ERR-024, TV-ERR-033, TV-PKI-028, TV-VER-009*

**SB-0433** The OIS SHALL, on `ois-not-authorized` or `ois-blocked`, alert its team, and send that client a new check-in only after its next hourly list refresh or with a new compliance certificate.\
*Source: design 4.28; SD9-4* · *Verified by: not testable by vector (an OIS’s behaviour over time)*

**SB-0434** A data client SHALL, when a new tester revocation list, or a new copy of a list that names it or of the authority statement of a state that lists it arrives, drop the cached checks it affects, and check again the check-ins and compliance certificates it holds.\
*Source: design 4.29; S10.7, S10.8; SD2-1* · *Verified by: not testable by vector (behaviour over time: a vector holds one input in one context)*

**SB-0435** A data client SHALL end the check-in of an OIS that no list naming it allows any more, as when each blocks it or requires a compliance certificate it no longer holds valid: it stops polling that OIS, and shows “no data from OIS X since T” for its operators.\
*Source: design 4.29; S10.7, S10.8; SD2-1, SD8-2; decision 0042* · *Verified by: not testable by vector (a client’s behaviour over time)*

A check-out is checked for identity only, so it is never refused over an expired compliance certificate or a block (SB-0578).

## Messages

| Object | Typ | Schema | Example |
| --- | --- | --- | --- |
| Compliance certificate | `sb-compliance+jwt` | [compliance.json](schemas/messages/compliance.json) | [claims](examples/sb-compliance/tester-t-ois-x.claims.json), [JWS](examples/sb-compliance/tester-t-ois-x.jws) |
| Tester revocation list | `sb-list+jwt` | [list.json](schemas/lists/list.json) | As the [revocation list](examples/sb-list/revocation-list.claims.json), with the withdrawn compliance certificates in `jtis` and `series` empty |
| Signed error | `sb-problem+jwt` | [problem.json](schemas/messages/problem.json) | [claims](examples/sb-problem/ois-not-authorized.claims.json), [JWS](examples/sb-problem/ois-not-authorized.jws) |

The compliance certificate travels in a check-in’s `credentials`, as in the [example check-in](examples/sb-check-in/ois-x-check-in.claims.json) ([section 5](05-lists-and-check-in.md)).

## Errors

| Code | HTTP | Signed | Sent when | Class |
| --- | --- | --- | --- | --- |
| `ois-not-authorized` | 403 | Yes, by the client | No list naming the client allows the OIS, and not every one blocks it: one at least requires a compliance certificate that none the check-in carries makes valid, or sets a minimum level that the OIS’s certificate does not meet while the minimum level of another list is met | Stop |
| `ois-blocked` | 403 | Yes, by the client | Every list naming the client blocks the OIS | Stop |

Both are of class Stop: the OIS alerts its team, and checks in again only after the next hourly list refresh or with a new compliance certificate ([section 9](09-errors.md)).

## Rationale

- **A say, not a workload.** States will want a say over which OISs talk to their data clients, as they have over service providers elsewhere in aviation, without approving each one themselves (SD2-1).
- **Compliance apart from trust.** Testing is kept apart from a state’s own trust decision, and V0 carries one signed credential on the wire, not an online list. The state keeps no list of whom it trusts; a tester cancels a certificate through its own revocation list, and clients see it within the hour (SD2-1).
- **`ca` in the certificate.** Naming the CAs that may certify the OIS stops a certificate misissued under the same participant ID from reusing the compliance certificate (SD2-1).
- **“warn”.** Flagging the data, rather than dropping it, means a controller does not lose sight of a balloon over paperwork (SD2-1).
- **Blocking.** Blocking is the state’s own lever, with no CA involved, so the state can pull it at once (SD10-3).
- **Testers recognized state by state.** With no central list, each state names the testers it accepts in its own statement (decision 0028).
- **Each state’s policy over its own credentials.** A client that several states list answers to each for that state’s data: an OIS one state blocks still serves the others’ credentials, and never that state’s (decision 0042).
- **Check-out by identity only.** An OIS leaving is never refused over an expired compliance certificate or a changed manifest (SD5-6).
- **Governance stays outside.** How testers are accredited, and how far states harmonize their policies, are questions for the working group to raise with states, not protocol (SD2-1).

## Design rules kept informative

| Design rule | Why |
| --- | --- |
| 4.1 | A principle, stated under “The state’s OIS policy”; SB-0404 states the state’s lever |
| 4.10 | Superseded by decision 0028: a state’s own statement names the testers it recognizes, so item 1 of decision 0012 is withdrawn |
| 4.18 | What V0 leaves out, an allow-list: a note under “The state’s OIS policy” |
| 4.19 | A rule on how the protocol evolves, which section 13 states |
| 4.20 | The V0 demo’s settings, not protocol requirements |
