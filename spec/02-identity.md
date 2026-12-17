# 2. Identity

*Normative. Working draft for discussion.*

## Purpose

Every participant signs its messages with a certificate issued under a certificate policy derived from ICAO Doc 10169, the Aviation Common Certificate Policy (ACCP) of the International Civil Aviation Organization (ICAO). This section says which certificate authorities (CAs) a participant trusts, state by state, what a signing certificate holds, the check every receiver runs on every signed message, and how revocation reaches receivers without any lookup while a message waits. Identity grants nothing: who may see which airspace comes from the authorization chain ([section 3](03-authorization.md)).

## The concepts

| Concept | In plain words |
| --- | --- |
| Trust anchor | A state’s root certificate, which a participant sets by hand and checks out of band. Every certificate the participant accepts leads back to one of its anchors. |
| Certificate authority (CA) | The body that issues certificates under a state’s anchor, and publishes the list of those it has revoked. |
| Signing certificate | What a participant signs with. It carries one participant ID, serves message signing only, and gives the address of its CA’s revocation list. |
| Chain, or path | The signer’s certificate, then each CA certificate above it, up to a trust anchor. The chain travels in every signed object. |
| Certificate revocation list (CRL) | A CA’s signed list of the certificates it has revoked. Every participant fetches it every hour, and never while a message waits. |
| Assurance level | How well a certificate’s key is protected, in the terms of Doc 10169. A state may set a minimum; the protocol sets none. |
| The certificate check | What every receiver checks of the signer of every signed object: a path to an anchor, dates, revocation, usage, level and name. |
| Bound to its state | A participant’s certificate counts only under the anchors of the state that its participant ID names. |

## The flows

```mermaid
flowchart LR
    R[Trust anchor: the root of State A, set by hand at every participant that deals with State A]
    CA[Issuing CA of State A: issues certificates and publishes its CRL every day or sooner]
    L[Signing certificate of Client V: one participant ID, message signing only]
    M[A message that Client V signs, with its certificate and that of the CA in its header]
    R -->|certifies| CA -->|certifies| L -->|signs| M
```

*Figure: The path a receiver follows, from a message back to an anchor it set by hand. The two flows below show how the anchors and the CRLs get there, and how a participant gets its certificate.*

```mermaid
sequenceDiagram
    participant CA as CA
    participant ST as State, or the trial group
    participant S as Sender
    participant R as Receiver
    CA-)ST: Certifies under the policy of its state, outside the protocol
    Note over ST: Publishes its anchors, CA names, authorities and statement addresses
    ST-)S: Trust anchors and CA names, set by hand, checked out of band
    ST-)R: Trust anchors and CA names, set by hand, checked out of band
    loop Every hour, at its own offset
        CA->>S: CRL, from the address in its certificates
        CA->>R: CRL, from the address in its certificates
    end
    Note over S,R: Last good CRL kept, a CA refused once its CRL is 24 h past next-update, or if none was ever fetched
    S->>R: Signed message, sender chain in x5c
    Note over R: Certificate check, path to an anchor, dates, algorithm, CRL, usage, level
    Note over R: Name check, one participant ID equal to the issuer, a CA its list or configuration names
    alt Either check fails
        R-->>S: Refusal, unsigned
    else Both pass
        Note over R: Result cached by certificate hash, the message goes on to its flow
    end
```

*Figure: Trust bootstrap, flow SD-1. Each state’s trust anchors and CA names are set once, by hand, and checked out of band; the CRLs are fetched every hour; every signed message is checked against both.*

```mermaid
sequenceDiagram
    participant P as Participant
    participant SA as State authority
    participant CA as CA
    participant H as List host
    P-)SA: Asks to join, outside the protocol
    SA--)P: Participant ID, such as urn:sb:test:client-v
    Note over P: Generates its key pair and a CSR naming its ID, the key never leaves it
    P-)CA: CSR, a sponsor vouches, outside the protocol
    CA--)P: Certificate to the profile, outside the protocol
    Note over P: Checks its certificate as receivers will
    alt Data client
        SA->>H: Adds it to its data-client list, each authorizing state alike
    else Authority
        SA->>H: Publishes its authority statement, signed
    else Entity that delegates
        P->>H: Publishes its own revocation list, empty
        SA->>H: Adds that address to its data-client list
    else Tester
        SA->>H: Names it in its authority statement
    else OIS or operator
        Note over P: On no list
    end
    H-->>P: Changed lists reach every participant at the next hourly fetch
```

*Figure: Enrollment, flow SD-2. Asking, requesting the certificate and issuing it are outside the protocol; the protocol starts when the participant checks its new certificate the way every receiver will.*

## Walk-through

