# 10. Rotation and revocation

*Normative. Working draft for discussion.*

## Purpose

Keys and rights change while data keeps flowing. A planned key change needs only its holder to act, since every participant is held to its name, not its key. An early withdrawal of anything an issuer issued rides in a list that receivers already fetch every hour, so, in a list published online, it lands within the hour. A stolen key is revoked by its CA, and everything it signed falls with it, except the lists and authorizations that receivers held before the compromise began. A state’s own lists cut access first, because no CA is involved; when the key lost is the state’s own, or its CA’s, the state announces the change through the channel participants already check, and they apply it at once.

Section 10 adds no message: a new key comes through enrollment ([section 2](02-identity.md)), and every withdrawal travels in a list or a CRL. A CA’s own key change or compromise, and a new trust anchor, are each state’s business and its PKI’s (SB-0209).

## The concepts

| Concept | In plain words |
| --- | --- |
| Planned key change | A holder gets a new key and a new certificate, for the same participant ID, before the old certificate expires. Only the holder acts: receivers hold it to its name, not to its key. |
| Lever | Any way to cut access: a revocation, a withdrawal, a delisting, a block, or a region taken out of a statement. Each travels in a list or a CRL that receivers already fetch every hour. |
| Withdrawal | An issuer’s early and final end to an authorization, a series or a compliance certificate, by an entry in its own revocation list. |
| Revocation | A CA’s cancellation of a certificate, published in its CRL. |
| Key compromise | A key that someone other than its holder may hold. Everything it signed falls, except what a receiver had already verified before the compromise began. |
| Invalidity date | The date, in a CRL entry, from which the key is taken to have been compromised. |

## The flow

```mermaid
sequenceDiagram
    participant H as Holder
    participant CA as CA
    participant I as Issuer
    participant LH as List host
    participant R as Receivers
    Note over H,R: A planned key change
    H-)CA: New key and certificate, same participant ID, outside the protocol
    CA--)H: New certificate
    H->>R: Everything new signed with the new key, its chain in x5c
    Note over H: As an issuer, its lists signed again with a higher sequence number, its authorizations reissued in the same series
    Note over R: The new certificate checked as any other, the holder held to its name
    Note over H,R: A withdrawal
    I->>LH: New version at once, higher sequence number
    LH-->>R: Fetched within the hour, checked, swapped in
    Note over R: Cached checks dropped, what it holds checked again
    H->>R: The next message relying on the withdrawn item
    R-->>H: Refused with the code of section 9
    Note over H,R: A compromise
    Note over H: Key exposed, stop using it at once
    H-)CA: Revoke for key compromise, from the start of the compromise
    CA-->>R: CRL at the next fetch
    Note over R: All the key signed falls, except the lists and authorizations it held before the invalidity date
    H-)CA: New key and certificate, same participant ID
    H->>R: Lists signed again, authorizations reissued, new check-ins
```

*Figure: Rotation, withdrawal and compromise, flow SD-10. In a planned change only the holder acts; in a withdrawal and a compromise an issuer publishes, and receivers learn within the hour.*

```mermaid
flowchart TB
    S[A signing certificate, or a CA certificate above it, appears on a CRL]
    Q2{What did it sign}
    Q3{Does the CRL entry give an invalidity date}
    Q4{Was it fetched or first verified before that date}
    Q5{Is the reason superseded or cessation of operation}
    Q6{Was it fetched or first verified before the revocation time}
    R1[Refused]
    R2[Refused, until its issuer signs it again]
    K[Kept until it expires, or until a copy signed again arrives]
    S --> Q2
    Q2 -->|a message, a check-in, or anything the receiver had not yet verified| R1
    Q2 -->|a list copy the receiver fetched, or an authorization it had verified and recorded| Q3
    Q3 -->|yes| Q4
    Q3 -->|no| Q5
    Q4 -->|yes| K
    Q4 -->|no| R1
    Q5 -->|yes| Q6
    Q5 -->|no, or no reason given| R2
    Q6 -->|yes| K
    Q6 -->|no| R1
```

