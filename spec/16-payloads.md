# 16. Payloads

*Normative. Working draft for discussion.*

## Purpose

The protocol carries three objects about flights, and two shapes it shares with them. A Position is the latest known state of one airborne flight. A cooperative zone is its operator’s statement of where some flights will stay. An Identification says who is behind a flight. This section says what each field means, in which unit and against which reference, so that two implementations read the same number the same way.

## The concepts

| Concept | In plain words |
| --- | --- |
| Position | The latest known state of one airborne flight, however old: where it is, how sure the operator is, where it is going, and whether all is well. |
| Measured time | When the craft’s place was last measured. It is the time a client judges staleness on. |
| Extrapolated position | A position the OIS projected forward from an older measurement. It says so, widens its accuracy, and carries the measurement it started from. |
| Last fix | That measurement: its time, its point and its two altitudes. |
| Accuracy | A bound that holds the true value with 95 % probability. Every position carries one for its point and one for its altitude. |
| Operational status | Whether the flight goes as planned: nominal, off-nominal or an emergency, the last two with a remark for people to read. |
| Simulated flight | A flight that no craft is flying: made up for a demonstration, an exercise or a test. Its positions and cooperative zones say so. |
| Cooperative zone | An operator’s statement of where a flight, or a group of flights, will stay, between a floor and a ceiling, for a stated window. |
| Unverified cooperative zone | A current cooperative zone whose operator has not looked at it again by the time it said it would. |
| Identification | What is fixed for a flight: its operator, how to reach it at any hour, and the aircraft. |
| Geometry and RegionRef | The polygon, the altitude and the region code that requests, authorizations and payloads share. |

## The objects

```mermaid
flowchart LR
    AQ[Area answer]
    IQ[Identification answer]
    RQ[Requests and authorizations]
    P[Position, one per airborne flight]
    CA[Cooperative zone]
    ID[Identification]
    G[Geometry, a polygon, an altitude, a volume]
    R[RegionRef, a region code]
    AQ --> P
    AQ --> CA
    IQ --> ID
    CA --> G
    RQ --> G
    RQ --> R
```

*Figure: Which message carries which payload. A payload rides inside a signed message, so it carries no signature of its own.*

```mermaid
flowchart TB
    S[A position in a verified answer]
    Q0{Does it pass its schema}
    Q1{Is it marked simulated}
    Q2{Is it extrapolated}
    Q3{Is the answer time less the measured time within the expected minimum freshness}
    Q4{Is its operational status nominal}
    D[Dropped as an anomaly]
    M[Shown marked as simulated, then read like any other]
    T1[Measured time is the time of the last fix]
    T2[Measured time is the timestamp]
    ST[Shown stale, with its age]
    F[Shown fresh]
    N[Shown as planned]
    O[Shown off-nominal or in emergency, with its remark]
    S --> Q0
    Q0 -->|no| D
    Q0 -->|yes| Q1
    Q1 -->|yes| M
    Q1 -->|no| Q2
    M --> Q2
    Q2 -->|yes| T1
    Q2 -->|no| T2
    T1 --> Q3
    T2 --> Q3
    Q3 -->|no| ST
    Q3 -->|yes| F
    ST --> Q4
    F --> Q4
    Q4 -->|yes| N
    Q4 -->|no| O
```

*Figure: How a data client reads a position. A value of the operational status that the client does not know reads as off-nominal.*

## Walk-through

1. **One convention for every payload.** JSON in UTF-8, field names in snake case, SI units, WGS-84 coordinates in decimal degrees, and times in RFC 3339, in UTC, to the whole second. Each payload names its format version.
2. **A receiver ignores what it does not know.** A field it does not know is ignored, and the lists of values that may grow are open, so a later version adds a field or a value without a V0 client dropping the flight.
3. **A position carries two altitudes.** The geometric one is the height above the WGS-84 ellipsoid. The barometric one is the pressure altitude on the standard pressure of 1013.25 hPa. Both are lengths, in metres.
4. **A position says how far to trust it.** Its accuracy is a true 95 % bound, also when the position is extrapolated; an extrapolated position carries the last measured fix it started from, and the client judges staleness on that fix’s time.
5. **A position says whether all is well.** Its status is nominal, off-nominal or an emergency; a status that is not nominal may carry a short remark, such as a lost link or an unplanned descent.
6. **A simulated flight says so, everywhere.** Every position and every cooperative zone carries the flag. The protocol treats the flight like any other; the data client marks it wherever it shows it.
7. **A cooperative zone says when it was issued and when it will be looked at again.** A zone still current after that time is shown as unverified.
8. **An Identification holds only what is fixed for the flight**: the operator, its state and its contacts, and the aircraft. Whatever can change in flight rides with the position.