1. **Each participant sets by hand the trust anchors of the states it deals with**, including each state whose participants appear in the lists it uses and each state that issued the ID of an OIS or a tester it deals with. In production, each state’s roots; in a trial, the mock root the trial group agreed. Each is checked as Doc 10169 §6.1.4 asks, against the state’s own authenticated publication.
2. **With them, it configures each state’s code, its authorities, their statements’ addresses and the CAs that certify them.** A state authority’s statement, lists and credentials count only when signed under that state’s anchors and CAs. The protocol keeps no CA list of its own; a state that wants fewer CAs narrows them in its own lists.
3. **A participant joins through the state that onboards it**, which gives it its participant ID under its own code, a vendor from a state that takes no part included. It generates its key pair, and a CA issues its certificate to the State Bridge profile: one participant ID, message signing only, the address of the CA’s CRL.
4. **It checks its new certificate as every receiver will**, then it is listed by role: a data client on the data-client list of each state that authorizes it, or on the client list of an entity that delegates to it; a tester in the authority statement of each state that recognizes it. Every participant’s certificate counts only under the anchors of the state its participant ID names.
5. **Every hour, every participant fetches each trusted CA’s CRL.** It keeps the last good one when a fetch fails, and refuses a CA’s certificates once that CA’s CRL is 24 h past its next update, or when it holds none.
6. **Every signed message carries its signer’s chain.** The receiver finds a path to one of its anchors, checks every certificate on it, and checks that the signer’s one participant ID is the message’s issuer. A failure is refused, unsigned: the receiver does not yet know who is asking.

## Worked example