*Figure: What a receiver keeps once a signing certificate is revoked. A thief can backdate a signature, but not the receiver’s own record of when it fetched or verified something.*

## Walk-through

1. **A planned key change.** Before its certificate expires, the holder gets a new key and a certificate for the same participant ID, and signs everything new with the new key. Receivers check the new certificate as any other and change nothing else. An issuer also signs its lists again, each with a higher sequence number than the copy receivers hold, and reissues the authorizations it still wants, in the same series, before letting the old certificate go.
2. **A withdrawal.** An issuer withdraws by its own process and publishes the new version of its list at once. Each receiver fetches it within the hour, drops the cached checks it affects, checks again what it holds, and refuses the next message that relies on the withdrawn item.
3. **A compromise.** The holder stops using the exposed key and asks its CA to revoke it, saying when the compromise began. A state’s own levers, which need no CA, cut access first. Once the CRL arrives, every receiver refuses everything signed with the key, except the lists and authorizations it held before the invalidity date, check-ins not among them (SB-0584).
4. **A hijacked check-in.** A thief with an OIS’s key may check in naming its own endpoints. The client alerts and reports the change to the OIS’s previous address, so the real OIS learns of it within seconds; revocation undoes it.
5. **Recovery.** The holder recovers under the same participant ID, with a new key: it signs again what it still stands behind, its lists with a higher sequence number, and an OIS checks in again with every client. Receivers keep what they accepted from the stolen key in their logs, for audit.

## Worked example

