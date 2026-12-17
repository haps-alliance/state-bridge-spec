# 12. Audit

*Normative. Working draft for discussion.*

## Purpose

What the flows already keep becomes evidence a state can check. Every protocol message is a signed, self-contained object, so an auditor can verify it long afterwards without trusting whoever kept it: the data client keeps the full signed pairs, the OIS a light row per request, by hash, and issuers every version of every list they published. Evidence is asked for and handed over out of band in V0, in one export format that one tool reads from either side.

## The concepts

| Concept | In plain words |
| --- | --- |
| Signed pair | A request and its answer, each signed by its author, which the data client keeps in full. |
| Light row | The OIS’s log line for one authenticated request: who asked, under which certificate and authorizations, by hash; the outcome; the answer’s hash; the flights returned per operator. |
| Archive | Every version of each list an issuer published, by sequence number, and every CRL a CA issued, so that the lists in force at a past moment can be fetched. |
| Export | Evidence handed to a state, out of band, in one format: JSON Lines, a record per signed object and a row per request. |
| As it stood | How old evidence is judged: with the lists and CRLs in force when the receiver logged it, never by the time the signer wrote. |
| Matching | How a dispute is settled: the client’s pairs against the OIS’s rows, by request ID and hash. |

## The flow

```mermaid
sequenceDiagram
    participant C as Data client
    participant O as OIS
    participant I as Issuers and CAs
    participant A as Auditor, for a state
    Note over C,A: Keep what the flows already produce
    C->>O: Signed request, kept
    Note over O: One light row per authenticated request, by hash
    O-->>C: Signed answer, bound to the request hash
    Note over C: Keep the pair, its checks, its receive time, the lists relied on, the cycle ID
    Note over I: Keep every version of every list, every CRL
    Note over C,A: Audit and dispute
    A-)C: Evidence for a window, a region, a request or a cycle ID, outside the protocol
    A-)O: The same request, under its own credentials, outside the protocol
    C--)A: Signed pairs, in the export format
    O--)A: Light rows, check-ins, receipts and fault reports, in the export format
    I--)A: The lists and CRLs in force at the time, from their archives
    Note over A: Verify offline, as each message stood when it was received
    Note over A: Match both sides by request ID and hash
```

*Figure: Audit and dispute, flow SD-12. Keeping costs nothing extra, since the evidence is what each side already holds; the audit checks it against the lists and CRLs in force at the time, then matches the two sides.*

```mermaid
flowchart TB
    Q{For one request ID and hash, what do the two sides hold}
    A[Settled: the request was asked and answered, and the signatures say what was in it]
    B[The request never arrived at the OIS]
    C[The OIS answered, but the client did not keep the pair. The hash in the row confirms a copy if one turns up]
    Q -->|the client holds the pair, and the OIS holds the row| A
    Q -->|the client holds the request, and the OIS holds no row| B
    Q -->|the OIS holds the row, and the client holds no pair| C
```

*Figure: Matching the two sides in a dispute. Signatures settle what was said; logs settle only what arrived.*

## Walk-through

1. **The data client keeps every signed pair**: each request it sends and each answer it receives, with the result of its checks, its receive time, the lists the answer relied on, and the cycle ID.
2. **The OIS keeps one light row per authenticated request**: who asked, under which certificate and credentials, by hash; the outcome and its warnings; the answer’s hash; the flights returned per operator; the times. Both sides keep every check-in, receipt and fault report in full.
3. **Every issuer keeps every version of each list it published**, by sequence number, and each CA its CRLs, so the lists in force at any moment can be fetched later.
4. **A state asks for evidence out of band**, under its own credentials, for a time window, a region, a request ID or a cycle ID. Each side exports what that state’s credentials cover, in one format: JSON Lines, with a record per message and a row per request.
5. **An auditor verifies the evidence offline, as it stood when received**: each signature and its path to the anchors [section 2](02-identity.md) sets for its signer, each certificate’s status by the CRL in force at the receiver’s logged time, each answer’s binding to its request, and the lists relied on, fetched from the issuers’ archives.
6. **A dispute is settled by matching the two sides** by request ID and hash: a pair the OIS’s row confirms is settled; a request with no row never arrived; a row with no pair was answered but not kept.

## Worked example

