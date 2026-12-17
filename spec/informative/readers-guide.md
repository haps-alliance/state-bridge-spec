# Reader’s guide

*Informative. Working draft for discussion.*

The specification is long because two independent teams must be able to build to it and work together. Few readers need all of it. Each section opens with its purpose, its concepts and its diagrams, then walks through the flow in plain words and on a worked example; the numbered requirements come after. One small example runs through the sections, and [section 0](../00-introduction.md#the-example-used-throughout) introduces it. A reader who stops before the requirements still has the whole picture.

The specification is easiest to read as one document: the reader’s edition, as [HTML](../State_Bridge_V0_Specification.html) or [PDF](../State_Bridge_V0_Specification.pdf).

## If you regulate airspace or run an air navigation service

Start with the [concept note](concept-notes/State_Bridge_Concept_Note.pdf), the State Bridge in plain words. Then read, in the specification:

1. [Section 1, Architecture](../01-architecture.md): the parties, what moves between them, and the principles behind every flow.
2. [Section 6, The area query](../06-area-query.md), purpose, diagram and walk-through: how a data client asks an OIS what is flying, and how the answer is limited to what each state granted.
3. [Section 3, Authorization](../03-authorization.md): how a state grants and withdraws access; then [section 10](../10-rotation-and-revocation.md), on how fast a withdrawal takes effect and what happens when a key is stolen.
4. [Section 11, Degraded data](../11-degraded-data.md): how a gap always shows as a gap, never as an empty sky.

The requirements of each section say exactly what every implementation does. They are worth reading where a choice touches your authority: who may see which airspace, and how fast a withdrawal takes effect.

## If you build an OIS

Read sections 0 and 1 in full: the conformance classes, the notation, and the envelope every message uses. Then the requirements whose actor is “The OIS”, “A receiver” or “A sender”, section by section, with the schemas, the examples and the test vectors beside them. The [OpenAPI file](../api/openapi.yaml) lists every endpoint.

## If you build a data client

As for an OIS, with the requirements whose actor is “A data client”, “A receiver” or “A sender”. The client’s own checks of each answer, at the end of section 6, are what keep a bad answer from reaching a controller’s screen; sections 8 and 11 say what the client shows when an OIS refuses, fails or falls silent.

## If you audit, or settle a dispute

[Section 12, Audit](../12-audit.md): what each side keeps, the export format, how evidence is checked as it stood when received, and how a client’s and an OIS’s records are matched.

## Where things are

| You want | Go to |
| --- | --- |
| A flow’s diagram and requirements | Its section; the table in [the specification’s README](../README.md) lists them |
| A number: a timer, a limit, a validity period | [Section 14, Parameters](../14-parameters.md) |
| The meaning of a term | [The glossary](../glossary.md) |
| Why a rule is as it is | The rationale at the end of its section |
| Which test checks a requirement | Its “Verified by” line, or the [traceability matrix](../traceability/matrix.md) |