This example is informative. It uses the cast of [section 0](00-introduction.md#the-example-used-throughout), later on 2 November 2026.

**A stolen key.** A thief who holds OIS X’s key draws Client V’s polling to a server of its own for ten minutes, under an alert from the first second. The trial’s mock CA revokes at once.

| Time (UTC) | What happens |
| --- | --- |
| 15:00 | A thief copies OIS X’s signing key from a badly secured server. |
| 15:10 | The thief checks in with Client V as OIS X, and names an endpoint of its own. The check-in verifies, so Client V starts polling it. Client V also raises an alert, and sends an `endpoints-changed` fault report to OIS X’s previous address. |
| 15:11 | OIS X’s team reads the report. OIS X sent no such check-in, so its key is out. It stops using the key, and asks its CA to revoke the certificate for key compromise, from 15:00. |
| 15:20 | The mock CA publishes its CRL. OIS X, with a new key and a new certificate under the same participant ID, checks in again with its real endpoints, and warns Client V’s security contact. |
| 15:21 | Client V’s team fetches the CRL at once. Client V refuses everything signed with the old certificate: the thief’s check-in falls, and polling stays on OIS X’s real endpoints. |

Without the warning, Client V’s hourly fetch would have closed the gap by 16:20 at the latest. Its log keeps every answer signed with the old key since 15:00, for an audit.

**A planned change, for comparison.** Authority A moves to a new certificate on 3 November. Credential C1, which it signed with the old key on 30 October, stays good until 6 November. Authority A signs its statement and its lists again with the new key, each with a higher sequence number, and its reissue of C1 on 4 November is signed with the new key, in the same series. Delegation D1 names C1’s series, so it carries on untouched, and Entity E has nothing to do. Authority A then lets the old certificate run to its expiry.

**What a revoked key takes with it.** Had Authority A’s key been revoked instead, what an OIS keeps of credential C1 depends on the CRL entry and on when the OIS first verified C1.

| The CRL entry | The OIS first verified C1 | Outcome | Vector |
| --- | --- | --- | --- |
| Key compromise, with an invalidity date of 08:00 | At 07:00 | C1 still counts | TV-PKI-017 |
| Key compromise, with an invalidity date of 08:00 | At 09:00 | C1 is `revoked`, and D1 has `no-valid-parent` | TV-PKI-018 |
| Key compromise, with no invalidity date | At 07:00 | C1 is `revoked`, whatever the record says | TV-PKI-020 |
| Superseded, with no invalidity date, revoked at 11:00 | At 07:00 | C1 still counts | TV-PKI-032 |
| Superseded, with no invalidity date, revoked at 11:00 | At 12:00 | C1 is `revoked`, and D1 has `no-valid-parent` | TV-PKI-033 |
| Neither a reason nor an invalidity date | At 07:00 | C1 is `revoked`, whatever the record says | TV-PKI-034 |

## Requirements

### A planned key change

**SB-1000** A participant SHALL obtain, before its current certificate expires, a new key pair and a certificate carrying the same participant ID (SB-0272).\
*Source: design 10.1; S10.1; SD2-2, SD10-1* · *Verified by: not testable by vector (enrollment)*

**SB-1001** A participant SHALL sign everything new with its new key once it holds the new certificate, so that every message carries the new chain in `x5c`.\
*Source: design 10.3; S10.2; LF-1, SD10-1* · *Verified by: not testable by vector (a property of the holder)*

**SB-1002** An issuer SHALL, when it changes keys, sign each of its lists again with the new key and a higher sequence number than the copy receivers hold, since a new copy is used only when its sequence number is higher (SB-0525).\
*Source: design 10.4; S10.2; LF-2, SD10-1; decision 0050* · *Verified by: not testable by vector (an issuer’s duty)*

**SB-1003** An issuer SHALL reissue with its new key, in the same series with a new `jti`, each authorization it wants to stand after its old certificate is gone.\
*Source: design 10.4, 10.5; S10.2; LF-2, AU-16, SD10-1* · *Verified by: not testable by vector (an issuer’s duty)*

**SB-1004** A participant SHOULD retire its old key only once nothing it signed with it is still needed, letting the certificate expire, or only then asking its CA to revoke it.\
*Source: design 10.7; S10.4; LF-1, SD10-1, SD10-2* · *Verified by: not testable by vector (key management)*

**SB-1005** An issuer SHALL, before it asks its CA to revoke a certificate it has replaced and whose key was not compromised, have signed its lists again (SB-1002) and reissued the authorizations it keeps (SB-1003).\
*Source: design 10.7, 10.4; decision 0058* · *Verified by: not testable by vector (an operating procedure)*

A receiver checks the new certificate as any other and caches the result by its hash (SB-0250); it changes nothing else, since lists, check-ins and authorizations name the holder by participant ID (SB-0249). If the old certificate expires before the new one is in use, receivers refuse the holder’s messages until it is (SB-0241). An authorization signed with the old key stays valid until its own expiry unless that certificate is revoked (SB-0336), and never outlives it (SB-0347); a list copy left on the old key stops counting when the certificate expires, until its issuer signs it again with a higher sequence number (SB-0532). Revoking the old certificate early would void everything still signed with it: at every receiver that had not yet verified it, and at every receiver when its CRL entry gives neither the reason superseded nor cessation of operation (SB-1022, SB-1023). Hence re-signing first and revoking last (SB-1005).

A CA’s planned key change normally keeps its name, with rollover certificates linking its old and new keys, so no list changes, since lists name a CA by its subject name (SB-0504, SB-0247). A CA renamed or replaced is its state’s business: the state gives notice of its new CA names (SB-0209), and every state whose lists name the old one, its own or another that lists the same clients, republishes them.

### A withdrawal

Each lever rides in a signed list, or a CRL, that receivers already fetch; only the CA’s waits on the CA’s own timing. Only an entry in a revocation list is a withdrawal in the glossary’s sense, final (SB-1014); a delisting, a block and a narrowing of a statement are levers that a state can undo.

| Lever | Pulled by | Travels in | Acted on by | The sender then gets |
| --- | --- | --- | --- | --- |
| Revoke a certificate | Its CA | Its CRL | Every OIS and data client | `unauthenticated`, unsigned; everything the certificate signed is refused, except what SB-1022 keeps (SB-0265) |
| Withdraw a credential or a series | Its state authority | Its revocation list | Every OIS | A `credential-rejected` warning, or `credential-invalid` when no chain is left |
| Withdraw a delegation or a series | Its entity | Its revocation list | Every OIS | As for a credential |
| Withdraw a compliance certificate | Its tester | Its revocation list | The data clients a state requiring or flagging compliance lists | That state’s credentials no longer carried to the OIS, or its data marked under `warn`; `ois-not-authorized` once no list naming the client allows the OIS |
| Delist a client | Its state authority | Its data-client list | Every OIS | `client-not-listed` for that state’s credentials; once no list names the client, `unauthenticated` at gate 3, and its OISs check out |
| Delist an entity | Its state authority | Its data-client list | Every OIS | `no-revocation-list` for the entity’s delegations under that state’s credentials; the clients its client list names lose that listing |
| Take a client off an entity’s client list | Its entity | Its client list | Every OIS | `client-not-listed` for chains through that entity, unless the state’s own list names the client; once no list names the client, `unauthenticated` at gate 3, and its OISs check out |
| Block an OIS | Its state authority | The `ois_policy` of its data-client list | The clients it lists, for its credentials | That state’s credentials no longer carried to the OIS; `ois-blocked`, in any mode, when every list naming the client blocks it |
| Take a region out of a statement, or cap it | Its state authority | Its statement | Every OIS and data client | A `region-dropped` warning, sub-reason `capped`; `area-outside-scope` when nothing asked for is left; `not-available` for an ID it covered |
| Stop serving a state | An OIS | Its own configuration | That OIS | `issuer-not-trusted` for that state’s credentials; clients that no list of a state it still serves names get `unauthenticated` at gate 3, and the OIS checks out from them (SB-0577) |

Delisting and blocking act on a name, so against a stolen key they also stop the real holder until the state lifts them; a revocation acts on one certificate or one authorization. There is no list signer to drop an authority for every state.

**SB-1010** An issuer SHALL publish each withdrawal, delisting, block, and each narrowing of its statement, at once, without waiting for its next update, as a new version with a higher sequence number.\
*Source: design 10.10, 10.11; S10.5, S10.6; DI-4, SD5-3, DI-8, SD2-1, SD3-6; decision 0028* · *Verified by: not testable by vector (a publication)*

**SB-1011** A receiver SHALL, when a new list or CRL arrives, drop the cached checks it affects and check again what it holds: the OIS, its cached chain results; a data client, its check-ins and compliance certificates.\
*Source: design 10.13; S10.7; TM-5, CK-13, SD5-3* · *Verified by: not testable by vector (behaviour over time)*

**SB-1012** A receiver SHALL refuse the next message that relies on a withdrawn item with the code section 9 gives it: `unauthenticated` for a revoked certificate, or a client that no list names any more; `credential-invalid` for an authorization, or for a client that one state delists while other lists name it, or a `credential-rejected` warning while another chain stands; `ois-not-authorized` or `ois-blocked` for an OIS that no list naming the client allows any more; and for a region taken out of a statement, a `region-dropped` warning, or `area-outside-scope` when nothing asked for is left.\
*Source: design 10.16; S10.8; SD9-3; decision 0042* · *Verified by: TV-AQ-017, TV-AQ-038*

**SB-1016** A data client SHALL stop polling an OIS whose check-in has ended other than by its check-out, whether a revocation, a block, a withdrawn compliance certificate or a lapsed lease ended it, and show “no data from OIS X since T” for its operators.\
*Source: design 10.17, 10.33; S10.8, S10.11; SD8-2, SD10-4* · *Verified by: not testable by vector (display)*

**SB-1013** An issuer SHALL keep each entry of its revocation list until what it names has expired.\
*Source: design 10.19; SD10-6* · *Verified by: not testable by vector (a publication over time)*

**SB-1014** An issuer SHALL NOT take back a withdrawal, nor reuse a withdrawn series: to restore access, it issues anew, a new credential in the same series, or a new series that the entity delegates again.\
*Source: design 10.19; SD10-6* · *Verified by: not testable by vector (an issuer’s duty)*

**SB-1015** A receiver SHALL count a certificate that its CA has put on hold, where the CA’s policy allows holds, as revoked while its CRL lists it.\
*Source: design 10.20; SD10-6* · *Verified by: TV-LIST-020, TV-PKI-008*

A lever pulled at once in a list published online lands at every receiver within one hour (P-42), through the hourly fetch (SB-0511, SB-0512); a list published offline lands when its receivers load it (SB-0514, SB-0518); any participant may fetch sooner, on a tip (SB-0515), and none looks anything up while a request waits (SB-0261). A receiver that cannot get a new copy keeps its last good one until that copy’s own expiry, alerts, and then refuses what it covers (SB-0529 to SB-0531); for a CRL, it refuses the CA’s certificates once the CRL is 24 h past its next update (SB-0263). A state that wants a pause blocks or delists, which it can undo.

### A key compromise

**SB-1020** A participant SHALL, once it learns that its key is exposed, stop using it at once, and ask its CA to revoke the certificate for key compromise, stating when it believes the compromise began.\
*Source: design 10.21; S10.9; SD10-3, SD10-4, SD10-7* · *Verified by: not testable by vector (an operating procedure)*

**SB-1021** An issuer SHOULD, when it learns that a participant’s key is compromised, cut that participant’s access at once with its own lists, by delisting, blocking or withdrawing, without waiting for the CA; it lifts a delisting or a block once the participant has a new key, and after a withdrawal issues anew (SB-1014).\
*Source: design 10.23, 10.19; S10.9; SD10-3, LF-3; decision 0028* · *Verified by: not testable by vector (an issuer’s choice)*

**SB-1022** A receiver SHALL keep the list copies it fetched, and the authorizations it first verified, by its record of SB-1025, before the invalidity date of a revoked certificate’s CRL entry, whatever its reason, or, when the entry gives no invalidity date and its reason is superseded or cessation of operation (RFC 5280, sections 5.3.1 and 5.3.2), before its revocation time, the revoked certificate being the signer’s or a CA’s on its path, and each one that is revoked being read by its own entry, until the list’s or the authorization’s own expiry or its signer’s certificate’s (SB-0532), or until copies signed again, with a higher sequence number, arrive.\
*Source: design 10.25; S10.11; SD10-2, CK-13, LF-6; decision 0050, 0055, 0058, 0065* · *Verified by: TV-LIST-017, TV-LIST-018, TV-LIST-049, TV-LIST-050, TV-LIST-051, TV-LIST-053, TV-LIST-054, TV-LIST-057, TV-LIST-058, TV-LIST-060, TV-PKI-017, TV-PKI-018, TV-PKI-019, TV-PKI-021, TV-PKI-032, TV-PKI-033, TV-PKI-035, TV-PKI-043*

**SB-1025** The OIS SHALL record, for each authorization whose signature and whose signer’s certificate it verifies with success, whatever becomes of its other checks and of its chain, the time on its own clock at which it first did so, under the SHA-256 of the authorization, apart from the results it may cache (SB-0654), and keep that record across restarts until the authorization expires.\
*Source: design 10.25, 10.27; S10.11; SD10-2, CK-13; decision 0058, 0065, 0066* · *Verified by: TV-PKI-040, TV-PKI-041, TV-PKI-042, TV-PKI-043, TV-PKI-044, TV-PKI-046*

**SB-1024** A participant SHALL apply at once, once it has checked it as SB-0201 asks, a change that a state announces after a compromise to what the participant configures for that state: its authorities, their statements’ addresses, its trust anchors or its CA names.\
*Source: design 10.23, 10.9; S10.9; SD10-3, PK-11, PK-16; decision 0028, 0036* · *Verified by: not testable by vector (configuration)*

**SB-1023** A receiver SHALL, when a revoked certificate’s CRL entry carries no invalidity date and gives no reason, or a reason other than superseded or cessation of operation, such as key compromise or CA compromise, refuse everything signed with it, or under it when it is a CA’s, the copies and authorizations it held included, until their issuer publishes copies signed again with a higher sequence number.\
*Source: design 10.26; S10.11; SD10-2, SD5-3, SD5-4; decision 0058, 0065* · *Verified by: TV-LIST-019, TV-LIST-052, TV-LIST-059, TV-PKI-020, TV-PKI-023, TV-PKI-034, TV-PKI-045*

When the key lost is a state authority’s own, its lists cannot cut anything until it has a new key, and when it is a CA’s, the CA’s own CRL is in question. The state then announces the change to what participants configure for it, through the authenticated channel they check it against, with no notice period (SB-0209): it drops the authority, or the CA, and the participants apply it at once (SB-1024), so that the statement and credentials signed with the lost key count for nothing before any CRL arrives.

At its next CRL fetch, a receiver refuses everything signed with a revoked certificate, whatever date it claims (SB-0265): a thief can backdate a signature, but not a receiver’s own fetch and verification times. The CA records the compromise time as the CRL entry’s invalidity date (RFC 5280); Doc 10169 gives it up to 18 h for an emergency CRL after a key-compromise report, and up to 24 h to publish a revocation routinely (P-43, P-44), which the protocol cannot shorten, so a state’s own levers come first. A trial’s mock CA revokes at once. A holder that cannot bound the compromise leaves the date out. Caches and fetch times persist across restarts (SB-0251, SB-0534, SB-0655), and so does each OIS’s record of when it first verified an authorization, which it keeps whether or not it caches results, so that every OIS keeps the same authorizations after a revocation (SB-1025), and the state authorities’ keys, which stop the most when lost, are best kept in hardware (SB-0212). V0 uses no trusted timestamps.

The protocol does not tell a state when another state’s CA revokes a participant its lists name, so a state watches the CRLs of the CAs its lists name.

### A hijacked check-in

**SB-1030** The OIS SHALL, on an `endpoints-changed` report, check whether it sent the check-in the report names, ignore the report if it did, and treat its key as exposed (SB-1020) if it did not.\
*Source: design 10.32, 10.21; SD10-4* · *Verified by: not testable by vector (an operating procedure)*

A client raises the alert and sends the report when a check-in names an endpoint it has not seen from that OIS (SB-0580), and stays quiet when a renewal only drops an endpoint or brings back one it has seen (SB-0581). Once the certificate is revoked, every check-in signed with it falls, and the client shows “no data from OIS X since T” for its operators until the real OIS checks in again under its new key (SB-0584).

### Recovery and evidence

**SB-1035** A participant SHALL recover from a compromise under the same participant ID: a new key and certificate; as an issuer, its lists published again with a higher sequence number and the authorizations it keeps reissued; and as an OIS, a new check-in with every client.\
*Source: design 10.34; S10.12; SD10-2* · *Verified by: not testable by vector (an operating procedure)*

**SB-1036** A participant SHOULD warn its partners of a compromise through the security contacts of their list entries and check-ins, outside the protocol.\
*Source: design 10.35; S10.12; SD10-4* · *Verified by: not testable by vector (outside the protocol)*

**SB-1037** A receiver SHALL keep in its log, as received, the messages it accepted from a key before that key’s revocation reached it.\
*Source: design 10.36; SD10-7, LG-2, SD12-3* · *Verified by: not testable by vector (a log)*

Until the holder recovers, what the stolen key signed stays refused. Nothing is taken back after the fact in V0: an audit uses the CRL entry’s invalidity date to list what was received from the key after that time ([section 12](12-audit.md)).

## Messages

Section 10 adds no message: certificates and CRLs keep their X.509 forms, and every withdrawal travels in a list of [section 5](05-lists-and-check-in.md). The `endpoints-changed` fault report is [section 9](09-errors.md)’s.

## Errors

Section 10 adds no code. The refusals that follow a withdrawal are those of section 9, as SB-1012 maps them.

## Rationale

- **Names, not keys.** A data client and an OIS are held to their names, and every message carries its own chain, so a planned key change needs only the holder to act. Naming a CA by its key would make every state republish on the day its CA changes keys; its subject name is what path validation already matches (SD10-1, SD10-5).
- **Re-sign first, revoke last.** A signature carries no trusted date, so revoking an issuer’s certificate voids everything it signed that a receiver had not yet verified, whatever the reason. A receiver that never saw an authorization before the revocation still refuses it, so the issuer re-signs and reissues before asking for the revocation (SB-1005; SD10-1, SD10-2; decision 0058).
- **Every OIS remembers when it first saw an authorization.** An authorization that an OIS verified before a key was stolen cannot be the thief’s work, and only the OIS’s own record of that time can be trusted, since a thief can backdate what it signs. Were the record optional, one OIS would keep a state’s credentials after a revocation and another would refuse them, for a reason no one at the client could see; required, the rule holds at every OIS and can be tested (decision 0065, point 8).
- **The reason of a revocation.** Design 10.26 was written for a compromise whose start the holder cannot date. A replaced key was never stolen: what receivers held before it was revoked can be trusted, and one revoked key must not black out a state. Whether CAs write a reason at all, and which one for a planned key change, waits on the PKI people (the working group’s open items, PKI questions 1 to 4); with no reason, the rule falls back to SB-1023 (decision 0058).
- **A revoked CA is read the same way.** A CA certificate above the signer is read by its own entry: a CA closed or replaced in a planned change was not compromised either, and without this one late re-signing would take away every list signed under it (decision 0065, point 2).
- **Limit the blast radius.** A thief can backdate, so everything a revoked key signed falls, whatever date it claims; but a receiver’s own fetch and verification times are not the thief’s to fake, so the lists and authorizations it held before the invalidity date stay. One revoked key must not black out a state (SD10-2).
- **Within the hour.** Receivers pull every list hourly and an issuer publishes a withdrawal at once. A CA may take up to 18 h after a key-compromise report, which the protocol cannot shorten, so a state’s levers come first (SD10-3, LF-3).
- **A hijacked check-in is caught at once and undone by revocation.** The `endpoints-changed` report reaches the real OIS within seconds, at the address the client already knew. Confirming a change through an old endpoint was declined, since it would block replacing a dead one; a backup key per OIS is a V1 option (SD10-4).
- **Withdrawals are final.** A state that wants a pause has levers it can undo, blocking and delisting, so an issuer never takes an entry back (SD10-6).

## Design rules kept informative

| Design rule | Why |
| --- | --- |
| 10.2 | A consequence of SB-0241: a note under “A planned key change” |
| 10.6 | SB-0249 and SB-0250 state it |
| 10.8, 10.9 | How lists name CAs, which SB-0247 and SB-0504 state, and a CA’s own key change, its state’s business since decision 0036 |
| 10.12 | Section 2 states CRLs (P-07) |
| 10.14, 10.15, 10.18 | Consequences of sections 2 and 5, noted under “A withdrawal” |
| 10.22 | CA practice under Doc 10169 (P-43, P-44), noted under “A key compromise” |
| 10.24 | SB-0265 states it |
| 10.27 | SB-0251, SB-0534 and SB-0655 state it |
| 10.28 | SB-0212 states it, for the state authorities, decision 0028 having removed the list signer |
| 10.29 | What V0 leaves out, trusted timestamps |
| 10.30 | A trial setting, not a protocol requirement |
| 10.31 | SB-0580 states it |
