# 8. Fan-out

*Normative. Working draft for discussion.*

## Purpose

A data client usually has several OISs checked in for its airspace, each answering for its own operators. In each cycle it asks every one of them, uses each answer as it arrives, and keeps one picture from all of them, never waiting for the slowest. When an OIS refuses, fails or falls silent, the client shows the gap as a gap, with the time it began, and backs off until the OIS answers again. Nothing new goes on the wire: each request is an area query of section 6, or an identification query of section 7, built and signed for one OIS.

## The concepts

| Concept | In plain words |
| --- | --- |
| Cycle | One round of polling: one request to each OIS the client asks, all sent at once. |
| Failed poll | A poll that brings no verified answer within 5 s: no answer, a server error, a refusal, or an answer that fails its checks. |
| Down | What an OIS counts as after 3 failed polls in a row, or 30 s without a verified answer, once every one of its endpoints has been tried. |
| “No data since” | What the client then shows for that OIS’s operators and region. Their last positions stay on the picture, ageing. |
| Back-off | The longer, random wait between polls of an OIS that is down, up to 60 s, so that clients do not all hit it at once when it recovers. |
| One picture | The flights of every OIS together, each tagged with its OIS and its operator. The evidence stays one signed answer per OIS. |

## The flow

```mermaid
sequenceDiagram
    participant C as Data client
    participant X as OIS X
    participant Y as OIS Y
    participant Z as OIS Z
    Note over C: The OISs with a valid lease, none waiting out a back-off, a Retry-After or a next poll
    Note over C: One area query per OIS, same query, the chains that OIS may receive, own audience and ID, optional cycle ID
    par All at once, up to 5 s each
        C->>X: Area query, signed
    and
        C->>Y: Area query, signed
    and
        C->>Z: Area query, signed
    end
    Note over X,Z: Each runs the area query for its own operators
    X-->>C: 200, signed, used at once
    Y-->>C: Refusal such as 429 or 403, a failed poll
    Note over Z: No answer within 5 s, a failed poll
    Note over C: Next endpoint of OIS Z, back off once it counts as down
    Note over C: 3 failed polls or 30 s, every endpoint tried, no data from OIS Z since T
    Note over C: One picture, each flight tagged with its OIS and its operator
    Note over C: Log each request under the cycle ID
```

*Figure: Fan-out, flow SD-8. Each answer is used as it arrives, so the slowest OIS never holds up the rest; only a failure changes what the client shows for that OIS.*

```mermaid
flowchart LR
    OK[Answering: a verified answer within 5 s, used at once]
    F[Failing: the normal cycle goes on, the next endpoint is tried]
    D[Down: no data since T is shown, last positions kept and ageing, polls backed off up to 60 s]
    OK -->|a failed poll| F
    F -->|a verified answer| OK
    F -->|3 failed polls in a row or 30 s, every endpoint tried| D
    D -->|a verified answer| OK
```

*Figure: One OIS, as the client sees it. The states are per OIS: one OIS failing changes nothing for the others.*

## Walk-through

1. **At the start of each cycle, the client asks every OIS** whose check-in lease is valid for its airspace, except those waiting out a back-off, a `Retry-After`, their suggested next poll, or, after a refusal of class Stop, the next hourly list refresh. With no OIS checked in, there is nothing to ask, and that is normal.
2. **It sends each the same query**, with the credentials it may carry to that OIS (SB-0406), in a request of its own, all at once, to that OIS’s current endpoint, and waits up to 5 s for each answer. For each OIS it holds a check-in from, it shows the states whose credentials it holds back, and why (SB-0822).
3. **It uses each verified answer as soon as it arrives**, in place of that OIS’s previous data. The picture is several snapshots, each with its own time, and the evidence stays one signed answer per OIS.
4. **A poll fails unless a verified 200 arrives within 5 s.** On a refusal the client keeps the reason, and alerts its team on a refusal of class Fix or Stop. After a fast transport failure it moves at once to the OIS’s next endpoint; after any other failed poll, at the next poll.
5. **After 3 failed polls in a row, or 30 s without a good answer**, once every endpoint has been tried, the OIS counts as down. The client shows “no data from OIS Z since T” for each of its operators and for the region of its check-in, keeps their last positions, ageing, and backs off, up to 60 s between polls.
6. **The next verified answer clears the warning** and resets the back-off.
7. **The client keeps every OIS’s flights in one picture**, tagged with their OIS and operator, keeps each OIS’s area applied, and flags a region that one OIS answers for and another drops.
8. **It logs each request** with its answer or its failure, under the cycle ID.

