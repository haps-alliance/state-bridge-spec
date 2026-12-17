# 14. Parameters

*Normative. Working draft for discussion.*

Every timer, limit and validity period of the protocol, in one table. Requirements cite a parameter by its ID, such as P-01, and the tools hold the same values in one constants file, which CI compares with this table. The values are the design’s, unchanged, with three exceptions. P-47, the notice a state gives before it changes what participants configure for it, and P-48, the size cap of a query, were added after the design. P-22, the design’s buffer around every named region, is removed, since V0 has no buffer, and its ID is not reused. P-23 bounds a check-in and a fault report; a query has its own cap, P-48. The “Design” column gives the source of each value: its design rules and, in brackets, any decision taken since.

Units are SI: 1 kB is 1,000 bytes. Times are UTC. “Trial” and “demo” values are the V0 trial’s settings, not protocol requirements: each state sets its own.

## Clocks, signatures and replay

| ID | Parameter | Value | Unit | Design | Used by |
| --- | --- | --- | --- | --- | --- |
| P-01 | Clock window: a receiver accepts a message whose issued-at is within this of its own clock; also the leeway on validity dates | 30 | s | 6.21; TS-6, TM-4 | 1, 2, 3, 4, 6, 9 |
| P-02 | Clock accuracy: every participant keeps its clock within this of UTC | 5 | s | 6.23; TM-4 | 1 |
| P-03 | Share of the time the clock accuracy holds | 99 | % | 6.23; TM-4 | 1 |
| P-04 | Request lifetime: a query’s expiry is exactly its issued-at plus this | 30 | s | 6.16, 6.21; TS-5 | 0, 1, 6, 7 |
| P-05 | Replay window: how long a receiver keeps the IDs of unasked messages | 65 | s | 6.21; TS-6 | 1, 6, 7 |

## Lists, revocation lists and certificates

| ID | Parameter | Value | Unit | Design | Used by |
| --- | --- | --- | --- | --- | --- |
| P-06 | List refresh interval, each party at its own random offset | 1 | h | 2.46, 5.15, 5.16; DI-6, TM-5 | 2, 3, 4, 5 |
| P-07 | Longest next-update of an issuing CA’s CRL | 24 | h | 2.47, 5.18; TM-5 | 2, 5, 10 |
| P-08 | Grace past a CRL’s next-update, after which that CA’s certificates are refused | 24 | h | 2.49, 5.18; PK-10 | 2, 5 |
| P-09 | Coexistence of two boundary-map versions: one AIRAC cycle | 28 | days | 5.10; DI-12 | 5 |
| P-10 | Longest validity of a participant certificate | 1 | year | 2.28; PK-9 | 2 |
| P-11 | Validity of a participant certificate in trials | 90 | days | 2.28; PK-9 | 2 |
| P-12 | Longest validity the ACCP allows a device signature certificate (the ACCP’s number, Doc 10169 Table 6E, not the protocol’s) | 3 | years | 2.28; PK-9 | 2 |
| P-47 | Notice an authority gives before a change to what participants configure for its state takes effect | 14 | days | 2.14; PK-16 (decision 0036) | 2 |

## Authorizations

| ID | Parameter | Value | Unit | Design | Used by |
| --- | --- | --- | --- | --- | --- |
| P-13 | Credential validity in the demo | 7 | days | 3.17; AU-6 | 3 |
| P-14 | Credential renewal, at least this long before expiry, in the demo | 48 | h | 3.17; AU-6 | 3 |
| P-15 | Credential reissue interval in the demo | 5 | days | 3.17; AU-6 | 3 |
| P-16 | Delegation validity in the trial | 30 | days | 3.17; AU-15 | 3 |
| P-17 | Most credentials a request may carry | 64 | credentials | 3.22, 6.39; AU-9 | 3, 6, 7 |

## Check-in

| ID | Parameter | Value | Unit | Design | Used by |
| --- | --- | --- | --- | --- | --- |
| P-18 | Check-in lease | 24 | h | 5.29; DI-14 | 5 |
| P-19 | Check-in renewal interval | 12 | h | 5.45; SD5-6 | 5 |
| P-20 | Most endpoints in a check-in | 4 | endpoints | 5.31; LF-5 | 5 |
| P-21 | Check-ins a data client takes from one OIS, counted from the last it did not refuse for rate, a check-out not counting | 1 | per minute | 5.34; SD5-9 | 5 |

## Requests and answers