## Worked example

This example is informative. It uses the cast of [section 0](00-introduction.md#the-example-used-throughout), at 14:00. Client V asks OIS X about region XAAA, and the answer holds flight F1 and its cooperative zone CA1 ([answer](examples/sb-area-response/ois-x-one-region-kept.claims.json)); vector TV-AQ-018 is this query and its answer.

| Field of F1’s position | Value | What Client V reads |
| --- | --- | --- |
| `simulated` | `false` | A craft is flying this flight |
| `timestamp` | `2026-11-02T13:59:40Z` | Measured 20 s before the answer |
| `freshness_s` | `60` | Fresh: 20 s is within 60 s |
| `operational_status` | `nominal` | The flight goes as planned |
| `position.alt`, `position.pressure_altitude` | `18000`, `17850` | 18,000 m above the ellipsoid, and a pressure altitude of 17,850 m |
| `position.accuracy_h_m`, `position.accuracy_v_m` | `50`, `30` | The true point is within 50 m, and the true altitude within 30 m, with 95 % probability |
| `position.extrapolated` | `false` | A measurement, so no last fix is given |
| `track`, `ground_speed`, `vertical_speed` | `90`, `15`, `0` | Drifting east at 15 m/s, level |

Cooperative zone CA1 was issued at 11:00, runs from 12:00 to 18:00 between 15,000 m and 22,000 m of pressure altitude, is `current`, is `declared` by its operator, and will next be looked at at 15:00. Client V shows it as it stands.

**What changes the reading.** Each row changes one thing.

| What changes | What Client V does |
| --- | --- |
| Flight F4, of Operator B, was last measured at 13:48 and expects 120 s | Shows F4 stale, 12 minutes old |
| OIS X extrapolates F1 to 14:00 from a fix of 13:40, with `freshness_s` of 60 | Shows F1 at the extrapolated point and stale, 20 minutes old, since the measured time is the last fix’s |
| F1’s status is `off_nominal`, with the remark “command link lost since 13:52” | Shows F1 off-nominal, with the remark |
| F1’s status is `emergency`, with the remark “uncontrolled descent” | Shows F1 in emergency, with the remark, and may raise an alarm on the value alone |
| F1’s status is a value Client V does not know | Shows F1 off-nominal |
| F1 and CA1 are marked simulated | Shows both, marked as simulated |
| It is 15:10, and CA1 is still current with its next look at 15:00 | Shows CA1 as unverified |
| F1’s position lacks its `simulated` flag | Drops F1 as an anomaly, and reports it to OIS X |

## Requirements

### Every payload

**SB-1600** A sender SHALL give, in the `schema_version` of every Position, CooperativeZone and Identification, the version of the payload formats it follows, `0.4` in V0.\
*Source: DF-9; decision 0068* · *Verified by: not testable by vector (the schema checks the form of the version, and no rule reads its value in V0)*

**SB-1601** A sender SHALL write every time of a payload in RFC 3339, in UTC with the suffix `Z`, to the whole second.\
*Source: DF-5; decision 0068* · *Verified by: TV-AQ-209*

**SB-1602** A sender SHALL give lengths and altitudes in metres, speeds in metres per second, directions in degrees clockwise from true north, and coordinates in decimal degrees on WGS-84.\
*Source: DF-5; decision 0068* · *Verified by: not testable by vector (a unit is not visible in a number)*

**SB-1603** A sender SHALL NOT send, in V0, the reserved names `source_signature` in a Position and `det` in an Identification.\
*Source: DF-6, BV-7; decision 0068* · *Verified by: not testable by vector (an absence; a receiver ignores a field it does not know)*

A receiver ignores a field it does not know in a payload, as in every message (SB-1303). A payload that fails its schema is dropped as an anomaly, the rest of the answer being kept (SB-0695, SB-0742).

### The position

**SB-1610** The OIS SHALL give, in a position’s `timestamp`, the time at which the position given was true: the time it was measured or, for an extrapolated position, the time it is estimated for.\
*Source: RS-3, SD11-2; decision 0068* · *Verified by: not testable by vector (the OIS’s knowledge of its fleet)*

**SB-1611** The OIS SHALL give, with a position it extrapolated and with no other, the last measured fix it started from, in `last_fix`: its time, its point and its two altitudes.\
*Source: RS-3; decision 0068* · *Verified by: TV-AQ-210, TV-AQ-211*

**SB-1612** A data client SHALL take, as a flight’s measured time, the time of its last fix when its position is extrapolated, and the position’s `timestamp` otherwise.\
*Source: RS-3, SD11-2; decision 0068* · *Verified by: not testable by vector (display)*

**SB-1613** The OIS SHALL give a position’s `alt` as the height above the WGS-84 ellipsoid, and its `pressure_altitude` as the pressure altitude on the standard pressure of 1013.25 hPa.\
*Source: DF-2, DF-5; decision 0061, 0068* · *Verified by: not testable by vector (a reference is not visible in a number)*

**SB-1614** The OIS SHALL give, in `accuracy_h_m` and `accuracy_v_m`, bounds that hold the true point and the true geometric altitude with 95 % probability, for an extrapolated position as for a measured one.\
*Source: DF-2, RS-3; decision 0068* · *Verified by: not testable by vector (the OIS’s knowledge of its fleet)*

**SB-1615** The OIS SHALL give a position’s `operational_status` as `nominal` while the flight goes as its operator plans, as `emergency` while its operator declares an emergency, and as `off_nominal` otherwise.\
*Source: DF-2, SD7-7; decision 0068* · *Verified by: not testable by vector (the OIS’s knowledge of its fleet)*

**SB-1616** A data client SHALL read an `operational_status` it does not know as `off_nominal`, and keep the flight.\
*Source: DF-2; decision 0068* · *Verified by: TV-AQ-213*

**SB-1617** The OIS MAY give, with an `operational_status` other than `nominal` and with no other, a remark of at most 200 characters (P-51) for people to read, in `status_remark`.\
*Source: SD7-7; decision 0068* · *Verified by: TV-AQ-212, TV-AQ-214*

**SB-1618** The OIS SHALL give `track` as the direction of travel over the ground, `ground_speed` as the speed over the ground, and `vertical_speed` as positive when the craft climbs.\
*Source: DF-2; decision 0068* · *Verified by: not testable by vector (the OIS’s knowledge of its fleet)*

**SB-1619** The OIS MAY give, in `heading`, the direction in which the craft points, for a craft that can point one way and travel another.\
*Source: DF-2; decision 0068* · *Verified by: not testable by vector (a permission)*

**SB-1620** The OIS SHOULD give, in `squawk`, the transponder code a craft that carries a transponder is set to.\
*Source: SD7-7; decision 0068* · *Verified by: not testable by vector (the OIS’s knowledge of its fleet)*

The area tests of [section 6](06-area-query.md) run on the position given, and never on the last fix, which is for people to read. An OIS that extrapolates still returns the flight until its operator ends it (SB-0676), and widens the accuracy as time passes (SB-0677). The expected minimum freshness, `freshness_s`, is in every position, whether or not the check-in gave the operator a default (SB-0545).

### Simulated flights

**SB-1630** The OIS SHALL set `simulated` to true in every position and every cooperative zone of a flight that no craft is flying, and to false in every other.\
*Source: decision 0068* · *Verified by: TV-AQ-208, TV-AQ-215*

**SB-1631** The OIS SHALL NOT change whether a flight is simulated while the flight lasts.\
*Source: decision 0068* · *Verified by: not testable by vector (behaviour over time)*

**SB-1632** The OIS SHALL NOT name a simulated flight and a flight that is not simulated in the same cooperative zone.\
*Source: decision 0068* · *Verified by: not testable by vector (the OIS’s knowledge of its fleet)*

**SB-1633** The OIS SHALL apply every rule of this specification to a simulated flight and its cooperative zones as to any other.\
*Source: decision 0068* · *Verified by: TV-AQ-215*

**SB-1634** A data client SHALL mark a simulated flight or cooperative zone as simulated wherever it shows it, and wherever it passes it on.\
*Source: decision 0068* · *Verified by: not testable by vector (display)*

A simulated flight is not a test system. A test instance has synthetic flights in a test region under a test trust anchor (SB-1330), so nothing it sends verifies on a live system; its flights are simulated too, and say so. The flag also covers a made-up flight on a system whose identities are real: it triggers a check-in, passes the gates and is identified like any other, and only the marking tells it apart.

### The cooperative zone

**SB-1640** The OIS SHALL give, in `issued_at`, the time at which the operator issued the cooperative zone.\
*Source: SD11-9; decision 0068* · *Verified by: not testable by vector (the OIS’s knowledge of its fleet)*

**SB-1641** The OIS SHALL give, in `next_recompute_at`, the time of the operator’s next computation that may change the cooperative zone, and move that time forward on the same zone when a computation leaves the zone as it is.\
*Source: SD11-9; decision 0068* · *Verified by: TV-AQ-217*

**SB-1642** A data client SHALL show as unverified a current cooperative zone whose `next_recompute_at` has passed.\
*Source: SD11-9; decision 0068* · *Verified by: not testable by vector (display)*

**SB-1643** The OIS SHALL give the `approval_status` of every cooperative zone as `declared`.\
*Source: BV-2; decision 0018, 0068* · *Verified by: not testable by vector (no rule reads the value in V0)*

**SB-1644** The OIS SHALL give a cooperative zone at most 500 flights (P-49) and an outline of at most 100 vertices (P-50).\
*Source: DF-2, DF-3; decision 0068* · *Verified by: TV-AQ-216*

A cooperative zone never changes once issued: a change is a new zone with a new ID, and the operator supersedes the old one, which an area query returns as superseded until its end time (SB-5612). The time of the next computation is the one field that moves on a zone that stands. The floor and the ceiling are barometric altitudes (SB-5622), in the altitude object the authorizations use, and the outline is a polygon; V0 has no circle, so a circle is sent as a polygon drawn around it. A receiver reads the approval status as a statement of the operator, never as an approval (SB-1500).

### The identification

**SB-1650** The OIS SHALL give, in an Identification, the operator’s legal name, the state in which the operator has its principal place of business, and at most 4 contacts (P-52), at least one of which, of the role `operations_24x7`, answers at any hour.\
*Source: SD7-4, SD7-7; decision 0068* · *Verified by: TV-ID-075*

**SB-1651** The OIS SHALL give, in an Identification’s aircraft part, a serial number, a registration mark, or both.\
*Source: SD7-4; decision 0014, 0068* · *Verified by: TV-ID-076*

**SB-1652** The OIS SHALL NOT put in an Identification anything that can change while the flight lasts.\
*Source: SD7-7; decision 0068* · *Verified by: not testable by vector (the OIS’s knowledge of its fleet)*

When the aircraft part is given is section 7’s rule: for a flight, and for a cooperative zone of one flight (SB-0732, SB-0733). An Identification names no flight and no cooperative zone: the result that carries it does. The aircraft’s description is free text; the payloads hold no list of aircraft types.

## Messages

This section adds no message. Each payload has a schema, and rides in the message named.

| Payload | Schema | Carried by | Example |
| --- | --- | --- | --- |
| Position | [`position.json`](schemas/payloads/position.json) | Each flight of an area answer | [area answer](examples/sb-area-response/ois-x-one-region-kept.claims.json) |
| CooperativeZone | [`cooperative-zone.json`](schemas/payloads/cooperative-zone.json) | Each cooperative zone of an area answer | [area answer](examples/sb-area-response/ois-x-one-region-kept.claims.json) |
| Identification | [`identification.json`](schemas/payloads/identification.json) | Each identified result of an identification answer | [identification answer](examples/sb-id-response/ois-x-identified.claims.json) |
| Geometry | [`geometry.json`](schemas/payloads/geometry.json) | Requests, authorizations, cooperative zones and the boundary-map file | [area query](examples/sb-area-query/) |
| RegionRef | [`region-ref.json`](schemas/payloads/region-ref.json) | Requests, authorizations, lists and warnings | [area query](examples/sb-area-query/) |

The definitions the payloads share, a time, a state code, a contact and the format version, are in [`common.json`](schemas/payloads/common.json).

### The fields of a position

| Field | Required | Meaning |
| --- | --- | --- |
| `schema_version` | Yes | The format version |
| `flight_id` | Yes | The flight, from launch to landing |
| `operator_id` | Yes | The flight’s operator, by its participant ID |
| `simulated` | Yes | Whether no craft is flying this flight |
| `timestamp` | Yes | When the position given was true |
| `freshness_s` | Yes | The expected minimum freshness, in seconds |
| `operational_status` | Yes | `nominal`, `off_nominal` or `emergency` |
| `status_remark` | No | What is not nominal, for people to read; never with `nominal` |
| `position.lat`, `position.lng` | Yes | The point, in degrees |
| `position.alt` | Yes | Geometric altitude, in metres |
| `position.pressure_altitude` | Yes | Barometric altitude, in metres |
| `position.accuracy_h_m`, `position.accuracy_v_m` | Yes | The 95 % bounds of the point and of the geometric altitude, in metres |
| `position.pressure_altitude_accuracy_m` | No | The 95 % bound of the barometric altitude, in metres |
| `position.extrapolated` | Yes | Whether the position is projected from an older fix |
| `last_fix` | With an extrapolated position | The last measured fix: `time`, `lat`, `lng`, `alt`, `pressure_altitude` and, when known, its two accuracies |
| `track` | Yes | Direction of travel over the ground |
| `heading` | No | Where the craft points |
| `ground_speed` | Yes | Speed over the ground |
| `speed_accuracy_mps` | No | The 95 % bound of the horizontal velocity |
| `vertical_speed` | Yes | Positive up |
| `vertical_speed_accuracy_mps` | No | The 95 % bound of the vertical speed |
| `squawk` | No | The transponder code, four octal digits |

### The fields of a cooperative zone

| Field | Required | Meaning |
| --- | --- | --- |
| `schema_version` | Yes | The format version |
| `zone_id` | Yes | The zone; new for every change |
| `operator_id` | Yes | The operator whose flights the zone covers |
| `flight_ids` | Yes | The flights the zone covers |
| `simulated` | Yes | Whether those flights are simulated |
| `volume.outline_polygon` | Yes | The footprint |
| `volume.altitude_lower`, `volume.altitude_upper` | Yes | The floor and the ceiling, barometric |
| `volume.time_start`, `volume.time_end` | Yes | The window |
| `issued_at` | Yes | When the operator issued the zone |
| `approval_status` | Yes | `declared` |
| `state` | Yes | `current` or `superseded` |
| `superseded_at` | With a superseded zone | When the operator superseded it |
| `next_recompute_at` | Yes | When the operator will next look at the zone |

### The fields of an identification

| Field | Required | Meaning |
| --- | --- | --- |
| `schema_version` | Yes | The format version |
| `operator.operator_id` | Yes | The operator, by its participant ID |
| `operator.name` | Yes | Its legal name |
| `operator.state_of_operator` | Yes | The state of its principal place of business, by ISO 3166-1 alpha-2 code |
| `operator.contacts` | Yes | Up to 4, each a `role` with a `phone`, an `email` or both; one of the role `operations_24x7` |
| `aircraft.serial_number`, `aircraft.registration` | One at least, in an aircraft part | The airframe’s serial number, and its registration mark where a state registers it |
| `aircraft.description` | No | The craft, for people to read |
| `aircraft.icao_address` | No | The ICAO 24-bit address, six hexadecimal digits |
| `launch_state` | No | The state the flight was launched from |
| `call_sign` | No | Where one is assigned |
| `operator_reference` | No | The operator’s own name for the mission, which people can say on the phone |

## Errors

This section adds no code. A payload that fails its schema is an anomaly of that flight, cooperative zone or result, with the reason `payload`, and may lead to a fault report ([section 9](09-errors.md)).

## Rationale

- **Names from the standards the readers know.** The fields follow ASTM F3411 for a position and ASTM F3548 for a volume wherever nothing needs to change, so that a system built for either maps one field to one field. A time is a string for the same reason (DF-2, DF-5; decision 0068).
- **A pressure altitude is a length.** Air traffic control separates on flight levels, which are pressure altitudes; a pressure would have every OIS and every client convert it through the standard atmosphere, and the altitude tests compare metres as they stand (decision 0061, 0068).
- **A number for accuracy, not a category.** An extrapolated position at altitude can be kilometres off, beyond the categories of the standards; a category can still be derived from the number (DF-2).
- **Three values and a remark.** V0 says whether a flight goes as planned, sets an emergency apart so that a client can raise an alarm on the value alone, and lets the operator say the rest in its own words. A list of reasons and a flight phase wait for a later version, which can add them without a break, since a client reads an unknown value as off-nominal (decision 0068).
- **The last fix travels with an extrapolated position.** A controller sees both where the craft was last seen and where its operator thinks it is; and staleness is judged on the measurement, or an OIS that extrapolates at every poll would never show a silent flight as stale (RS-3; decision 0068).
- **Open lists, open objects.** A data client drops a flight whose payload fails its schema. A closed list would make every V0 client drop a flight the day a version adds a value, so the schemas close nothing a later version may extend (decision 0068).
- **Simulated flights are marked, not hidden.** A demonstration shows made-up flights beside real ones. Marking each one lets the whole protocol be shown on them; the risk is on the other side, a real flight marked simulated, so the flag is fixed for the flight’s life and the client marks, never filters (decision 0068).
- **No flight or zone ID in an Identification.** The result that carries it names the ID, and two names for one thing can disagree (decision 0068).

## Design rules kept informative

The design gives the payloads no numbered rule of its own: its brief for them is its Appendix A, which this section and its schemas replace. The rules about the split between the protocol and the payloads are section 1’s, and the rules about what the payloads reserve are section 15’s.
