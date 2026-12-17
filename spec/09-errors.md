# 9. Errors

*Normative. Working draft for discussion.*

## Purpose

One error model serves every signed message, in both directions. A receiver answers a stranger with a terse unsigned error; once the sender’s certificate and signature have validated, every error except 429 and 503 is signed, specific and bound to the message it refuses, so the sender can prove what it was told. Each code has one class, wait, fix or stop, which tells the sender what to do next, and a fault report tells the sender of a signed answer that its answer failed its checks.

The rules are written for a request from a data client to an OIS; at a check-in the roles swap, and the client is the one that refuses ([section 5](05-lists-and-check-in.md)).

## The concepts

| Concept | In plain words |
| --- | --- |
| Unsigned error | What a receiver answers before it knows who is asking: a status and one code, and nothing more. |
| Signed error | What it answers once the sender’s certificate and signature have validated: a specific code, bound to the refused message, which the sender can keep as proof. |
| Code | The machine-readable name of an error, such as `clock-skew`. V0 has 13. |
| Class | What a code tells the sender to do next: wait, fix or stop. |
| Warning | What a 200 carries for each thing the answer dropped. An answer in part is never an error. |
| Sub-reason | Why one region was dropped, or why one authorization did not count. |
| Fault report | A signed report that the receiver of a signed answer or receipt sends back when that message fails its checks, so that the real sender learns of it. |

## The flow

```mermaid
sequenceDiagram
    participant S as Sender
    participant R as Receiver
    S->>R: Signed message, a query, a check-in or a fault report
    Note over R: Size, rate, format, time, replay, then who is asking, certificate and signature
    alt Fails before the signature validates
        R-->>S: Unsigned problem+json, the status and one code
    else The sender is known
        Note over R: Cost limits, authorizations, scope, area, policy, version
        alt Fails
            R-->>S: Signed problem, specific, bound to the message, except 429 and 503
        else Passes, maybe in part
            R-->>S: 200, signed, with a warning for each item dropped
        end
    end
    Note over S: React by class, wait, fix or stop, and keep each signed error
    opt A signed answer or receipt fails its checks
        S->>R: Fault report, signed, to the fault-reports address of the check-in
        R-->>S: 202, with a signed receipt
    end
```

*Figure: Errors and fault reports, flow SD-9. Above the first split the receiver does not know who is asking and signs nothing; below it every error is signed and specific, except 429 and 503.*

```mermaid
flowchart TB
    R[A refusal arrives, with its code]
    W[Wait: nothing is wrong with the message. Retry later, backing off. The codes rate-limited and unavailable]
    F[Fix: only the team of the sender can repair it. Alert it, and do not send the same message again. The codes request-too-large, malformed, unsupported-version, clock-skew, too-complex and area-outside-scope]
    S[Stop: the receiver rejects who the sender is or what it holds. Alert, and try again only after the next hourly refresh or with a new credential. The codes unauthenticated, credential-invalid, scope-not-granted, ois-not-authorized and ois-blocked]
    R --> W
    R --> F
    R --> S
```

*Figure: The three classes, and the codes of each. A sender that does not know a code falls back on its HTTP status.*

## Walk-through

1. **Until it knows who is asking, the receiver signs nothing.** Size, rate, format, time and replay come first, then the sender’s certificate and signature. A refusal there is an unsigned `application/problem+json` body: the status and one code. Codes about the message itself are specific; every failure of identity is one code, `unauthenticated`.
2. **Once the sender is known, every refusal is signed**, except a 429 or a 503: a JWS of typ `sb-problem+jwt`, with a specific code, bound to the message by its ID and hash, with the lists the receiver relied on.
3. **What the receiver can answer in part, it answers**, with a 200 and a warning for each item it drops: `region-dropped`, `credential-rejected` or `truncated`, each with its sub-reason or count.
4. **The sender reacts by the code’s class.** Wait: retry later, backing off. Fix: alert its own team, and never resend the same message unchanged before its next list refresh. Stop: alert its team, and the entity it serves for a credential, and try again only after the next hourly list refresh or with a new credential.
5. **The receiver of a signed answer or receipt that fails its checks sends a fault report** to its sender’s fault-reports address, from the check-in, so it reaches the real participant even when an impostor sent the bad answer. The report’s receiver checks it, alerts its team and answers 202 with a signed receipt.