The same rules apply to an identification query sent to several OISs ([section 7](07-identification-query.md)).

## Worked example

This example is informative. Client V polls three OISs for region XAAA every 10 s, the next poll that each suggests. OIS X answers for Operators A and B, OIS Y for Operator C, and OIS Z for Operator D. OIS Z gave two endpoints in its check-in, and goes quiet just after its answer of 13:59:50.

| Time (UTC) | OIS X | OIS Y | OIS Z | What Client V shows |
| --- | --- | --- | --- | --- |
| 14:00:00 | 200 in 0.8 s | 200 in 1.1 s | Nothing within 5 s, on its first endpoint | X’s and Y’s data at once. Z’s data of 13:59:50 stays, ageing |
| 14:00:10 | 200 | 429, with a `Retry-After` of 10 s | Nothing within 5 s, on its second endpoint | Y’s data of 14:00:00, ageing, with the reason for the refusal |
| 14:00:20 | 200 | 200 | Nothing within 5 s, on its first endpoint again | “No data from OIS Z since 13:59:50” for Operator D and for the region: 3 failed polls, 30 s without a verified answer, both endpoints tried |
| 14:00:30 | 200 | 200 | OIS Z counts as down, so its next poll waits a random 10 to 20 s. It falls at 14:00:35, and fails | The warning stays. Operator D’s last positions show stale once they are older than their expected minimum freshness |
| 14:01:00 | 200 | 200 | 200, on the poll that the back-off placed at 14:01:00 | The warning is cleared, and Operator D is current again |

The controller never saw an empty sky where OIS Z’s flights were: the gap showed as a gap, with the time it began. OIS Y’s single refusal was a failed poll and nothing more. No vector tests this section, since it is the client’s behaviour over time; a trial checks it by stopping an OIS and one of its endpoints.

## Requirements

### Whom to ask

**SB-0800** A data client SHALL ask, at the start of each cycle, every OIS whose check-in lease is valid for its airspace, except an OIS still waiting out a back-off, a `Retry-After` or its suggested next poll, or, after a refusal of class Stop, the client’s next hourly list refresh or a new credential ([section 9](09-errors.md)).\
*Source: design 8.1, 9.21; S8.1; DI-7, SD5-6, TM-2, SD9-4* · *Verified by: not testable by vector (a property of a cycle)*

**SB-0801** A data client SHALL send each OIS of a cycle the same query, with the credentials SB-0142 lets it carry to that OIS, each in a request of its own, with that OIS as `aud`, its own `jti` and its own signature.\
*Source: design 8.3; S8.2; RQ-13; decision 0042* · *Verified by: not testable by vector (a property of several requests)*

The requests of one cycle may share a cycle ID, a new UUID each cycle (SB-0603), which an OIS records and never acts on (SB-0618). Each OIS answers for its own operators only (SB-0671): in V0 an operator uses one OIS at a time. An OIS sustains one area query every 5 s from each of at least 10 clients (P-34) at once (SB-0688). An OIS that leaves the scheme stops checking in, and drops out of the cycle once its lease ends or it checks out (SB-0579, SB-0585). After a refusal of class Fix, a client asks again only with a changed query or after its next hourly list refresh (SB-0919).

### Sending and waiting

**SB-0805** A data client SHALL send all of a cycle’s requests at once, and wait up to 5 s (P-35) for each answer.\
*Source: design 8.8; S8.3; SD8-2, LF-5* · *Verified by: not testable by vector (timing)*

**SB-0806** A data client SHALL move to an OIS’s next endpoint after each failed poll: at once, in the same cycle, after a fast transport failure, such as a refused connection or a DNS or TLS failure, and at the next poll after any other, taking the endpoints in the check-in’s order, wrapping round, and staying on whichever one works.\
*Source: design 8.9, 11.14; S8.3, S8.7; LF-5, SD8-3, SD11-3* · *Verified by: not testable by vector (behaviour over several polls)*

A client sends each OIS a query no sooner than 5 s (P-32) after its last query of the same kind to it, area (SB-5603) or identification (SB-0709), and not before the suggested next poll or any `Retry-After` (SB-0816).

### Using each answer

**SB-0810** A data client SHALL use each answer once it has verified it, at once, in place of that OIS’s previous data, without waiting for the other OISs.\
*Source: design 8.11; S8.5; SD8-1, RS-8* · *Verified by: not testable by vector (timing)*

**SB-0811** A data client SHALL keep each OIS’s answer as evidence of its own, with its own time, and never merge several OISs’ answers into one signed answer.\
*Source: design 8.12; SD8-1* · *Verified by: not testable by vector (storage)*

