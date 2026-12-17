# The State Bridge specification, version 0

**Release candidate 1, version 0.0.0-rc.1, marked Draft.** It is published for review: it may
still change before a version is final, and nobody may claim conformance to it. Everything in
this folder, the test vectors included, is under the Cooperative Bridge Specification License
Notice of the HAPS Alliance, as a Draft under its Section 6 (see [`../NOTICE.md`](../NOTICE.md)).

**Read it as one document:** the reader’s edition,
[HTML](State_Bridge_V0_Specification.html) or [PDF](State_Bridge_V0_Specification.pdf), is
built from the files below. Readers new to the State Bridge can start with the
[concept note](informative/concept-notes/State_Bridge_Concept_Note.pdf), the State Bridge in
plain words, and the [reader’s guide](informative/readers-guide.md), which says where to start
by role.

## Sections

Each section covers one topic of the design. It opens with its purpose, its concepts and
its diagrams, then walks through the flow in plain words and on a worked example, before its
numbered requirements. One small example runs through the sections;
[section 0](00-introduction.md#the-example-used-throughout) introduces it.

| Section | Covers | Flow | Requirements | Status |
| --- | --- | --- | --- | --- |
| [0. Introduction](00-introduction.md) | Scope, conformance classes, notation, how to read a requirement | — | SB-00xx | Written |
| [1. Architecture](01-architecture.md) | Principles, roles, interfaces, participant IDs; transport and the signed envelope every message uses | Overview of roles and interfaces | SB-01xx | Written |
| [2. Identity](02-identity.md) | Trust anchors, certificates, the certificate check, revocation, enrollment | SD-1, SD-2 | SB-02xx | Written |
| [3. Authorization](03-authorization.md) | Credentials, delegations, authority statements, revocation lists, the chain check | SD-3, SD-4 | SB-03xx | Written |
| [4. Compliance](04-compliance.md) | Compliance certificates, testers, a state’s OIS policy | — | SB-04xx | Written |
| [5. Lists and check-in](05-lists-and-check-in.md) | The published lists, hourly refresh, check-in, renewal, check-out | SD-5 | SB-05xx | Written |
| [6. The area query](06-area-query.md) | The query, the seven gates, the area applied, selection, the answer, the client’s checks | SD-6 | SB-06xx | Written |
| [7. The identification query](07-identification-query.md) | Who is behind a flight or a cooperative zone | SD-7 | SB-07xx | Written |
| [8. Fan-out](08-fan-out.md) | Asking several OISs, failed polls, one picture | SD-8 | SB-08xx | Written |
| [9. Errors](09-errors.md) | Unsigned and signed errors, the 13 codes, fault reports | SD-9 | SB-09xx | Written |
| [10. Rotation and revocation](10-rotation-and-revocation.md) | Key changes, withdrawal, key compromise | SD-10 | SB-10xx | Written |
| [11. Degraded data](11-degraded-data.md) | Completeness, staleness, failover, a silent OIS | SD-11 | SB-11xx | Written |
| [12. Audit](12-audit.md) | What each side keeps, exports, disputes | SD-12 | SB-12xx | Written |
| [13. Versions](13-versions.md) | Core versions, national profiles, negotiation, sunset | SD-13 | SB-13xx | Written |
| [14. Parameters](14-parameters.md) | Every number, in one table | — | — | Written |
| [15. Reserved](15-reserved.md) | What V0 reserves for later versions | — | SB-15xx | Written |
| [16. Payloads](16-payloads.md) | What each field of a position, a cooperative zone and an identification means | — | SB-16xx | Written |
| [Glossary](glossary.md) | One term per concept | — | — | Written |

## Conformance classes

An implementation claims one or more classes, and meets every requirement whose actor
belongs to them. [Section 0](00-introduction.md#conformance-classes) gives the details.

| Class | What it is | Requirements that apply |
| --- | --- | --- |
| OIS | An Operator Information Server: checks in with data clients and answers their queries | “The OIS”, “A receiver”, “A sender”, “A participant” |
| Data client | A system that receives check-ins and queries OISs, for one state entity per request | “A data client”, “A receiver”, “A sender”, “A participant” |
| Issuer | Software that signs authorizations or lists: a state authority’s, a state entity’s or a tester’s | “An issuer”, “A sender”, “A participant” |
| Tester | The test suite that issues compliance certificates | “A tester”, “An issuer”, “A sender”, “A participant” |

## Machine-readable parts

| Path | What |
| --- | --- |
| [`api/openapi.yaml`](api/openapi.yaml) | OpenAPI 3.1: every endpoint, with bodies as `application/jose` |
| [`schemas/`](schemas/) | JSON Schemas (draft 2020-12): `messages/` one per signed message type, `lists/` the published lists and the boundary-map file, `common/` shared definitions, `audit/` the evidence export record, `payloads/` the payloads of section 16 |
| [`examples/`](examples/) | One valid example of each object: its claims as readable JSON, and the signed compact JWS, signed with the test-only PKI |
| [`test-vectors/`](test-vectors/) | The test vectors, which are part of the specification: the test world, each suite’s cases and vectors with their expected outcomes, the test-only PKI and the manifest |

The programs that generate and check all this, and a reference implementation of an OIS and a data
client, are published under the Apache License 2.0 in
[`state-bridge-reference`](https://github.com/haps-alliance/state-bridge-reference).

## Informative documents and records

| Path | What |
| --- | --- |
| [`informative/concept-notes/`](informative/concept-notes/State_Bridge_Concept_Note.pdf) | The concept note: the State Bridge in plain words, for readers new to it ([HTML](informative/concept-notes/State_Bridge_Concept_Note.html)) |
| [`informative/readers-guide.md`](informative/readers-guide.md) | Where to start, as a regulator, an OIS builder, a data-client builder or an auditor |
| [`traceability/matrix.md`](traceability/matrix.md) | Generated: each design rule, the requirements that state it, and the vectors that test them |

A requirement’s source line cites the consolidated design of 4 November 2026 and the decisions
taken since, by number. The working group keeps both records, with the list of open items, in
its workspace; they are not part of the published specification.
