# 11. Degraded data

*Normative. Working draft for discussion.*

## Purpose

A degraded picture stays honest: a gap always shows as a gap, never as an empty sky. Three layers say how far a data client can trust what it sees: the check-in lease says whether an OIS is present, each operator’s completeness whether the OIS can vouch for that operator’s whole picture, and each position’s measured time and expected minimum freshness how fresh each flight is. This section adds no message; it sets how the OIS reports the three layers and what the client makes of them, through failed endpoints, maintenance and an OIS that falls silent.

## The concepts

| Concept | In plain words |
| --- | --- |
| Lease | The first layer. A check-in holds for 24 h, so a valid lease says that the OIS is present for this airspace. |
| Completeness | The second layer. For each operator, the OIS says whether it can vouch that it holds every current flight, and if not, since when. |
| Expected minimum freshness | The third layer. A platform’s longest normal reporting interval, which its operator sets and each position carries. |
| Stale | What a flight is once the answer’s time, less the position’s measured time, exceeds that freshness. The client judges it; the OIS sets no flag. |
| Down | What an OIS counts as after 3 failed polls in a row or 30 s, every endpoint tried ([section 8](08-fan-out.md)). |
| Retired | What a flight or cooperative zone is once its OIS no longer answers for it: taken off the picture, as opposed to kept and ageing. |

## The flow

```mermaid
sequenceDiagram
    participant Op as Operator
    participant O as OIS
    participant C as Data client
    Note over Op,C: A stale flight or an incomplete operator
    Op-)O: Positions, then a platform or the intake falls silent, outside the protocol
    Note over O: Last positions kept with their times, the operator incomplete since T when it can no longer vouch
    C->>O: Area query
    O-->>C: 200, signed, with completeness and position times
    Note over C: Stale once the answer time less the measured time exceeds the freshness
    Note over Op,C: A failed endpoint
    C->>O: Poll to endpoint 1, no verified 200 within 5 s
    C->>O: Next poll to endpoint 2
    O-->>C: Endpoint 2 answers
    O->>C: Renewed check-in with the repaired endpoint list
    Note over Op,C: Planned maintenance
    O->>C: Renewed check-in without the endpoint, then with it once done
    Note over Op,C: A silent OIS
    Note over C: Keep polling while the lease runs, no data from OIS X since T
    O-->>C: Back up, the current picture at the next poll, nothing replayed
    Note over C: Every OIS silent in one cycle, one alert, no State Bridge data since T
```

*Figure: Degraded data and outage, flow SD-11. In every case the client keeps what it last had and says how old it is; only the reason changes, and planned maintenance shows nothing at all.*

```mermaid
flowchart TB
    Q1{Is an OIS checked in for the airspace, with a valid lease}
    Q2{Does that OIS answer}
    Q3{Does it report the operator as complete}
    Q4{Is the position of the flight within its expected minimum freshness}
    N1[No OIS is present: nothing to ask, and that is normal]
    N2[OIS down: no data since T, its last positions kept and ageing]
    N3[Operator incomplete since T: an empty area proves nothing]
    N4[Flight stale: shown at its last position, with its age]
    Y[Current: an empty area means no traffic of that operator]
    Q1 -->|no| N1
    Q1 -->|yes| Q2
    Q2 -->|no| N2
    Q2 -->|yes| Q3
    Q3 -->|no| N3
    Q3 -->|yes| Q4
    Q4 -->|no| N4
    Q4 -->|yes| Y
```

*Figure: The three layers of silence, as a data client reads them. Each gap has its own words on the picture, so none can pass for an empty sky.*

## Walk-through

1. **The OIS reports completeness per operator.** It marks an operator incomplete, since the time of the last data it is sure of, once it can no longer vouch that it holds every current flight of that operator. One silent platform does not do that: its flight goes stale instead.
2. **Each position carries its measured time and expected minimum freshness.** The OIS keeps returning a flight at its last position until its operator ends the flight, and sets no stale flag; the client judges staleness from the answer’s own time.
3. **The client shows each gap with its reason**: an operator incomplete since T, a flight stale with its age, an OIS down since T. An empty area means no traffic only while the operator is complete.
4. **A failed endpoint costs a poll.** The client moves to the next endpoint of the check-in, and the OIS repairs or replaces the dead one and renews with the new list.
5. **Maintenance shows nothing.** The OIS renews without the endpoint before working on it, and with it once done; an OIS never goes dark on purpose.
6. **A silent OIS stays checked in** while its lease runs: the client keeps polling, backs off once it counts as down, and shows “no data from OIS X since T”. Back up, the OIS answers with its current picture and replays nothing.
7. **When every OIS fails in one cycle**, the client’s own link is the likely cause: it raises one alert to its team, besides each operator’s warning.
8. **The client retires what an OIS no longer answers for.** When an OIS checks out, or renews without an operator, the client retires the flights and cooperative zones it holds from that OIS for that operator; and a flight that a verified answer no longer returns, while its operator is complete, is retired too. An OIS that is only silent is another case, and so is one whose check-in ended with no check-out: its last positions stay, ageing.