This example is informative. It uses the cast of [section 0](00-introduction.md#the-example-used-throughout).

**Client V’s certificate, checked by OIS X.** Client V’s query reaches OIS X at 14:00 UTC on 2 November 2026. Before it verifies the signature, OIS X runs the certificate check on the chain in the query’s header. The table under “The signing certificate” shows that certificate field by field.

| What OIS X checks | In the example |
| --- | --- |
| A path to an anchor | Client V’s certificate was issued by State A’s issuing CA, whose certificate the query carries, and that CA by the root that OIS X set by hand |
| The right state | The path ends at an anchor of the state, or here the trial, that Client V’s participant ID names |
| Dates | Client V’s certificate runs from 1 October to 30 December 2026, the 90 days of a trial, and the CA’s certificate is in date too |
| Revocation | Neither certificate is on the CRL of its issuer, and OIS X holds a CRL of each that is not past its grace |
| Usage | Message signing only, and not a CA |
| Level | State A’s data-client list sets no minimum, so any level passes |
| Name | The certificate carries one participant ID, `urn:sb:test:client-v`, which is the query’s `iss`, and its CA is one that State A’s data-client list names |

Every row passes, so the query goes on to its signature. Had one failed, OIS X would have answered with an unsigned 401 `unauthenticated` that does not say which.

**One OIS, two states.** An OIS is often the operator itself and works in many states, so it keeps one identity wherever it operates. Take OIS X, whose ID State A issued: its certificate chains to State A’s root, in State A and in State B alike. State A’s data clients accept it because they hold State A’s anchors. State B’s data clients accept it only if they have also configured State A’s anchors, by hand and checked as SB-0201 asks (SB-0205); one that has not refuses its check-in as a certificate failure. If State B does not recognize State A’s identities, OIS X takes a second ID under a state that State B does recognize, and the protocol treats that ID as a participant of its own, with its own certificate, check-ins and compliance certificate; with any one data client it checks in under one of its IDs only (SB-5503). What OIS X may see in either state’s airspace is unchanged: each state’s own authorizations decide it. How a state publishes which identities it recognizes is left to V1.

**What changes the outcome.** Each row changes one thing in Client V’s query, and names the vector that tests it.

| What changes | What OIS X does | Vector |
| --- | --- | --- |
| Client V sends its own certificate without its CA’s | Finds no path to an anchor, and refuses with an unsigned 401 `unauthenticated` | TV-PKI-001 |
| The certificate carries two participant IDs | Refuses in the same way | TV-PKI-007 |
| The CA has put the certificate on hold, and its CRL lists it | Counts it as revoked, and refuses in the same way | TV-PKI-008 |
| Client V signs with a renewed certificate: the same participant ID, a new key | Answers. No list and no configuration had to change | TV-PKI-011 |
| The last CRL that OIS X holds from State A’s CA is 23 h past its next update | Keeps using it, inside the 24 h grace, and answers | TV-PKI-016 |
| OIS X holds no CRL from State A’s CA | Refuses, as for a CRL past its grace | TV-PKI-031 |
| A client’s certificate was issued under another state’s root than the one its participant ID names | Refuses, although the CA’s name matches | TV-PKI-024 |

## Requirements

### Trust anchors

**SB-0200** A participant SHALL set by hand the trust anchors of each state it deals with: in production, the roots of that state’s PKI; in a trial, the one mock root the trial group agreed, which the assigner `test` names, or each mock state’s own root when the trial gives each one, those states’ codes then standing as assigners.\
*Source: design 2.1, 2.8, 2.14; S1.2; PK-11, PK-16, SD1-1; decision 0035, 0054, 0055* · *Verified by: not testable by vector (configuration)*

**SB-0201** A participant SHALL check each trust anchor before using it, as Doc 10169 §6.1.4 asks: received through a secure channel, or its hash compared with one its state publishes through an authenticated source other than the one that supplied it; in a trial, read out by the trial coordinator.\
*Source: design 2.2; S1.2; PK-11; decision 0035* · *Verified by: not testable by vector (configuration)*

**SB-0202** A participant SHALL NOT take a trust anchor from a published list.\
*Source: design 2.3; PK-11* · *Verified by: not testable by vector (configuration)*

**SB-0203** A participant SHALL NOT pin another participant’s key by hand.\
*Source: design 2.3, 2.37; PK-11, LF-1* · *Verified by: not testable by vector (configuration)*

**SB-0204** A participant SHALL refuse, in a production configuration, a trust anchor whose subject holds the word TEST, as test-only roots’ subjects do.\
*Source: design 2.5; PK-13, SD2-2; decision 0031* · *Verified by: not testable by vector (configuration)*

**SB-0205** A participant SHALL configure for each state it deals with, beside its trust anchors, its code, the participant IDs of its authorities, the address of each authority’s statement and the names of the CAs that certify its authorities, each checked as SB-0201 checks an anchor; the code is the state’s ISO 3166-1 alpha-2 code, which its participants’ IDs carry as their assigner, or in a trial the code the trial gives it, the assigner `test` meaning the trial’s one shared mock root.\
*Source: design 2.14, 1.30; PK-11, PK-16; decision 0028, 0036, 0044, 0054, 0055* · *Verified by: not testable by vector (configuration)*

**SB-0213** A participant SHALL set, as SB-0200, SB-0201 and SB-0205 ask, the trust anchors and the code of each state that is the assigner of a participant ID in the lists it uses, or of the ID of an OIS or a tester it deals with, an OIS whose check-in it refused for want of them included (SB-5504), whether or not it serves that state.\
*Source: design 2.1, 2.43; decision 0041, 0044, 0054, 0055* · *Verified by: not testable by vector (configuration)*

**SB-0214** An issuer SHALL, as the state authority that onboards a participant, give it its participant ID under its own state’s code.\
*Source: design 1.30, 2.53; decision 0042, 0054, 0055* · *Verified by: not testable by vector (an onboarding)*

**SB-0209** An issuer SHALL publish a change to its participant ID, its statement’s address, or its state’s trust anchors or CA names at least 14 days (P-47) before the change takes effect, except after a compromise.\
*Source: design 2.14; PK-16; decision 0036* · *Verified by: not testable by vector (a publication)*

### Which CAs are trusted

**SB-0206** A participant SHALL trust a CA only through a path to a trust anchor it set for a state, at the levels SB-0230 counts, and keep no list of CAs of its own.\
*Source: design 2.6, 2.7, 2.8; S1.1; SD1-1, PK-2, PK-5; decision 0035* · *Verified by: not testable by vector (a participant’s own configuration; SB-0240, SB-0255 and SB-0257 test the paths it allows)*

**SB-0207** A participant SHALL sign each message, when it holds certificates from several CAs, with one that its counterpart accepts for it (SB-0247).\
*Source: design 2.13; PK-2* · *Verified by: not testable by vector (a sender’s choice)*

**SB-0208** The OIS SHALL take an authority’s right to grant a region only from that authority’s own statement, from a state the OIS chose to serve, never from the authority’s certificate.\
*Source: design 2.15, 2.18; PK-3, AU-19, DI-9; decision 0028* · *Verified by: TV-AQ-025*

### Keys

**SB-0210** A participant SHALL sign State Bridge objects with the key of its signing certificate, a key separate from that of its TLS server certificate.\
*Source: design 2.21; PK-8* · *Verified by: not testable by vector (key management)*

**SB-0211** A participant SHALL generate its own signing key pair and keep the private key under its own control.\
*Source: design 2.22, 2.54; S2.2; PK-6* · *Verified by: not testable by vector (key management)*

**SB-0212** A participant SHOULD keep every signing key in a hardware security module or a cloud key management service, and a state authority in hardware.\
*Source: design 2.23; S2.2; PK-12, SD10-2* · *Verified by: not testable by vector (key management)*

### The signing certificate

Every participant, whatever its role, uses one certificate profile: the device signature certificate of ICAO Doc 10169, the Aviation Common Certificate Policy (ACCP) (§10.2.4), with the rules below. Everything else follows that profile. The last column shows Client V’s certificate in the test kit.

| Field | Rule | Client V, test kit |
| --- | --- | --- |
| Subject | As the issuing CA’s profile forms it: Doc 10169 takes O and C from the CA’s certificate (§7.1.4.3) and the common name from the host (§10.2.4); the legal name where that profile allows, such as an OU; “TEST” in trials | `CN=client-v.example.test,OU=TEST-ONLY Client V,O=State A TEST,C=XA` |
| subjectAltName | Exactly one participant ID, as a URI; any other names the CA’s profile requires, such as the host name of Doc 10169 §10.2.4 | `urn:sb:test:client-v`, `client-v.example.test` |
| Issuer | A CA on a path to a trust anchor of a state the receiver deals with; in a trial, under the agreed mock root | `CN=TEST-ONLY State A Issuing CA,O=State A TEST,C=XA` |
| Public key | EC P-256 (for ES256) or P-384 (for ES384) | P-256 |
| Key usage | digitalSignature only | digitalSignature |
| Extended key usage | `id-messageSigning` (1.3.6.1.4.1.11243.20.1.1, Doc 10169 §10.4), and no other | `id-messageSigning` |
| Certificate policies | The Doc 10169 levels its CA vouches for, each lower one with it (§7.1.6), or its CA’s own policy (SB-0230) | LowDevice and MediumDevice, 1.3.27.16.1.1.0.2 and 1.3.27.16.1.1.0.5 |
| Basic constraints | Not a CA | CA:FALSE |
| CRL distribution point | The HTTP address of the issuing CA’s CRL | `http://pki.example.test/state-a-ca.crl` |
| Validity | At most 1 year; 90 days in trials | 90 days |

**SB-0220** A participant SHALL sign with a certificate that meets the profile in the table above.\
*Source: design 2.24, 2.57; S2.4; SD2-2* · *Verified by: TV-PKI-004, TV-PKI-005, TV-PKI-006*

**SB-0221** A participant SHALL sign with a certificate that carries exactly one participant ID, as a URI in its subjectAltName.\
*Source: design 2.25, 1.33; SD2-2, PK-7, SD6-11* · *Verified by: TV-PKI-007*

**SB-0222** A participant SHALL sign with a certificate whose only extended key usage is `id-messageSigning`, the device message-signing usage of Doc 10169 §10.4.\
*Source: design 2.26; PK-14, SD2-2, AU-17* · *Verified by: TV-PKI-006*

**SB-0223** A participant SHALL sign with a certificate that carries the HTTP address of its issuing CA’s CRL.\
*Source: design 2.27; SD2-2, PK-10* · *Verified by: not testable by vector (a sender’s duty; no receiver rule refuses a certificate without a CRL address)*

**SB-0224** A participant SHALL sign with a certificate valid for at most 1 year (P-10).\
*Source: design 2.28; PK-9* · *Verified by: not testable by vector (a sender’s duty; no receiver rule refuses a certificate valid for more than a year)*

**SB-0225** A participant SHALL use a participant ID of its own for each system it runs, never one ID both as a state entity and as a tester, and share one only among the nodes of one load-balanced system, each node with its own certificate.\
*Source: design 2.30, 1.18; AC-6, SD2-2; decision 0066* · *Verified by: not testable by vector (how a participant is organized)*

A certificate carries identity only: credentials, delegations and compliance certificates travel as signed objects of their own. Trial certificates are valid for 90 days (P-11), to exercise rotation. The Operator Bridge uses the same profile; operators need no certificate for the State Bridge in V0.

### Assurance levels

There is no protocol floor. A state that wants one sets it once, as `min_level` in its data-client list: OISs then hold the clients it lists to it, and those clients hold OISs to it when they check in, each for that state’s credentials. Between two check-ins, an answer signed with a new certificate below the level is kept and reported to the OIS, not discarded (SB-5623). The device levels of Doc 10169 that a message-signing certificate can hold rank from lowest to highest; High-ContentSigning, reserved for card management systems, is not among them:

| Level | Doc 10169 policy OID | Note |
| --- | --- | --- |
| LowDevice | 1.3.27.16.1.1.0.2 | |
| MediumDevice | 1.3.27.16.1.1.0.5 | Key in software; asserted by mock certificates, with LowDevice |
| MediumDeviceHardware | 1.3.27.16.1.1.0.8 | Key in hardware |

A CA’s policy may have its certificates assert only its own policy OIDs. Such a certificate counts at the level that the statement concerned maps its policy to: the statement of the authority whose data-client list sets the minimum, in its `policy_levels`, for a CA on the certificate’s path.

**SB-0230** A receiver SHALL count a certificate at the highest level it asserts, as the table above ranks them: a Doc 10169 level, or another policy that the statement concerned maps to a level for a CA on the certificate’s path.\
*Source: design 2.33, 2.34; SD1-2; decision 0040* · *Verified by: TV-AQ-031, TV-AQ-032*

### The certificate check

Every receiver runs this check on every signed object it uses: each message, and the signer of each authorization and list. Sections 5 and 6 call it at their own gates. SB-0248, SB-0253 and SB-0254 say what a failure does to each kind of object.

**SB-0240** A receiver SHALL count the certificate check of a signed object as failed unless it finds a path from the first certificate of `x5c`, through certificates of `x5c`, to one of its trust anchors.\
*Source: design 2.38, 2.4; S1.5; SD1-1* · *Verified by: TV-PKI-001, TV-PKI-002, TV-PKI-003*

**SB-0241** A receiver SHALL count the certificate check of a signed object as failed unless every certificate on that path is in date, with 30 s (P-01) of leeway.\
*Source: design 2.39; S1.5; TM-4; decision 0009* · *Verified by: TV-AQ-012, TV-PKI-030*

**SB-0242** A receiver SHALL count the certificate check of a signed object as failed unless every certificate on that path, other than the trust anchor, is signed with an algorithm of Doc 10169 Table 7A by a key of a type and size its Table 6E lists: RSA with SHA-256, SHA-384 or SHA-512, in the PKCS #1 v1.5 form and not RSASSA-PSS, by a key of 2,048 bits or more; ECDSA with SHA-224, SHA-256 or SHA-384, by a key on P-224, P-256 or P-384; Ed25519; or Ed448; the anchor’s own key being of one of those types.\
*Source: design 2.39, 2.19; S1.5; PK-6; decision 0039, 0066* · *Verified by: TV-PKI-009*

**SB-0256** A receiver SHALL count the certificate check of a signed object as failed unless its signing certificate’s key is on P-256 or P-384.\
*Source: design 2.39, 2.19, 2.22; S1.5; PK-6; decision 0039* · *Verified by: TV-PKI-010*

**SB-0243** A receiver SHALL count the certificate check of a signed object as failed if any certificate on that path, other than the trust anchor, is on its CA’s CRL.\
*Source: design 2.39; S1.5; PK-10* · *Verified by: TV-PKI-008, TV-PKI-013, TV-PKI-038*

**SB-0244** A receiver SHALL count the certificate check of a signed object as failed if its signing certificate is a CA, or does not carry the key usage digitalSignature alone, or does not carry the extended key usage `id-messageSigning` alone, one that carries none of them failing too.\
*Source: design 2.40, 2.24; S1.5; PK-14; decision 0031, 0055* · *Verified by: TV-PKI-004, TV-PKI-005, TV-PKI-006*

**SB-0245** A receiver SHALL count the certificate check of a signed object as failed if SB-0230 counts its signing certificate at no level at or above the minimum that the list concerned sets for the data client concerned: the sender, when a data client sends, and the receiver, when an OIS checks in with a data client, a renewal included; SB-0641, SB-0354, SB-0558 and SB-0566 say which list, and no level is applied to an answer or a fault report that an OIS sends (SB-5623, SB-0934).\
*Source: design 2.41, 2.32; S1.5; SD1-2; decision 0040, 0042, 0065* · *Verified by: TV-AQ-031, TV-AQ-032, TV-AQ-181, TV-AQ-182, TV-AQ-183, TV-AQ-184, TV-AQ-189, TV-CI-136, TV-CI-137, TV-ERR-032, TV-ID-066*

**SB-0246** A receiver SHALL count the certificate check of a signed object as failed unless its signing certificate carries exactly one participant ID, equal to the object’s issuer.\
*Source: design 2.42; S1.6; PK-7, SD2-2* · *Verified by: TV-AQ-013, TV-PKI-007*

**SB-0247** A receiver SHALL count the certificate check of a signed object as failed unless its path runs through a CA that the list concerned names, compared as parsed names: for a data client, its entry’s own CAs or else those of the list that names it; for a state entity, its entry’s own CAs in the `entities` of the data-client list concerned (SB-0355, SB-0523), or else that list’s; for an authority, those configured for its state; for a tester, its entry in the statement that recognizes it; no list names an OIS’s CA (SB-0258).\
*Source: design 2.43, 2.12, 2.59; S1.6; SD6-1, SD2-1, SD10-5; decision 0005, 0028, 0035, 0036, 0041, 0042, 0055* · *Verified by: TV-AQ-030, TV-AQ-043, TV-AUTH-009, TV-CI-100, TV-LIST-002, TV-LIST-003, TV-LIST-004, TV-LIST-006*

**SB-0255** A receiver SHALL count the certificate check of an object signed by a state authority as failed unless its path ends at one of the trust anchors configured for that authority’s state.\
*Source: design 2.4, 2.14; S1.5; PK-16, SD1-1; decision 0035, 0036* · *Verified by: TV-AQ-033*

**SB-0257** A receiver SHALL count the certificate check of an object signed by a data client, a state entity, an OIS or a tester as failed unless its path ends at one of the trust anchors configured for the state its participant ID names: the state whose code is the ID’s assigner, or, for the assigner `test`, the trial’s one shared mock root.\
*Source: design 1.30, 2.43; S1.6; SD2-1, SD6-1; decision 0041, 0054, 0055* · *Verified by: TV-PKI-024, TV-PKI-025, TV-PKI-026, TV-PKI-027, TV-PKI-028, TV-PKI-029*

**SB-0258** A receiver SHALL hold an OIS’s certificate path only to the anchors of the OIS’s state, since no list names an OIS’s CA, and, where a compliance certificate is required, to the `ca` of that certificate (SB-0422).\
*Source: design 2.43; decision 0054, 0055* · *Verified by: not testable by vector (an absence: no list names an OIS’s CA; SB-0257 and SB-0422 test the paths)*

**SB-0248** A receiver SHALL refuse a request, a check-in or a fault report whose certificate check fails, and answer it, when it answers at all, with an unsigned error; an answer, a receipt, a compliance certificate and a signed error whose check fails are handled as SB-0690, SB-0566, SB-0421 and SB-0938 say.\
*Source: design 2.44; S1.5, S1.6; SD9-1; decision 0055* · *Verified by: TV-AQ-012, TV-AQ-013*

**SB-0249** A receiver SHALL hold a participant to its participant ID, not to a key, and check whatever chain each message carries.\
*Source: design 2.37; S1.4; LF-1, SD10-1* · *Verified by: TV-PKI-011*

**SB-0250** A receiver MAY cache the result of the certificate check by the certificate’s SHA-256, until the certificate expires, a newer copy of a list or CRL the result relied on arrives, or a CRL it relied on is more than 24 h (P-08) past its next update, whichever comes first.\
*Source: design 2.45, 2.49; S1.5; CK-13; decision 0059* · *Verified by: not testable by vector (a permission; the verifier keeps no cache)*

**SB-0251** A receiver SHALL keep its cached certificate results and its CRL fetch times across restarts.\
*Source: design 2.45; CK-13* · *Verified by: not testable by vector (behaviour across a restart)*

**SB-0253** A receiver SHALL let an authorization whose signer fails the certificate check of section 2 (for a delegation, its CA test apart, SB-0355) count for nothing, with the sub-reason `revoked` when any certificate of its path is revoked, `crl-stale` when a CA of its path has a CRL past its grace or none held (SB-0263), and `signature-invalid` otherwise.\
*Source: design 3.41, 6.43; S3.7; AU-16; decision 0027, 0055, 0059, 0064* · *Verified by: TV-AUTH-008, TV-AUTH-009, TV-AUTH-017, TV-PKI-018, TV-PKI-019, TV-PKI-020, TV-PKI-021, TV-PKI-033, TV-PKI-034, TV-PKI-036, TV-PKI-037*

**SB-0254** A receiver SHALL discard a new copy of a list whose signer fails the certificate check, whatever the check fails, and keep the copy it held.\
*Source: design 5.19, 5.20; S5.4; LF-6; decision 0050* · *Verified by: TV-LIST-001, TV-LIST-002, TV-LIST-003, TV-LIST-004, TV-LIST-007, TV-LIST-030, TV-LIST-032, TV-LIST-043, TV-LIST-044, TV-PKI-022, TV-PKI-023, TV-PKI-030*

### Revocation

**SB-0260** A participant SHALL fetch each trusted CA’s CRL every hour (P-06), at its own random offset within the hour, from the address in that CA’s certificates.\
*Source: design 2.46; S1.3; PK-10, TM-5, SD5-3* · *Verified by: not testable by vector (timing)*

**SB-0267** A participant MAY also take a CRL from another source, a mirror for instance, when that CA’s signature on it verifies and it is newer, by its CRL number (RFC 5280, section 5.2.3), than the one it holds.\
*Source: design 2.46; decision 0050, 0059* · *Verified by: not testable by vector (the verifier holds the CRLs a vector’s context gives, and models neither where a CRL was fetched nor a CRL offered against one held)*

**SB-0268** A participant SHALL NOT replace the CRL it holds from a CA with an older one, wherever it was fetched.\
*Source: design 2.46; decision 0059* · *Verified by: not testable by vector (the verifier holds one CRL per CA, as a vector’s context gives it, and models no CRL offered against one held)*

**SB-0261** A participant SHALL NOT look up a certificate’s revocation status while a message waits: V0 has no OCSP.\
*Source: design 2.48; PK-10* · *Verified by: not testable by vector (an absence of lookups)*

**SB-0262** A participant SHALL keep its last good CRL from a CA when a fetch fails, a CRL that gives no next update counting as a failed fetch, take a CRL as a CA’s only when its issuer is that CA’s subject name and its signature verifies with that CA’s key (RFC 5280, section 6.3.3), so that the CRL of another CA of the same name never stands in for it, and count a CA for which it holds none as one whose CRL is past its grace (SB-0263).\
*Source: design 2.49; S1.3; PK-10, LF-6; decision 0055, 0066* · *Verified by: TV-PKI-016, TV-PKI-031, TV-PKI-037, TV-PKI-038, TV-PKI-039*

**SB-0263** A receiver SHALL refuse every certificate of a CA whose last good CRL is more than 24 h (P-08) past its next update, or for which it holds no CRL, and so refuse the messages and authorizations signed under one, and count a copy of a list it holds that was signed under one as absent, refusing what it covers.\
*Source: design 2.49, 2.47; S1.3; PK-10, TM-5; decision 0055, 0059* · *Verified by: TV-PKI-014, TV-PKI-015, TV-PKI-016, TV-PKI-031, TV-PKI-036, TV-PKI-037*

**SB-0266** A receiver SHALL keep the copies of lists that SB-0263 counts as absent, and count them again, unchanged, as soon as it holds a CRL from that CA that is not past its grace.\
*Source: design 2.49; decision 0059* · *Verified by: not testable by vector (behaviour over time: the verifier judges a vector at one time, with one CRL per CA)*

**SB-0264** A participant SHALL raise an alert when a CA’s last good CRL is more than 24 h (P-08) past its next update.\
*Source: design 2.49; S1.3; LF-6* · *Verified by: not testable by vector (an alert)*

**SB-0265** A receiver SHALL refuse everything signed with a revoked certificate, or with a certificate under a revoked CA certificate (SB-0243), except the list copies it fetched and the authorizations it first verified (SB-1025) before the invalidity date that the revoked certificate’s CRL entry gives, or, when the entry gives none and its reason is superseded or cessation of operation (RFC 5280, section 5.3.1), before its revocation time, as SB-1022 sets out, each revoked certificate on the path being read by its own entry.\
*Source: design 2.52, 10.24; SD10-2; decision 0055, 0058, 0065* · *Verified by: TV-LIST-057, TV-LIST-060, TV-PKI-017, TV-PKI-018, TV-PKI-019, TV-PKI-020, TV-PKI-021, TV-PKI-022, TV-PKI-023, TV-PKI-032, TV-PKI-033, TV-PKI-034, TV-PKI-035, TV-PKI-043, TV-PKI-044, TV-PKI-045*

Issuing CAs issue CRLs whose next update is 24 h or less away (P-07, Doc 10169 Table 4B); an offline CA that issues no end-entity certificates may issue one only once a year. The ACCP gives a CA up to 24 h to publish a revocation, and 18 h after a key-compromise report (P-43, P-44), which the protocol cannot shorten: a state’s own levers, such as delisting a client or withdrawing an authorization, come first and cut access within the hour ([section 10](10-rotation-and-revocation.md)).

### Enrollment

**SB-0270** A participant SHALL ask its CA for a certificate with a request naming its participant ID, for a key pair it generated: P-256 for ES256, or P-384 for ES384.\
*Source: design 2.54; S2.2; PK-6, PK-12* · *Verified by: not testable by vector (enrollment)*

**SB-0271** A participant SHALL run the certificate check of SB-0240 to SB-0257 on its own new certificate before signing with it.\
*Source: design 2.58; S2.5; SD2-2; decision 0055* · *Verified by: not testable by vector (enrollment)*

**SB-0272** A participant SHALL renew its certificate with a new key pair and the same participant ID.\
*Source: design 2.66; S2.2, S2.3, S2.4, S2.5; LF-1* · *Verified by: not testable by vector (a sender’s duty; SB-0249 tests the acceptance)*

How a participant asks to join, and how its request reaches its CA, are its state’s and its CA’s own processes. Once it holds its certificate, a participant is listed by role: a data client on the data-client list of each state that authorizes it, or on the client list of an entity it serves; a tester in the authority statement of each state that recognizes it; and an entity that delegates through its own revocation list, and its own client list if it keeps one, whose addresses each state that credentials it publishes. An authority publishes its own statement. An OIS and an operator go on no list ([section 5](05-lists-and-check-in.md)).

## Messages

Certificates and CRLs keep their standard X.509 forms (RFC 5280); this section adds no message. Every signed message carries its signer’s chain in its header, as [section 1](01-architecture.md#the-signed-envelope) sets out.

## Errors

A request, a check-in or a fault report that fails the certificate check is refused before its signature is verified, with an unsigned `unauthenticated` (401) that does not say which check failed ([section 9](09-errors.md)). An answer, a receipt, a compliance certificate and a signed error that fail it are handled as SB-0690, SB-0566, SB-0421 and SB-0938 say.

## Rationale

- **Who is trusted is decided outside the protocol.** Each state, and any trust framework instance it joins (Doc 10169 §1.3.1.2), decides which CAs count, and a trial group agrees on its mock CA; the protocol fixes only how a receiver answers the question, so that two implementations never disagree on it (SD1-1).
- **Anchors per state, not one root.** ICAO’s documents define no common root: Doc 10169 has each entity run its own PKI, and entities interoperate in trust framework instances whose anchor is a bridge CA or a signed trust list. None yet covers these states; once one does, its anchor can stand for its members’ anchors (decision 0035).
- **Anchors by hand, never from a list.** Setting each state’s anchors, authorities and CAs is the one manual step, so each value is checked against an independent source (Doc 10169 §6.1.4; PK-11).
- **Each authority bound to its own state.** With several anchors, or one shared mock root, a certificate misissued under one state’s PKI could otherwise sign another state’s statement (decision 0035).
- **Every participant bound to the state its ID names.** A CA is named by its subject name, which any PKI can give one of its own CAs; binding a certificate to the anchors of the state that issued the identity stops a namesake CA under another root, and lets a participant that many states authorize hold one certificate. A trial can give each mock state its own code and its own mock root, so that the check can fail and be tested (decision 0041, decision 0054).
- **One identity, one issuing state; a backup identity as the exit.** A participant’s certificate comes from the state that issued its identity, so if that state’s CA revokes it, what other states granted to the participant stops working, and they are not told. A state accepts this dependence when its list names another state’s CA. A participant that several states rely on may hold a backup identity: a second participant ID under another state’s PKI, which the protocol treats as a second participant (SB-0225). Each state decides whether to grant to it and whether to list it; granted, listed and checked in ahead of time, it takes over at once (decision 0057).
- **Identity is not authority.** A certificate certifies a verified name and an assurance level, not authority over airspace; that comes from the authority’s own signed statement (PK-3; decision 0028).
- **No assurance floor.** A state sets its own level if it wants one; a protocol floor would only add hurdles in trials (SD1-2, PK-12).
- **One ID and a CRL address per certificate.** One participant ID gives the name check one answer; the CRL address lets revocation be checked with no lookup at request time (SD2-2).
- **CRLs, not OCSP, in V0.** No lookups while a request waits; within the hour, a state’s own lists cut access faster than any CA (PK-10).
- **Fail closed when a CRL cannot be fetched.** This is the design’s own rule, not one taken from a certificate policy, and it covers the list copies a receiver already holds, which it keeps so that they count again as soon as a good CRL arrives. The cost is accepted: an attacker who steals a key and blocks the host of its CA’s CRL gains up to the held CRL’s remaining life (24 h at most, P-07) plus the grace (24 h, P-08), about 48 h, after which every certificate of that CA is refused. The issuer’s own lists (SB-1021) and a CRL taken from another source (SB-0267) are the answers (design 2.49; decision 0059).
- **Names, not keys.** Every message carries its chain, so a holder renews alone and no receiver or list has to change (LF-1).

## Design rules kept informative

| Design rule | Why |
| --- | --- |
| 2.7 | How a CA joins a trust framework instance: that instance’s own process (Doc 10169 §1.3.1.2) |
| 2.9, 2.10, 2.11 | How trials set up their PKI, outside the protocol |
| 2.12 | How a state narrows CAs in its lists: section 5 states the lists; SB-0247 states the check |
| 2.16, 2.17 | Superseded by decision 0028: each authority’s own statement, and the states an OIS chooses to serve, which section 3 states |
| 2.29, 2.31 | What a certificate carries, and who else uses the profile: a note under SB-0225 |
| 2.47, 2.50, 2.51 | CA practice and trial milestones, outside the protocol: a note under SB-0265 |
| 2.53, 2.55, 2.56, 2.57 | How a participant asks to join and a CA issues its certificate, outside the protocol |
| 2.59, 2.60, 2.61, 2.62, 2.63, 2.65 | Listing by role: section 5 states the lists, 2.60, 2.62 and 2.63 as decisions 0028, 0042 and 0043 read them |
| 2.64 | The compliance certificate: section 4 states it |
| 2.67 | The flight ID is a payload field (Appendix A of the design) |