## Worked example

This example is informative. It uses the cast of [section 0](00-introduction.md#the-example-used-throughout).

**A withdrawal, seen from the client.**

| Time (UTC) | What happens |
| --- | --- |
| 14:05 | Authority A withdraws credential C1: it publishes version 32 of its [revocation list](examples/sb-list/revocation-list.claims.json), which names C1. |
| 14:10 | OIS X fetches the new list at its hourly refresh, drops its cached result for the chain, and checks it again. |
| 14:10:30 | Client V’s next query carries C1 and D1 as before. It passes gates 1 to 6. At gate 7, C1 is `revoked` and D1 has `no-valid-parent`, so no chain is valid. OIS X answers with a signed 403 `credential-invalid` ([claims](examples/sb-problem/credential-invalid.claims.json)): bound to the query by its ID and hash, listing both authorizations and why, and naming revocation list 32 among the lists it relied on. |
| 14:10:31 | The class of `credential-invalid` is Stop. Client V keeps the signed error, alerts its team and Entity E, counts a failed poll of OIS X, and asks OIS X again only after its next hourly refresh or with a new credential. |

Another OIS may fetch the same list only at 14:50, and answer Client V until then. Each is right by what it knew, and each answer names the list versions it relied on.

**A fault report.** An answer from OIS X holds a flight 0.37 NM outside the area applied, beyond the 0.25 NM tolerance. Client V drops the flight as an anomaly and sends OIS X a signed fault report with the code `content-invalid` ([claims](examples/sb-fault-report/client-v-content-invalid.claims.json)), to the fault-reports address under the base of OIS X’s check-in. OIS X checks the report, alerts its team, and answers 202 with a signed [receipt](examples/sb-fault-report-receipt/ois-x-fault-report-receipt.claims.json). Vector TV-AQ-024 is the answer and the report, and TV-ERR-015 the report accepted.

**What changes the outcome.** Each row names the vector that tests it.

| What happens | What the receiver does | Vector |
| --- | --- | --- |
| A fault report is addressed to another OIS, and its signature is bad too | Refuses for the audience, at gate 2, with an unsigned 401: the first failure wins | TV-ERR-012 |
| A second fault report comes 59 s after the last one accepted from that sender | Refuses with an unsigned 429 and a `Retry-After` | TV-ERR-013 |
| A fault report carries a code from a later minor, which the receiver does not know | Accepts it, and answers with a receipt | TV-ERR-004 |
| A request is refused `credential-invalid` | The signed refusal carries the statement, lists, revocation lists and CRLs relied on | TV-ERR-020 |
| A check-in is refused `ois-blocked` | The refusal is signed by the data client | TV-ERR-024 |

## Requirements

### Unsigned errors, before the sender is known

**SB-0900** A receiver SHALL NOT sign an error before the sender’s certificate and signature have validated.\
*Source: design 9.2; S9.3, S9.4; SD9-1, TS-8, CK-1* · *Verified by: TV-AQ-002, TV-AQ-012, TV-AQ-014, TV-ERR-001*

**SB-0901** A receiver SHALL send an unsigned error as an `application/problem+json` body valid against [the unsigned-error schema](schemas/common/unsigned-problem.json), with the HTTP status, one code and a title, plus its versions for `unsupported-version` and its time for `clock-skew`, and nothing more.\
*Source: design 9.3, 9.4; S9.4; SD9-2, SD6-10, RS-5* · *Verified by: TV-AQ-005, TV-AQ-007, TV-AQ-114, TV-ERR-005, TV-ERR-007, TV-ERR-029*

**SB-0902** A receiver SHALL answer every failure of identity before the signature validates with `unauthenticated`, without saying which check failed: a wrong audience, a replay, a sender on no data-client list or entity client list (SB-0640), a bad signature, or a bad or revoked certificate.\
*Source: design 9.5; S9.4; SD9-2, CK-12; decision 0043, 0065* · *Verified by: TV-AQ-006, TV-AQ-011, TV-AQ-012, TV-AQ-013, TV-AQ-014, TV-ERR-006, TV-ERR-008, TV-ERR-012*

### Signed errors, once the sender is known

**SB-0905** A receiver SHALL sign every error once the sender’s certificate and signature have validated, except a 429 or a 503.\
*Source: design 9.6; S9.5, S9.6; SD9-1, SD6-6, TS-8, CK-12* · *Verified by: TV-AQ-016, TV-AQ-017, TV-AQ-019, TV-AQ-020*

**SB-0906** A receiver SHALL send a signed error as a compact JWS of typ `sb-problem+jwt`, in `application/jose`, whose claims are valid against [the signed-error schema](schemas/messages/problem.json): problem details with one specific code, bound to the message it refuses by that message’s `jti` and SHA-256.\
*Source: design 9.7; S9.6; SD9-1, SD9-5, SD6-10; decision 0055* · *Verified by: not testable by vector (the form of the signed error an OIS sends; a vector’s outcome is the OIS’s decision, not its bytes, and SB-0152 tests the client’s check of it)*

**SB-0907** A receiver SHALL give in each signed error, in `relied_on`, the lists and CRLs it consulted for the decision, as an answer does (SB-0682); a data client that refuses a check-in lists an authority statement only when it looked up a tester in it.\
*Source: design 9.7; SD8-5; decision 0009, 0049, 0066* · *Verified by: TV-ERR-018, TV-ERR-019, TV-ERR-020, TV-ERR-021, TV-ERR-022, TV-ERR-023, TV-ERR-024, TV-ERR-025, TV-ERR-033*

**SB-0908** A receiver SHALL send a 429 `rate-limited` or a 503 `unavailable` unsigned, at any gate, with a `Retry-After` header that gives, in whole seconds and at least 1, the time until the limit lifts or until it expects to answer again.\
*Source: design 9.8; SD9-5, SD9-1, RS-5; decision 0066* · *Verified by: TV-AQ-015, TV-AQ-050, TV-ERR-002, TV-ERR-013*

**SB-0909** A sender SHALL follow the `retry_after` of a signed error that carries one, over any `Retry-After` header.\
*Source: design 9.9; SD9-5* · *Verified by: not testable by vector (a sender’s behaviour over time)*

**SB-0910** A data client SHALL count a 429 as a failed poll, and keep the unsigned response.\
*Source: design 9.10; SD9-5, SD8-2* · *Verified by: not testable by vector (behaviour over several polls)*

A flooding client cannot make a receiver sign its refusals, which is why 429 and 503 are never signed; so no signed error of V0 carries `retry_after`, a field the schema keeps for a later version.

### Codes

The codes are open sets, checked by form. An error code, a warning, a sub-reason of an authorization and a fault-report code are each lower-case words joined by hyphens ([the form](schemas/common/code.json)), and the schemas check no more of them. The tables of this section list the codes of core 0.0, V0 ([section 13](13-versions.md)); a later minor of core 0 may add codes, and what a receiver does with one it does not know is set out below.

V0 has exactly these 13 error codes. A problem’s `type` is `urn:sb:problem:` followed by its code.

| Code | HTTP | Signed | Sent when | Class |
| --- | --- | --- | --- | --- |
| `request-too-large` | 413 | No | A check-in or fault report over 256 kB (P-23), or a query over 2,048 kB (P-48), before parsing | Fix |
| `rate-limited` | 429 | No, at any gate, with `Retry-After` | Too many requests, per address or per sender | Wait |
| `unavailable` | 503 | No, with `Retry-After` | The receiver is overloaded | Wait |
| `malformed` | 400 | No, or yes for crossing polygon edges (SB-0649) | Not a compact JWS, a header that fails its schema (a certificate member missing or badly encoded, a wrong typ or algorithm), bad JSON, a member name twice (SB-5102), a claim against its schema, an `sb_ver` that fails its own, a lease or an `exp` that is not exactly its window, an altitude band that is not barometric in both bounds (SB-0637), an endpoint that breaks the endpoint rule (SB-0546), a boundary-map version no statement pins at a configured hash | Fix |
| `unsupported-version` | 400 | No for a core major, or a profile’s major, the receiver does not support; yes, from a data client, for a check-in that lists no version it can still use (SB-0926) | A well-formed `sb_ver` names a core major, or a profile’s major, the receiver does not support, or every version a check-in lists is unknown to the client or past its sunset; lists the receiver’s versions, or the client’s manifest | Fix |
| `clock-skew` | 401 | No | Issued-at more than 30 s (P-01) from the receiver’s clock, or `exp` more than 30 s before it; gives the receiver’s time | Fix |
| `unauthenticated` | 401 | No | Wrong audience, replay, a sender on no data-client list or entity client list (SB-0640), a bad signature, a bad or revoked certificate; which one is not said | Stop |
| `too-complex` | 413 | Yes | Over 64 credentials, 50 regions, 1,000 vertices or 500 IDs (gate 6) | Fix |
| `credential-invalid` | 403 | Yes | No valid authorization chain; lists each authorization and why (gate 7) | Stop |
| `scope-not-granted` | 403 | Yes | No valid chain grants the scope the query needs | Stop |
| `area-outside-scope` | 403 | Yes | Nothing asked for lies within what the chains allow | Fix |
| `ois-not-authorized` | 403 | Yes, by the client | No list naming the client allows the OIS, and not every one blocks it: one at least requires a compliance certificate that none the check-in carries makes valid, or sets a minimum level that the OIS’s certificate does not meet while the minimum level of another list is met | Stop |
| `ois-blocked` | 403 | Yes, by the client | Every list naming the client blocks the OIS | Stop |

**SB-0914** A receiver SHALL refuse a message only with one of the 13 codes of the table above, with that code’s HTTP status, and signed or unsigned as the table and SB-0900 to SB-0908 set out.\
*Source: design 9.14, 9.1; S9.1, S9.2; SD9-3, RS-5, RS-6* · *Verified by: TV-AQ-002, TV-AQ-005, TV-AQ-007, TV-AQ-016, TV-AQ-019, TV-AQ-020*

**SB-0915** A sender SHALL send only the error codes, warnings, sub-reasons and fault-report codes that this section lists for the version its `sb_ver` names: for core 0.0, V0, the 13 error codes, the three warnings, the 17 sub-reasons, the two reasons for a dropped region or item and the seven fault-report codes of its tables.\
*Source: design 13.7, 9.14; decision 0064, 0065* · *Verified by: not testable by vector (a sender’s choice: the tools compare every code of a message that names core 0.0, in the vectors and the examples, and every code the verifier sends, with these lists)*

**SB-0916** A sender SHALL act on an error whose code it does not know by its HTTP status, rather than refuse it as not the message expected: a 429 or a 503 as Wait, a 401 or a 403 as Stop, and any other 4xx as Fix. A code of a later minor may come with any 4xx or with 503.\
*Source: design 9.16, 13.7; SD9-3; decision 0064* · *Verified by: TV-AQ-161, TV-AQ-162, TV-AQ-163, TV-AQ-164, TV-AQ-165, TV-AQ-166, TV-AQ-172, TV-AQ-173*

**SB-0917** A sender SHALL discard an error whose code V0 lists but whose status is not that code’s, or that comes unsigned with a code V0 sends only signed, as not the error it claims to be, and accept a 429 or a 503 that comes signed once it passes the checks of SB-0152.\
*Source: design 9.14, 9.16; decision 0064, 0066* · *Verified by: TV-AQ-174, TV-AQ-175, TV-AQ-176*

**SB-0926** A data client SHALL refuse a check-in, other than a check-out, with a signed 400 `unsupported-version` carrying its manifest when none of the versions the check-in lists is one its manifest holds that is not past its sunset, a sunset being past when it is at or before the client’s clock, at the version check that follows the OIS policy (SB-0550); the OIS is authenticated by then, so the refusal is always signed.\
*Source: design 9.26, 13.25; S13.8; SD13-3; decision 0052* · *Verified by: TV-CI-072, TV-CI-073, TV-CI-101, TV-CI-102*

New codes of the four kinds come only with a new minor version ([section 13](13-versions.md)). The statuses are those of ASTM F3411 and F3548 where they overlap (400, 401, 403, 413, 429); what the State Bridge adds is a machine-readable code, a signature, and a Retry-After inside it.

### Warnings and sub-reasons

An answer that drops part of what was asked is a 200, never an error, and drops nothing silently (SB-0685). The table lists the warnings and the sub-reasons of core 0.0, V0, and the two reasons that a `region-dropped` warning and a dropped item in `area_applied.items` give, which are the same two, as the row of `region-dropped` lists them and which are checked by their form like the other codes.

| Warning or code | Sub-reasons, one per item |
| --- | --- |
| `region-dropped` | `outside-authorization`: no chain allows the request item, or a delegation names a region its credential does not (SB-0669); `capped`: the cut to the authority’s own statement removes it (SB-0657) |
| `credential-rejected`, and each authorization a `credential-invalid` lists | `malformed`, `unknown-claim` (naming the claim and the `sb_ver`), `wrong-purpose`, `issuer-not-trusted`, `signature-invalid`, `crl-stale`, `expired`, `not-yet-valid`, `outlives-signer`, `boundary-map-unknown`, `limit-not-evaluable`, `no-revocation-list`, `revoked`, `no-valid-parent`, `not-delegable`, `wrong-subject`, `client-not-listed`, as [section 3](03-authorization.md) sets out |
| `truncated` | None: the count of flights left out (SB-0679) |

**SB-0912** The OIS SHALL report what it drops from a request it answers in part only with the warnings `region-dropped`, `credential-rejected` and `truncated`.\
*Source: design 9.12; S9.7; AU-10, RQ-11* · *Verified by: TV-AQ-018, TV-AQ-022, TV-AQ-037*

**SB-0913** The OIS SHALL give each warning, and each authorization that a `credential-invalid` lists, one sub-reason of the table above, except a `truncated` warning, which gives the count of flights left out.\
*Source: design 9.13; S9.7; AU-10; decision 0027* · *Verified by: TV-AQ-017, TV-AQ-018, TV-AQ-022*

**SB-0923** A data client SHALL accept an answer that carries a warning whose code it does not know, as it accepts one that carries a warning of V0, and count it as an answer in part.\
*Source: design 13.7, 9.12; decision 0064* · *Verified by: TV-AQ-167*

**SB-0924** A data client SHALL count an authorization as rejected for the sub-reason a `credential-rejected` warning gives it, whether or not the client knows that sub-reason, and keep the sub-reason as given.\
*Source: design 13.7, 9.13; decision 0064* · *Verified by: TV-AQ-168*

**SB-0925** A data client SHALL keep a region or an item that an answer drops for a reason it does not know as dropped, and show the reason as given, without taking the label for an anomaly: its rerun of a dropped item (SB-0696) applies whatever the reason.\
*Source: design 13.7, 9.12; decision 0064* · *Verified by: TV-AQ-169, TV-AQ-170, TV-AQ-171*

A `credential-invalid` error is a refusal of class Stop whatever sub-reasons it lists, so a sub-reason a data client does not know changes nothing there. How a data client shows an unknown warning or sub-reason is its display rule (SB-5602).

### What the sender does, by class

“Its team” means the people who run the sender’s system; how they are alerted, by a log, a page or an email, is outside the protocol.

**SB-0918** A sender SHALL, after a refusal of class Wait or no answer at all to a message other than a fault report, retry later, backing off as [section 8](08-fan-out.md) sets out and honouring any `Retry-After`, each retry a new message with a new `jti` and `iat`.\
*Source: design 9.18, 9.19, 9.1; S9.9; SD9-4, TS-6, SD8-3* · *Verified by: not testable by vector (a sender’s behaviour over time)*

**SB-0919** A sender SHALL, after a refusal of class Fix, alert its team, and never send the same message again unchanged, that is with the same claims apart from `jti`, `iat` and `exp`, before its next list refresh (P-06).\
*Source: design 9.20; S9.9; SD9-4; decision 0055* · *Verified by: not testable by vector (a sender’s behaviour over time)*

**SB-0920** A sender SHALL, after a refusal of class Stop, alert its team and, for a credential, the entity it serves, and send the refused message, or another of its kind, to that receiver again only after its next hourly list refresh or with a new credential.\
*Source: design 9.21; S9.9; SD9-4* · *Verified by: not testable by vector (a sender’s behaviour over time)*

**SB-0921** A data client SHALL keep every signed error it receives that passes its checks (SB-0152) as evidence, with the request it refuses.\
*Source: design 9.23; S9.9; LG-2* · *Verified by: not testable by vector (storage)*

**SB-0922** A receiver SHALL log and alert locally on repeated failed authentication, counting its refusals before authentication per network address and reason rather than logging each one.\
*Source: design 9.24; S9.9; LG-7, LG-1, S12.2* · *Verified by: not testable by vector (a log)*

For a data client, a refusal of any class is also a failed poll (SB-0815). V0 has no protocol message for repeated failed authentication.

### Fault reports

A fault report goes back to the sender of a signed answer or receipt that failed its receiver’s checks, both ways: a data client reports a bad answer to the OIS that checked in, and an OIS reports a bad receipt to the client. Its purpose is to tell the real sender that its message could not be used, so that its operators can repair it, whoever sent the bad one. A fault report is not sent about a signed error, which carries no data and which its supposed sender may never have sent, nor about a receipt for a fault report, nor about a message whose `jti` cannot be read, which leaves nothing to name. Two codes report a message that was accepted, so that its sender can act: `endpoints-changed`, about a check-in, and `level-not-met`, about an answer.

| Code | The message reported |
| --- | --- |
| `signature-invalid` | Its signature, or its signer’s certificate, fails the checks of section 2, a thumbprint that does not match its certificate and a path that does not end at the anchors of the signer’s state included |
| `signer-mismatch` | It is signed by another participant than the one checked in, or came from another endpoint than one of the check-in |
| `request-mismatch` | Its audience, or its binding to the message it answers, is wrong, or its issued-at is out of the clock window, for a receipt as for an answer |
| `malformed` | It is not the message expected: its header fails its schema (a forbidden member, a certificate member missing or badly encoded, an algorithm that is not allowed, a wrong typ), a member name comes twice, its content type or status is wrong, or its claims fail the schema of that message |
| `content-invalid` | Its content fails the receiver’s checks, such as a flight outside the area applied, an operator not recorded, or results missing or extra |
| `endpoints-changed` | It is a check-in naming an endpoint the client has not seen from that OIS (SB-0580) |
| `level-not-met` | It is an answer the client kept, signed with a certificate below the minimum level of a list that names the client: the OIS has until its next check-in to sign at that level (SB-5623) |

These are the fault-report codes of core 0.0, V0.

**SB-0930** A receiver SHALL send a signed fault report, within the limits of SB-0933, about each signed answer it rejects or whose results it drops, and each receipt it rejects other than a receipt for a fault report (SB-0939), naming that message by its `jti` and SHA-256, with one code of the table above and any detail.\
*Source: design 9.27, 9.28, 9.30; S9.10; SD9-6, SD6-10; decision 0049, 0055* · *Verified by: TV-AQ-024, TV-AQ-028, TV-AQ-091, TV-AQ-092, TV-AQ-093, TV-AQ-094, TV-AQ-095, TV-AQ-097, TV-AQ-098, TV-AQ-099, TV-AQ-100, TV-AQ-101, TV-AQ-102, TV-AQ-103, TV-AQ-105, TV-AQ-106, TV-AQ-117, TV-AQ-118, TV-AQ-119, TV-AQ-120, TV-AQ-121, TV-AQ-122, TV-AQ-128, TV-AQ-131, TV-AQ-138, TV-AQ-139, TV-AQ-143, TV-AQ-147, TV-AQ-158, TV-AQ-159, TV-AQ-177, TV-AQ-179, TV-AQ-187, TV-AQ-198, TV-AQ-199, TV-AQ-200, TV-AQ-201, TV-AQ-202, TV-AQ-205, TV-ENV-028*

**SB-0931** A sender SHALL send each fault report as a compact JWS of typ `sb-fault-report+jwt`, in `application/jose`, whose claims are valid against [the fault-report schema](schemas/messages/fault-report.json), which checks its code by its form.\
*Source: design 9.27; S9.10; SD9-6, SD6-10; decision 0064* · *Verified by: TV-ERR-003, TV-ERR-004, TV-ERR-027*

**SB-0932** A data client SHALL receive fault reports at `{base}/statebridge/v0/fault-reports`, its base being its check-in address less `/statebridge/v0/check-ins`.\
*Source: design 9.29; SD9-6; RQ-1, RQ-2* · *Verified by: not testable by vector (an endpoint’s presence)*

**SB-0933** A sender SHALL send at most one fault report about each message it rejects, none about a message whose `jti` it cannot read, never resend it, and send at most one a minute (P-41) to any one receiver, an `endpoints-changed` report included (SB-0940), logging the rejections it does not report; a report refused, or left without a receipt, falls to SB-0937.\
*Source: design 9.34; S9.10; SD9-6; decision 0049* · *Verified by: not testable by vector (a property of several messages)*

**SB-0934** A receiver SHALL check a fault report as it checks a query up to its signature, in the order of SB-0624: its size (256 kB, P-23), per-address rate, format, version, claims, audience, time, replay, the sender’s certificate and the signature, a data client holding an OIS’s certificate to the anchors of the OIS’s state alone, at no minimum level, and refuse it as SB-0900 to SB-0902 set out.\
*Source: design 9.33; S9.10; SD9-6; decision 0048, 0049, 0054, 0055, 0065* · *Verified by: TV-ERR-001, TV-ERR-002, TV-ERR-003, TV-ERR-004, TV-ERR-005, TV-ERR-006, TV-ERR-007, TV-ERR-008, TV-ERR-009, TV-ERR-010, TV-ERR-011, TV-ERR-012, TV-ERR-015, TV-ERR-016, TV-ERR-017, TV-ERR-026, TV-ERR-027, TV-ERR-029, TV-ERR-030, TV-ERR-031, TV-ERR-032*

**SB-0935** A receiver SHALL refuse with 429 `rate-limited`, unsigned and with a `Retry-After` header, a fault report that comes less than a minute (P-41) after the last one it accepted from the same sender, once the sender’s signature has validated, as the per-client rate of gate 6 is counted in [section 6](06-area-query.md) (SB-0646).\
*Source: design 9.34; SD9-6; decision 0049* · *Verified by: TV-ERR-013, TV-ERR-014, TV-ERR-028*

**SB-0936** A receiver SHALL alert its team on each fault report it accepts, and answer it with 202 and a compact JWS of typ `sb-fault-report-receipt+jwt`, whose claims are valid against [the receipt schema](schemas/messages/fault-report-receipt.json), bound to the report by its `jti` and SHA-256.\
*Source: design 9.33; S9.10; SD9-6, SD6-10* · *Verified by: TV-ERR-014, TV-ERR-015, TV-ERR-016, TV-ERR-027*

**SB-0937** A sender SHALL log a fault report that is refused or gets no receipt, and alert its team, which calls the receiver’s operations contact: for a data client, the OIS’s from its check-in.\
*Source: design 9.35; S9.10* · *Verified by: not testable by vector (an operating procedure)*

**SB-0938** A receiver SHALL discard and log a signed error that fails its checks (SB-0152), count its request as unanswered, and send no fault report about it.\
*Source: design 9.27, 6.71; decision 0049* · *Verified by: not testable by vector (a report not sent: a vector states what an implementation produces, and the format has no way to state that nothing is produced; the discard itself is tested with the signed errors of the area-query suite)*

**SB-0939** A receiver SHALL discard and log a receipt for a fault report that fails its checks (SB-0152), and send no fault report about it.\
*Source: design 9.27, 9.33; decision 0049, 0055* · *Verified by: not testable by vector (a report not sent: the format has no way to state that nothing is produced, and no kind of vector brings a fault-report receipt to a receiver)*

**SB-0940** A data client SHALL send an `endpoints-changed` fault report about a check-in that names an endpoint it has not seen from that OIS (SB-0580), counting it against the limit of SB-0933 and sending it as soon as that limit allows.\
*Source: design 9.27, 9.34; decision 0055* · *Verified by: not testable by vector (a timing: no vector sets a client’s count of reports in the last minute)*

**SB-0941** A data client SHALL test that the sender of a fault report is an OIS it holds a check-in from, its lease running or ended, where gate 3 tests a request’s sender, after the replay check and before the certificate, and refuse any other sender with an unsigned 401 `unauthenticated`.\
*Source: design 9.33; SD9-6; decision 0049, 0055, 0066* · *Verified by: TV-ERR-026, TV-ERR-031*

**SB-0942** A receiver SHALL accept a fault report whose code is of the form of this section but is not one it knows, as it accepts a report of V0: answer it as SB-0936 sets out, and log its code as given.\
*Source: design 13.7, 9.27; decision 0064* · *Verified by: TV-ERR-004*

The OIS takes fault reports at `{base}/statebridge/v0/fault-reports`, under the base of its check-in (SB-0122). A data client sends its reports to the OIS that checked in, under the base of that check-in, so they reach the real OIS even when the bad answer came from an impostor (SB-0697); an OIS sends its reports about a receipt to the client’s address (SB-0567).

## Messages

| Message | Typ | Schema | Example |
| --- | --- | --- | --- |
| Signed error | `sb-problem+jwt` | [problem.json](schemas/messages/problem.json) | [claims](examples/sb-problem/credential-invalid.claims.json), [JWS](examples/sb-problem/credential-invalid.jws); at a check-in, [claims](examples/sb-problem/ois-not-authorized.claims.json), [JWS](examples/sb-problem/ois-not-authorized.jws) |
| Unsigned error | `application/problem+json` | [unsigned-problem.json](schemas/common/unsigned-problem.json) | [body](examples/problem-details/clock-skew.json) |
| Fault report | `sb-fault-report+jwt` | [fault-report.json](schemas/messages/fault-report.json) | [claims](examples/sb-fault-report/client-v-content-invalid.claims.json), [JWS](examples/sb-fault-report/client-v-content-invalid.jws); `endpoints-changed`, [claims](examples/sb-fault-report/client-v-endpoints-changed.claims.json), [JWS](examples/sb-fault-report/client-v-endpoints-changed.jws); `malformed`, [claims](examples/sb-fault-report/client-v-malformed.claims.json), [JWS](examples/sb-fault-report/client-v-malformed.jws) |
| Fault report receipt | `sb-fault-report-receipt+jwt` | [fault-report-receipt.json](schemas/messages/fault-report-receipt.json) | [claims](examples/sb-fault-report-receipt/ois-x-fault-report-receipt.claims.json), [JWS](examples/sb-fault-report-receipt/ois-x-fault-report-receipt.jws) |

The fault-reports address of each side is in the [OpenAPI file](api/openapi.yaml).

## Errors

This section is the catalogue of errors: the code table and the warnings above. A fault report is refused as a query is, before its signature validates, and with a 429 past one a minute.

## Rationale

- **Signing starts with identity.** Until the certificate and signature validate, the receiver does not know who is asking, and signing for strangers would make it a free signing service. From then on, a signed error bound to the request’s hash lets the sender prove what it was told (SD9-1, TS-8).
- **Terse unsigned errors.** A real client with a wrong clock needs a hint, so codes about the message itself are specific; someone probing for valid client names should learn nothing, so every failure of identity is one code (SD9-2).
- **429 and 503 unsigned at any gate.** A flooding client cannot make the receiver sign its refusals; so no signed error of V0 carries a Retry-After, and the field stays in the schema for a later version (SD9-5; decision 0055).
- **Classes.** Each class says plainly what the sender does next. Wait means nothing is wrong with the message; Fix means only the sender’s own team can repair it, as when its clock is wrong; Stop means the receiver rejects who the sender is or what it holds, as when its credential is withdrawn (SD9-4).
- **Codes close to ASTM.** A list that grows only with a minor version, with a fallback on the HTTP status, keeps every implementation saying the same thing for the same failure (SD9-3).
- **Open sets, checked by form.** Section 13 lets a minor add a code, so a schema that listed the codes would make an implementation built on V0 refuse the first minor that adds one. The schemas check a code by its form, the version’s list is this section’s, and a sender sends only its own version’s codes (SB-0915): the tools check that, so that a receiver is never taught to expect more. What a receiver does with a code it does not know is fixed here for each kind (SB-0916, SB-0923, SB-0924, SB-0942), and the vectors bring one of each to a V0 receiver, as RFC 8701 asks of an extension point, so that an implementation does not harden against it (design 13.7; decision 0064).
- **Format before meaning.** A part that cannot be read as what it should be is `malformed`, and a check of meaning reads only a part that passed its format: an implementation cannot weigh a value it cannot read, so two of them no longer answer one case differently. The one exception is an authorization’s unknown claim and its purpose, read before the rest of its schema so that the holder of another protocol’s token is told what is wrong (decision 0048, decision 0055).
- **`malformed` and `content-invalid` apart.** The two send an operator to different places: its encoder, or its data (decision 0049).
- **Fault reports.** A client that drops a bad answer silently leaves the OIS unaware that it is broken, or being impersonated. Sending to the check-in address reaches the real OIS even when an impostor sent the bad answer (SD9-6).

## Design rules kept informative

| Design rule | Why |
| --- | --- |
| 9.15 | How the protocol evolves, which section 13 states: a note under “Codes” |
| 9.17 | Where the statuses come from: a note under “Codes” |
| 9.22 | SB-0815 states it: a note under “What the sender does, by class” |
| 9.25 | SB-0562 states it for the check-in |