This example is informative. It uses the cast of [section 0](00-introduction.md#the-example-used-throughout). On 9 November, Authority A reviews what Client V was shown between 13:55 and 14:05 UTC on 2 November, around the query of 14:00.

| Step | What happens |
| --- | --- |
| 1 | Authority A asks Client V’s operator and OIS X’s operator, out of band, for the evidence from 13:55 to 14:05 on 2 November under credential C1. |
| 2 | Client V’s operator exports its 60 requests, one poll every 10 s, and 59 answers. They include the query of 14:00 and its answer, which names the lists OIS X relied on: Authority A’s statement 7, its data-client list 12, its revocation list 31, and Entity E’s revocation list 4. |
| 3 | OIS X’s operator exports its 59 light rows for C1, and its check-in with the receipt Client V gave it. |
| 4 | Authority A takes its own statement 7 and lists 12 and 31 from its archive, asks Entity E for its list 4, fetches the CRLs of 2 November, and verifies every pair as it stood. All hold. |
| 5 | 59 pairs match OIS X’s rows by request ID and hash. The 60th request, of 14:02:10, has no answer and no row: Client V logged it as a failed poll, so it never reached OIS X. One failure is below the three that make an OIS count as down, so nothing showed on the picture. |

Neither side had to be trusted. Every claim about content rests on a signature, and the logs say only what arrived.

## Requirements

### What each side keeps

| Who | Keeps | Proves |
| --- | --- | --- |
| Data client | Every signed request and answer, with its checks, receive time, the lists relied on and the cycle ID; every check-in whose signature validated, with the receipt or signed error it gave; every fault report it sends or receives | What it asked and what the OIS answered, each signed by its author; which endpoints and operators each OIS gave it |
| OIS | A light row per authenticated request; every check-in it sent, in full, with the client’s receipt or error; the fault reports it sent and received | That a request arrived and how it was answered, with the hash of what was sent; that it checked in, when, with what, and what the client answered |
| Issuer | Every version of each list it published, by sequence number | Which authorizations, clients and testers held at a given moment |
| CA | Every CRL it issued, as its policy says | Which certificates were revoked at a given moment |

**SB-1200** A data client SHALL keep, with each signed request it sends and each answer it receives, the result of its checks, the time it sent or received it in UTC, the lists the answer relied on, and its cycle ID.\
*Source: design 12.1; S12.1, S12.3; LG-2, SD12-1* · *Verified by: not testable by vector (storage)*

**SB-1201** The OIS SHALL log, for each request that passes gate 5, one light row: the request’s `jti` and hash; the client, and the certificate it signed with, by hash; the entity it acts for; its authorizations, by hash; the HTTP status and any code; the warnings, with the regions dropped; the area applied, by reference: its named regions by name and its polygons each by the hash of the signed object that carries it, the request or an authorization, and its index there; the hash of the signed answer or error; the flights returned per operator; and the times it received and answered it.\
*Source: design 12.3, 12.6; S12.2; LG-1, LG-6, SD12-1; decision 0066* · *Verified by: not testable by vector (a log)*

**SB-1202** The OIS SHALL store each certificate and each authorization its rows name once, and name them in its rows by hash.\
*Source: design 12.3; S12.2; LG-1* · *Verified by: not testable by vector (storage)*

**SB-1203** The OIS SHALL keep, with each check-in it sends, the time it sent it and the client’s receipt or signed error, and keep every fault report it sends or receives.\
*Source: design 12.7; S12.7; SD12-1, SD5-7, SD9-6* · *Verified by: not testable by vector (storage)*

**SB-1204** An issuer SHALL keep every version of each list it publishes, its statement included, by sequence number, for the retention period.\
*Source: design 12.9; S12.4; DI-4, SD12-1; decision 0028* · *Verified by: not testable by vector (storage)*

**SB-1205** A participant SHALL take every log time in UTC, from its synchronised clock, when a message is sent or received.\
*Source: design 12.11; S12.3, S12.8; LG-8* · *Verified by: not testable by vector (a log)*

**SB-1206** A participant SHALL keep the records of this section for the longest period that the rule of any state concerned sets, and at least 90 days (P-45) in trials.\
*Source: design 12.12; SD12-1, LG-3; decision 0013, 0063* · *Verified by: not testable by vector (storage)*

**SB-1207** A data client SHALL keep every check-in whose signature validated, accepted or refused, with the receipt or signed error it gave.\
*Source: design 12.2; SD12-1* · *Verified by: not testable by vector (storage)*

**SB-1208** A data client SHALL use the data inside the evidence it keeps beyond that data’s retention (SB-0308) for audit only.\
*Source: design 12.12, 12.13; LG-3; decision 0013* · *Verified by: not testable by vector (the use of stored data)*

**SB-1209** A data client SHALL keep every fault report it sends or receives, with the receipt or refusal that answers it, as the OIS does (SB-1203).\
*Source: design 12.7; SD12-1, SD9-6* · *Verified by: not testable by vector (storage)*

A data client also keeps every check-in it accepts and the receipt it sends (SB-0572). An OIS counts its refusals before authentication per network address and reason, rather than logging each one, and logs and alerts locally on repeated failed authentication (SB-0922), reaching the participant concerned through the security contacts the lists give. It logs identification queries as it logs area queries (SB-0734), and keeps no full answers in V0: the client holds them signed, and the OIS’s row proves that an answer went out, with its hash. A CA keeps its CRLs as its policy says; evidence from a time whose list version its issuer did not keep can be checked only for its signature. A credential’s `retention` governs the data, not this evidence, and an OIS that leaves the scheme keeps its records for the period (SB-0586).

### Getting evidence

**SB-1220** A participant SHALL hand a state, on its request out of band, the evidence of this section that the state’s own credentials cover, for a time window, a region, a request ID or a cycle ID.\
*Source: design 12.15, 12.17, 12.18; S12.5, S12.6, S12.7; SD12-2, LG-4, LG-5* · *Verified by: not testable by vector (outside the protocol)*

**SB-1221** A participant SHALL export evidence as JSON Lines, each line valid against [the export-record schema](schemas/audit/export-record.json): first an export record, naming the exporter, the credentials the export covers, by hash, and its time window; then a message record for each signed object kept, holding its compact JWS as it was sent or received, its time, the result of its checks, and the lists relied on and the cycle ID when it has them; and, from the OIS, a row record for each light row.\
*Source: design 12.16; S12.6, S12.7; SD12-2, LG-5* · *Verified by: not testable by vector (an export file)*

**SB-1222** A participant SHALL export to a state only the requests made under that state’s credentials, with their answers, and the check-ins, receipts and fault reports exchanged with the data clients that state lists, naming in the export record the credentials it covers.\
*Source: design 12.19, 12.18; S12.7; SD12-5, LG-4, LG-6; decision 0015, 0042* · *Verified by: not testable by vector (an export file)*

**SB-1223** An issuer SHALL hand any version of a list it kept to a state that asks for it for an audit, by its sequence number.\
*Source: design 12.9; S12.4; DI-4, SD12-1* · *Verified by: not testable by vector (outside the protocol)*

A state sees only the requests made under its own credentials, and an OIS’s operator its own log; identification queries stay with the OIS’s operator and the issuing state (SB-0734). A request carrying several states’ credentials is one signed object, so it is exported whole to each of those states: a state that credentials a multi-state entity accepts that its audit shows the other states’ credentials and flights in those requests. Evidence refused or late is a matter for the participation agreement.

### Checking evidence and settling a dispute

No conformance class covers an auditor, so this is the procedure an audit follows rather than a requirement. An auditor verifies evidence offline, as it stood when received: each signature, and its path to the anchors of the signer’s state; each certificate’s status by the CRL in force at the receiver’s logged receive time, never by the signer’s `iat`, which the signer wrote itself; each answer’s binding to its request, by hash; and the lists relied on, fetched from the issuers’ archives by sequence number. A message received after the invalidity date of its signer’s CRL entry is flagged, not discarded ([section 10](10-rotation-and-revocation.md)).

A dispute between a client and an OIS is settled by matching their records by request ID and hash. A pair that the OIS’s row confirms is settled; a request with no row never arrived; a row with no pair was answered but not kept, and its hash confirms a copy if one turns up. Logs say only what arrived; content rests on signatures.

## Messages

This section adds no message. The export format is [the export-record schema](schemas/audit/export-record.json): one JSON object per line, an `export` record first, then records of kind `message` or `row`. A message record carries a signed object of sections 5 to 9 unchanged, so its signature still verifies.

## Errors

This section adds no code.

## Rationale

- **Evidence on both sides, light where it can be.** The client holds the signed content and the OIS can confirm it by hash, so the OIS keeps light rows; check-ins go the other way, so both keep them in full (LG-1, SD12-1).
- **Counting, not logging, before authentication.** A flood cannot bloat the log (LG-1).
- **One format for both sides.** One tool reads either side’s export, and a message record keeps the signed object exactly as it was, so the export proves what the object proves (SD12-2).
- **Old evidence checked as it stood.** A signer’s `iat` is whatever the signer wrote, so a certificate’s status is judged at the receiver’s logged time, with the CRLs and list versions in force then; that needs the issuers’ archives. The same receiver-side times let a receiver keep what it held before an invalidity date (SD12-3).
- **Evidence kept for the longest period.** Retention is mostly for accident investigation, so the minimum on evidence is what matters, and the longest rule of the states concerned serves them all; the maximum on working data (SB-0308) is secondary, and a client whose own law is stricter may delete working data sooner (decision 0063).
- **No full answers at the OIS in V0.** It would multiply storage for little gain, since the client keeps them signed (SD12-6).
- **Signatures settle content, logs settle arrival.** The client cannot forge an answer and the OIS cannot forge a request, so matching by request ID and hash settles a dispute without trusting either side (SD12-4).
- **Each state sees its own.** Identification queries show who asked to identify whom, so their records stay with the OIS’s operator and the issuing state (LG-6, SD12-5).
- **An identification through a cooperative zone.** The audit record of an identification of a flight in a neighbour’s region, or in a region its own state capped, made through its cooperative zone, follows the credential it was made under (SB-1220, SB-1222 are unchanged; decision 0056).

## Design rules kept informative

| Design rule | Why |
| --- | --- |
| 12.4, 12.5 | SB-0922 states them; the security contacts of 12.5 are noted under “What each side keeps” |
| 12.8 | What V0 leaves out, full answers at the OIS (decision 0019) |
| 12.10 | A consequence of SB-1204, noted under “What each side keeps” |
| 12.13 | Each state’s decision; SB-0308 states how a client applies a credential’s rule |
| 12.14 | SB-0586 states it |
| 12.20, 12.21, 12.22, 12.23 | An auditor’s procedure, which no conformance class covers (decision 0029), stated under “Checking evidence and settling a dispute” |
