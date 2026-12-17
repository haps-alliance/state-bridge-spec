# HATM Cooperative Bridge — the State Bridge specification

The State Bridge lets a state see what is flying in its higher airspace, and know who is
flying it. Each operator answers signed requests through an Operator Information Server
(OIS). The requests come from data clients acting for state entities, and each answer is
limited to what the authorization credentials of the states concerned allow. No central
server holds anyone’s data.

> **Release candidate 1 of version 0, `v0.0.0-rc.1`, marked Draft.** It is published for
> review and comment. It may change before a version is final, and nobody may claim
> conformance to it.

## Read it

- **New to the State Bridge:** the
  [concept note](spec/informative/concept-notes/State_Bridge_Concept_Note.pdf), the protocol
  in plain words.
- **The specification as one document:** the reader’s edition,
  [PDF](spec/State_Bridge_V0_Specification.pdf) or [HTML](spec/State_Bridge_V0_Specification.html).
- **Where to start, by role:** the [reader’s guide](spec/informative/readers-guide.md).
- **Section by section,** with the schemas, the OpenAPI file, the examples and the test
  vectors: [`spec/`](spec/README.md).

## Comment

Comments, questions and proposed changes are welcome as issues in this repository. A comment
or a proposed change is a Contribution under Section 5 of the licence notice: you keep your
rights, grant the HAPS Alliance a licence to use it in a future version, and disclose any
patent you know it requires.

## Related repositories

- [`state-bridge-reference`](https://github.com/haps-alliance/state-bridge-reference): the
  reference implementation of an OIS and a data client, and the tools that generate and
  check the test vectors, under the Apache License 2.0. Where that software and this
  specification disagree, the specification prevails.
- [`operator-bridge-spec`](https://github.com/haps-alliance/operator-bridge-spec): the
  Operator Bridge, the other half of the HATM Cooperative Bridge, which links operators to
  one another.

## Licence

Everything here is under the [Cooperative Bridge Specification License Notice](LICENSE.md)
of the HAPS Alliance. This version is marked Draft, so Section 6 of the notice applies: it
is provided for review, comment, prototyping and demonstration; you may share it within your
organization and with partners working with you on those purposes, but may not otherwise
publish or redistribute it, and may not claim conformance to it. The schemas, the OpenAPI
file, the examples and the test vectors are Code Components that implementations may use
under Section 2(b). See [`NOTICE.md`](NOTICE.md).