### Failed polls

**SB-0815** A data client SHALL count a poll as failed unless a verified 200 arrives within 5 s (P-35): no answer, a 5xx, any refusal and an answer that fails its checks are all failed polls.\
*Source: design 8.13; S8.5, S8.6, S8.7; SD8-2, SD9-4* · *Verified by: not testable by vector (behaviour over several polls)*

**SB-0816** A data client SHALL keep the reason of each refusal, to show it, and wait out any `Retry-After` before it polls that OIS again.\
*Source: design 8.14, 8.10; S8.6; RS-5, SD8-3, TM-2, RS-1* · *Verified by: not testable by vector (behaviour over several polls)*

**SB-0817** A data client SHALL alert its team on every refusal of class Fix or Stop, since retrying will not fix it.\
*Source: design 8.15; SD8-2; decision 0055* · *Verified by: not testable by vector (an alert)*

**SB-0818** A data client SHALL count an OIS as down after 3 failed polls in a row (P-36) or 30 s (P-37) without a verified answer, whichever comes first, and never before it has tried every endpoint of the OIS’s check-in once.\
*Source: design 8.16; S8.8; SD8-2, LF-4, SD11-3* · *Verified by: not testable by vector (behaviour over several polls)*

**SB-0819** A data client SHALL show, while an OIS counts as down, “no data from OIS Z since T” for each operator of its latest check-in and for the region of that check-in, even when another OIS reports that operator, with the reason when one came, until that OIS answers, drops the operator in a renewal, or checks out, T being the time at which the client received the last answer from that OIS that it verified, or, when it has verified none, the time at which it accepted the check-in it holds.\
*Source: design 8.17; S8.8; SD8-2, SD8-7, LF-4; decision 0055, 0067* · *Verified by: not testable by vector (display)*

**SB-0820** A data client SHALL keep the last positions of a down OIS’s operators, shown stale once its own clock, less each position’s measured time, exceeds the position’s expected minimum freshness, and never drop them silently, other than when SB-1114 retires them.\
*Source: design 8.18; S8.8; RS-3, TM-3, SD8-2; decision 0055* · *Verified by: not testable by vector (display)*

**SB-0821** A data client SHALL clear the warning of SB-0819 on the next verified answer from that OIS.\
*Source: design 8.19; S8.8* · *Verified by: not testable by vector (display)*

**SB-0822** A data client SHALL show, for each OIS it holds a check-in from, the states whose credentials it does not carry to that OIS (SB-0406), and why: the state’s list blocks the OIS, the OIS’s certificate is below its minimum level, or the compliance certificate it requires is missing or not valid.\
*Source: design 8.3; S8.2; decision 0042, 0055* · *Verified by: not testable by vector (display)*

How the positions are presented is outside the protocol. SB-5601 says when a position in an answer shows stale; with no new answer, a down OIS’s positions age on the client’s clock.

### Back-off

**SB-0825** A data client SHALL back off from an OIS only once it counts as down, and until then keep its normal cycle, rotating endpoints.\
*Source: design 8.20; S8.7; SD8-3, LF-4* · *Verified by: not testable by vector (timing)*

**SB-0826** A data client SHALL wait, before each poll of an OIS that counts as down, a random time between `max(N, R)` and `max(R, min(60 s, N × 2^n))`: N the normal interval, R the `Retry-After` (0 when none came), and n the failed polls from the one at which the OIS came to count as down, that one included, so that the first wait lies between N and 2N; 60 s is P-38.\
*Source: design 8.21; S8.7; SD8-3, SD11-7; decision 0067* · *Verified by: not testable by vector (timing)*

**SB-0827** A data client SHALL reset its back-off from an OIS on the first verified answer.\
*Source: design 8.22; SD8-3* · *Verified by: not testable by vector (timing)*

A client keeps polling a silent OIS for as long as its lease runs (SB-0584); a lease that runs out with no renewal and no check-out ends the polling (SB-0585). A failing OIS is thus never polled faster than a healthy one.

### One picture from several OISs

**SB-0830** A data client SHALL keep every OIS’s flights in one picture, each tagged with its OIS and its operator.\
*Source: design 8.24; S8.9; SD8-4* · *Verified by: not testable by vector (the client’s state)*

**SB-0831** A data client SHALL keep each OIS’s area applied, and flag a region that one OIS answers for and another drops.\
*Source: design 8.25; S8.9; SD8-5* · *Verified by: not testable by vector (a property of several answers)*