| ID | Parameter | Value | Unit | Design | Used by |
| --- | --- | --- | --- | --- | --- |
| P-23 | Largest body of a check-in or a fault report | 256 | kB | 6.34, 5.34; TS-12 | 5, 9 |
| P-48 | Largest body of an area query or an identification query | 2,048 | kB | 6.34; TS-12 (decisions 0053, 0062) | 6, 7, 9 |
| P-24 | Most named regions in a request | 50 | regions | 6.27, 6.39; RQ-4 | 6 |
| P-25 | Most polygon vertices in a request, all polygons together | 1,000 | vertices | 6.27, 6.39; RQ-4 | 6 |
| P-26 | Most IDs in an identification query | 500 | IDs | 6.11; RQ-9 | 7 |
| P-27 | Most flights in an answer, beyond which it is truncated | 2,000 | flights | 6.62; RQ-11 | 6 |
| P-28 | Design size of an answer, in flights: not a cap | 500 | flights | 6.63; TM-7 | 6 |
| P-29 | Design size of an answer, in cooperative zones: not a cap | 100 | zones | 6.63; TM-7 | 6 |
| P-30 | Tolerance when a data client reruns the area tests | 0.25 | NM | 6.72, 6.73; DF-3, SD6-4 | 6 |
| P-31 | The shortest interval at which a client asks again about a flight’s identification; V0 keeps no ended flight or cooperative zone answered (decision 0045) | 1 | h | 7.34; SD7-6 | 7 |

## Polling, fan-out and outage

| ID | Parameter | Value | Unit | Design | Used by |
| --- | --- | --- | --- | --- | --- |
| P-32 | Poll floor: the shortest interval between two area queries, or two identification queries, from one client to one OIS | 5 | s | 6.39, 6.76, 7.16; TM-2 | 6, 7, 8 |
| P-33 | Suggested next poll in the examples | 10 | s | 6.66; TM-2 | 6 |
| P-34 | Clients an OIS serves at the poll floor at once | 10 | clients | 6.76, 8.7; TM-2 | 6, 8 |
| P-35 | Give-up time of one poll | 5 | s | 8.8, 8.13, 11.14; SD8-2 | 8, 11 |
| P-36 | Failed polls after which an OIS counts as down | 3 | polls | 8.16, 11.15; LF-4, SD8-2 | 5, 8, 11 |
| P-37 | Time after which an OIS counts as down, whichever comes first with P-36 | 30 | s | 8.16, 11.15; LF-4, SD8-2 | 5, 8, 11 |
| P-38 | Longest back-off between polls to an OIS that is down | 60 | s | 8.21, 11.25; SD8-3 | 8, 11 |
| P-39 | Share of failing polls above which a client alerts its own team | 25 | % | 11.26; SD11-7 | 11 |
| P-40 | Period over which that share is measured | 10 | min | 11.26; SD11-7 | 11 |
| P-41 | Fault reports a receiver accepts from one sender | 1 | per minute | 9.34; SD9-6 | 9 |

## Withdrawal and compromise

| ID | Parameter | Value | Unit | Design | Used by |
| --- | --- | --- | --- | --- | --- |
| P-42 | Longest time from a withdrawal published at once to its effect, through the hourly refresh | 1 | h | 3.38; LF-3, SD10-3 | 3, 10 |
| P-43 | A CA’s routine delay to publish a revocation (the ACCP’s number) | 24 | h | 2.51; LF-3 | 2, 10 |
| P-44 | A CA’s delay after a key-compromise report (the ACCP’s number) | 18 | h | 2.51; SD10-3 | 2, 10 |

## Audit and versions

| ID | Parameter | Value | Unit | Design | Used by |
| --- | --- | --- | --- | --- | --- |
| P-45 | Evidence retention in trials, at least | 90 | days | 12.12; LG-3, SD12-1 | 12 |
| P-46 | Recommended notice before a version’s sunset | 90 | days | 13.26; SD13-3 | 13 |

## Payloads

| ID | Parameter | Value | Unit | Design | Used by |
| --- | --- | --- | --- | --- | --- |
| P-49 | Most flights one cooperative zone names | 500 | flights | DF-2 (decision 0068) | 16 |
| P-50 | Most vertices in the outline of a cooperative zone | 100 | vertices | DF-3 (decision 0068) | 16 |
| P-51 | Longest text for people to read in a payload: a status remark, a name, a description | 200 | characters | SD7-7 (decision 0068) | 16 |
| P-52 | Most contacts in an Identification | 4 | contacts | SD7-4 (decision 0068) | 16 |

## Not in V0

The response-time target of round 1 (95 % within 2 s and 99 % within 5 s, measured at the OIS) is not a V0 parameter. It is kept as the starting point of a target per OIS in a later version (design chapter 15).