## Worked example

This example is informative. It uses the cast of [section 0](00-introduction.md#the-example-used-throughout), where Operator B is incomplete since 13:48: a lost link, a silent platform, a dead endpoint, then an endpoint upgrade.

| Time (UTC) | What happens |
| --- | --- |
| 13:48 | Operator B’s ground station loses its link to OIS X. |
| 13:50 | OIS X has had nothing from Operator B since 13:48, so it can no longer vouch for B’s picture. It marks B incomplete, since 13:48. Flight F4 stays in its answers at its last position, measured at 13:48, with an expected minimum freshness of 2 minutes. |
| 14:00 | Client V shows “data for Operator B incomplete since 13:48”, with F4 at its last position, 12 minutes old against an expected 2. Operator A is complete, so an empty area there means no traffic of Operator A. |
| 14:20 | B’s link is back. OIS X marks B complete again, and F4 moves. |
| 14:40 | Flight F2’s telemetry fails, while the rest of Operator A’s fleet keeps reporting. Operator A stays complete. F2 stays at its last position, and shows stale once an answer comes more than 60 s, its expected minimum freshness, after its last measured time. |
| 16:05 | OIS X’s first endpoint stops answering. Client V’s next poll goes to the second, which answers. Nothing changes on the picture. |
| 18:00 | OIS X has repaired its first endpoint, and renews its check-in with both endpoints. |
| 02:00 | Before it upgrades its first endpoint, OIS X renews its check-in with the second only. Client V carries on with the second, and nothing shows. |
| 02:26 | The upgrade is done, and OIS X renews with both endpoints again. |

At no point did Client V show an empty sky for Operator A or Operator B: each gap carried its reason and the time it began. The area answer of 14:00 is vector TV-AQ-001, which reports Operator B incomplete since 13:48. The rest is the client’s behaviour over time, which a trial checks by stopping an OIS, an endpoint and an operator’s feed.

## Requirements

### Three layers of silence

**SB-1100** A data client SHALL judge what it shows by all three layers: the check-in lease, each operator’s completeness, and each position’s measured time and expected minimum freshness, so that an OIS out of contact with its platforms never looks like an empty sky.\
*Source: design 11.1; S11.3; RS-2, SD11-1, SD11-2* · *Verified by: not testable by vector (display)*

The layers come from requirements elsewhere: the lease from the check-in ([section 5](05-lists-and-check-in.md)), completeness in every answer (SB-5600), and each position’s times, which the OIS returns until the flight ends (SB-0676) and the client reads (SB-5601). Positions reach the OIS by the operator’s own arrangement, outside the protocol.

### Completeness per operator

**SB-1110** The OIS SHALL mark an operator incomplete, with `since` the time of the last data it is sure of, once it can no longer vouch that it holds every current flight of that operator, whatever its set-up: a link to another company’s system or its own ground stations.\
*Source: design 11.4; S11.2; SD11-1* · *Verified by: not testable by vector (the OIS’s knowledge of its fleet)*

**SB-1111** The OIS SHALL NOT mark an operator incomplete only because some of its platforms fall silent: an operator that knows what it launched stays complete, its silent flights going stale.\
*Source: design 11.5; S11.2; SD11-1, SD11-2* · *Verified by: not testable by vector (the OIS’s knowledge of its fleet)*

**SB-1112** A data client SHALL show, for an operator its OIS reports incomplete, “data for operator B incomplete since T”, with that operator’s flights at their last positions and their age.\
*Source: design 11.6; S11.4; SD11-1, RS-2* · *Verified by: not testable by vector (display)*

**SB-1113** A data client SHALL count an area empty of an operator’s flights as free of its traffic, and a cooperative zone of that operator that an answer no longer returns as ended, only while that operator is reported complete.\
*Source: design 11.6; S11.4; SD11-1, RS-2; decision 0045, 0047* · *Verified by: not testable by vector (display)*

**SB-1114** A data client SHALL retire the flights and cooperative zones it holds from an OIS for an operator, no longer showing them and logging that it did, when that OIS checks out or renews without that operator.\
*Source: design 11.6; RS-2; decision 0047, 0055* · *Verified by: not testable by vector (display)*

**SB-1115** A data client SHALL retire a flight that a verified answer no longer returns, while the flight’s operator is reported complete.\
*Source: design 11.6; S11.4; RS-2; decision 0055* · *Verified by: not testable by vector (display)*

**SB-1116** A data client SHALL, when a check-in ends other than by a check-out, whether a lapsed lease (SB-0585), the lists (SB-0435) or a revocation (SB-1016) ended it, keep showing the flights it holds from that OIS at their last positions, each with its age, and their cooperative zones, as SB-0820 does for an OIS that is down, and stop showing them only once that OIS checks in again or checks out, from when SB-1114 and SB-1115 apply, or when the client’s own staff remove them, the client logging that they did.\
*Source: design 11.24, 11.27, 5.51; LF-4; decision 0065* · *Verified by: not testable by vector (display)*

### Staleness per flight

Each position carries the time it was measured and its expected minimum freshness: the platform’s longest normal reporting interval, as its operator sets it, from a few minutes up to about 30 min. A check-in may give an operator a default, which each position overrides (SB-0545). The OIS keeps returning each flight at its last position until its operator ends it, sets no stale flag (SB-0676), and flags a position it extrapolated, with its accuracy widened (SB-0677). The client shows a flight stale once the answer’s time, less the measured time, exceeds the expected minimum freshness (SB-5601), the measured time of an extrapolated position being that of its last fix (SB-1612): the answer’s time is the OIS’s own, so delay on the way never makes a flight stale, and a late answer counts against the 5 s (P-35) give-up instead (SB-0815).

### Endpoints and maintenance

**SB-1120** The OIS SHALL, when one of its endpoints dies, repair or replace it, and renew its check-in at once with the new endpoint list.\
*Source: design 11.16; S11.6; SD11-3* · *Verified by: not testable by vector (an operating procedure)*

**SB-1121** The OIS SHALL keep its endpoint up when its check-in names only one.\
*Source: design 11.20; SD11-4* · *Verified by: not testable by vector (an operating condition)*

An OIS may name up to 4 endpoints (SB-0546). After a failed poll the client sends the next poll to the next endpoint, at once after a fast transport failure (SB-0806), and the failure count runs across endpoints (SB-0818). Before maintenance, the OIS renews without the endpoint, and with it once done (SB-0582); the client stops using a dropped endpoint at once (SB-0583), and raises no alert for it (SB-0581). The protocol has no maintenance state, window or announcement: an OIS that goes dark anyway, planned or not, is an outage. An optional status page is for people and debugging only (SB-0123, SB-0124). A trial may run one endpoint per OIS, so that failover never triggers there.

### A silent OIS

**SB-1130** A data client SHOULD alert its own team when more than 1 poll in 4 (P-39) to an OIS fails over 10 minutes (P-40), even when the OIS never counts as down.\
*Source: design 11.26; SD11-7* · *Verified by: not testable by vector (an alert)*

**SB-1131** The OIS SHALL NOT replay to a data client what it missed during an outage: back up, it answers the next poll with its current picture or, if its lease has run out, checks in again once it has traffic in the client’s regions.\
*Source: design 11.28; S11.11; SD11-5* · *Verified by: not testable by vector (behaviour over time)*

**SB-1132** A data client SHALL, when every OIS it polled in a cycle fails and it polled at least 2, raise one alert to its team, “no State Bridge data since T”, besides each operator’s warning, T being the latest of the times that SB-0819 gives for those OISs.\
*Source: design 11.29; S11.12; SD11-6; decision 0020, 0067* · *Verified by: not testable by vector (an alert)*

A silent OIS stays checked in while its lease runs: the client keeps polling it (SB-0584), shows “no data from OIS X since T” for its operators, keeps their last positions, ageing (SB-0819, SB-0820), and backs off once it counts as down, up to 60 s (P-38) between polls (SB-0825 to SB-0827). A lease that runs out ends the polling, not the picture (SB-0585): the warning stays, and so do the last positions, ageing, until the OIS checks in again or checks out, or the client’s own staff remove them (SB-1016, SB-1116). Each position carries its own time, so nothing old can pass for new after an outage, and the gap stays in the OIS’s log for audit. With one OIS, its outage and the client’s own link failing look the same, hence the condition of 2.

### What the client shows

How the picture looks is outside the protocol; what it says is not.

| Case | How the client knows | What it shows |
| --- | --- | --- |
| Operator complete | `complete` true | Its flights as reported; an empty area means no traffic |
| Operator incomplete | `complete` false, with `since` | “Data for operator B incomplete since T”, its flights at their last positions with their age |
| One flight silent | The answer’s time less its measured time exceeds its expected minimum freshness | That flight at its last position, stale, with its age |
| OIS down | 3 failed polls in a row (P-36), or 30 s (P-37) without a verified answer, once every endpoint has been tried | “No data from OIS X since T” for its operators, their last positions ageing |
| Endpoint in maintenance | A renewal without it | Nothing: the other endpoints answer |
| Check-in ended other than by a check-out | A lease with no renewal and no check-out within 24 h, a list that no longer allows the OIS, or the revocation of the certificate it checked in with | No more polling; “no data from OIS X since T” for its operators, their last positions ageing until the OIS checks in again or checks out, or the client’s staff remove them; for a lapsed lease, an alert to its team |
| Every OIS silent | All fail in one cycle, with at least 2 polled | One alert to its team: “no State Bridge data since T” |
| OIS checked out, or an operator dropped in a renewal | A check-out, or a check-in that no longer names the operator | Nothing of that operator’s from that OIS: its flights and cooperative zones retired |
| Flight no longer returned | A verified answer without it, its operator complete | The flight retired |
| Operator of the latest receipt not reported | An answer whose `operators` leaves it out | “Operator C not reported since” the receipt, never complete, and no area counted empty of its traffic |

## Messages

This section adds no message. Completeness is the `operators` of an area answer ([section 6](06-area-query.md)); the measured time, expected minimum freshness and extrapolation flag of a position belong to the Position payload ([section 16](16-payloads.md), [schema](schemas/payloads/position.json)).

## Errors

This section adds no code: a degraded picture is a 200 that says so, and an OIS that does not answer is a failed poll ([section 8](08-fan-out.md)).

## Rationale

- **Completeness, not feed status.** An operator often runs its own OIS, so there may be no separate feed to report on; completeness says whether the OIS can vouch for the operator’s whole picture, and an operator that loses its ground stations still knows what it launched (SD11-1, RS-2).
- **Staleness per flight, from the OIS’s answer time.** Per-flight times and an expected freshness set by the operator, rather than a whole fleet marked degraded; measured from the OIS’s answer, so network delay never makes a flight stale (SD11-2).
- **Cheap failover.** Each failed poll moves to the next endpoint, and the failure count runs across them, so a backup endpoint costs the client one line in the check-in (SD11-3).
- **An ended check-in leaves its last positions.** A lease can run out, or a list can block an OIS, while the platforms are still flying and their positions are seconds old; taking them off the screen would show an empty sky where there is traffic. So the client stops polling and warns, and the positions stay, ageing, until the OIS returns or the client’s own staff remove them: no time limit removes a platform without someone deciding to (decision 0065, point 3).
- **No maintenance state.** An OIS cannot drop offline for maintenance: it names another endpoint, or stays up (SD11-4).
- **One alert for a common cause.** When every OIS fails at once, the client’s own link is the likely cause, so one alert keeps one failure from looking like many (SD11-6).
- **No response-time target in V0.** The platforms move slowly and report every 30 s or more, so the 5 s give-up is enough; availability is measured in trials, and production targets are each state’s (SD11-8, TM-1).

## Design rules kept informative

| Design rule | Why |
| --- | --- |
| 11.2 | Outside the protocol: a note under “Three layers of silence” |
| 11.3 | SB-5600 states it |
| 11.7, 11.8, 11.9, 11.10, 11.11, 11.12 | SB-0545, SB-0676, SB-0677, SB-5601 and SB-0815 state them, noted under “Staleness per flight”; the fields are the Position payload’s |
| 11.13, 11.15, 11.17, 11.18, 11.19, 11.21, 11.22, 11.23 | Sections 1, 5 and 8 state them, noted under “Endpoints and maintenance”; 11.17 is a trial setting |
| 11.24, 11.25, 11.27 | Sections 5 and 8 state them, noted under “A silent OIS”; 11.27’s “drop the OIS” is read as an end to the polling, the last positions staying (SB-1116; decision 0065, point 3) |
| 11.30, 11.31 | What V0 leaves out, a response-time target, and availability targets, which are each state’s |
| 11.32 | An aircraft emergency is the position’s operational status, a payload field, which section 16 states (SB-1615); voice procedures with air traffic control stay primary |