**SB-0832** A data client SHALL raise the alert of SB-0563 when two OISs’ answers carry the same operator.\
*Source: design 8.28; S8.9; SD8-4, SD5-10* · *Verified by: not testable by vector (an alert)*

When two OISs report one flight ID, the client keeps and logs both reports, each with its time, and flags them only when both are current and disagree (SB-5604). A report counts only from an OIS whose latest receipt records the flight’s operator (SB-0693). Each OIS’s answer stands on its own, with its area applied and the lists it relied on: two OISs may answer one query differently for up to an hour after a list changes, each right by what it knew. How the client presents the picture, on a screen or as a feed to other systems, is outside the protocol, set by its agreement with the entity it serves.

Status is kept per operator. When an operator switches OIS, the new OIS checks in naming it, and the old one renews without it at once (SB-0576), or, if it has crashed, its claim lapses with its lease; a planned switch raises no “no data” warning. While both claim the operator, the client raises the alert of SB-0563 and keeps both reports of a flight, which keeps its ID.

### Logging

**SB-0835** A data client SHALL log each request with its answer, or with its failure, under its cycle ID, keeping every signed request and answer with the result of its checks.\
*Source: design 8.33; S8.10; LG-2, SD8-6* · *Verified by: not testable by vector (a log)*

**SB-0836** A data client SHALL take its log times in UTC, from its synchronised clock, when a message is sent or received.\
*Source: design 8.34; S8.10; LG-8* · *Verified by: not testable by vector (a log)*

## Messages

Fan-out adds no message: each request is an area query ([section 6](06-area-query.md)) or an identification query ([section 7](07-identification-query.md)), built and signed for one OIS.

## Errors

Fan-out adds no code. A refusal from one OIS is a failed poll of that OIS only (SB-0815): the client keeps its reason, alerts its team on a refusal of class Fix or Stop, and reacts by the code’s class ([section 9](09-errors.md)).

## Rationale

- **No waiting for the slowest OIS.** Each verified answer is usable at once, so one slow OIS never delays the rest, and the evidence stays one signed answer per OIS, never a merged one. What the client does with the data is outside the protocol, set by its agreement with the entity it serves (SD8-1).
- **Never an empty sky.** A refusal, a timeout and a bad answer all leave the client without current data from that OIS, so all count as failed polls. After 3 of them, or 30 s, the gap shows as a gap with the time it began, and the last positions stay, ageing. Waiting until every endpoint has been tried once means a single dead endpoint never raises the alarm while a backup could still answer (SD8-2, LF-4).
- **Back off only once down.** For the first 30 s the client keeps its normal cycle and rotates endpoints, so it notices a failure fast. After that the random wait starts at the normal interval and grows towards 60 s, so clients do not all hit a recovering OIS at once (SD8-3, SD11-7).
- **A warning per operator, even when another OIS reports it.** A second OIS claiming the same operator with an empty picture would otherwise hide the real OIS’s outage; the rule is rare while one OIS serves each operator, and costs nothing. The warning also covers the region of the check-in, so that an operator the OIS had not yet named is not missed (SD8-7; decision 0055).
- **A state held back shows.** A client that carries one state’s credentials to an OIS and not another’s would otherwise show the second state’s airspace as empty of that OIS’s traffic without saying why (decision 0055).
- **Both reports kept.** The display is outside the protocol, so the client holds both reports, and a working backup’s newer report sits beside the stale one (SD8-4).
- **Answers that differ.** One OIS may fetch a withdrawal at 14:10 and another only at 14:50; each is right by what it knew, and its answer names the list versions it relied on. The hourly fetch closes the gap (SD8-5).
- **The cycle ID.** One name everywhere lets an auditor line up what one cycle drew from several OISs; no OIS acts on it (SD8-6).

## Design rules kept informative

| Design rule | Why |
| --- | --- |
| 8.2 | SB-0579 and SB-0585 state it: an OIS that leaves drops out with its lease |
| 8.4 | SB-0603 states the cycle ID |
| 8.5 | Each OIS runs section 6 on its own request, and SB-0671 limits it to its own operators |
| 8.6 | SB-0618 states it |
| 8.7 | SB-0688 states the load an OIS sustains |
| 8.23 | SB-0584 and SB-0585 state it |
| 8.26 | SB-5604 states it |
| 8.27 | SB-0693 states it |
| 8.29 | Expected behaviour, not a requirement: a note under “One picture from several OISs” |
| 8.30 | Presentation, outside the protocol |
| 8.31, 8.32 | Per-operator status and an operator switching OIS: consequences of SB-0563, SB-0576 and SB-5604, noted under “One picture from several OISs” |
