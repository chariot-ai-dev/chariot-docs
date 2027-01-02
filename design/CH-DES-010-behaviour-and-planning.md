# Behaviour rules, permission to drive, planner and last check

| Control | Value |
|---|---|
| ID / revision | CH-DES-010 / 0.1 · 2027-01-02 |
| Owner / scope | Chariot engineering / how the decision what to do becomes a wheel command on the board |
| Status | Proposed target design. The behaviour itself is tried in the simulated cockpit; none of this structure is built in the product |

It answers findings D-1 to D-11 and B-1 to B-10 of [CH-ARC-004](../architecture/CH-ARC-004-architecture-review-2027-01.md). It extends [CH-DES-001](CH-DES-001-vehicle-and-motion-control.md). Work packages: [CH-PLN-001](../plan/CH-PLN-001-work-plan-and-milestones.md).

## The chain

```mermaid
flowchart LR
  subgraph In["What is known"]
    G["Ground map + tracks<br/>(CH-DES-008)"]
    NF["Near-field sensors<br/>(CH-DES-009)"]
    M["Drawn map, position"]
    J["Stick, radio, controller state"]
    W["Wishes: touch, voice"]
  end
  G --> FA["Facts adapter<br/>metres → words, with hysteresis"]
  M --> FA
  J --> FA
  W --> FA
  FA --> R["Rules<br/>one composition"]
  R -->|"permission to drive<br/>expires in 0.5 s"| PL["Planner<br/>generated C solver"]
  G --> PL
  PL -->|"path + speed, and a way to stop"| C["Follower"]
  C --> LC["Last check<br/>own process, own code"]
  G --> LC
  NF --> LC
  LC --> A["Arbiter"]
  J --> A
  A --> V["Connector"] --> RT["Controller on the R5F<br/>stick and radio first, drops old setpoints, brake"]
```

| Part | Decides | Rate | Language |
|---|---|---|---|
| Facts adapter | which words are true now | 10 per second | C++ |
| Rules | what to do | 2 to 10 per second | Metis rules |
| Planner | the way and the speed | 10 per second, with a deadline | C generated from the model |
| Follower | wheel speeds along the path | 50 per second | C++, as today |
| Last check | may this command pass | 50 per second | C++ |
| Arbiter, connector | who has the chair; freshness | as today | C++ |
| Controller | final say | | firmware |

## Facts adapter

Today three simulation hosts each turn the world into facts, and each holds thresholds, hysteresis and latches of its own. The chair needs a fourth. **One adapter replaces them all** and is the only place where metres become words.

- Reads the ground map, the tracks, the near-field sensors, the drawn map, the controller state and the wishes.
- Writes the facts the rules read: room beside the chair per side and kind (`ok`, `close`, `too_close`, `critical`), person close or gone, group ahead, way free, stream and gap, place seen and fits, a person drives, may start.
- Takes every number from one table (see below).
- Holds hysteresis, latching and "used once" in tested code, with a written contract per fact: who produces it, how old it may be, what is true when its source is missing. **A missing source never yields the friendly word.**
- The simulators feed the same adapter with their truth instead of making facts themselves. Then a result in simulation is a result of the product's adapter.

## One composition of rules

Today four domains are composed and three run alone, glued by cockpit code. Target: **all domains in one composition,** so that every conflict is decided by the rules.

| Priority | Domain | Task |
|---|---|---|
| 1 | the person's stop and take-over | ends everything; only this cancels a goal |
| 2 | safe distance to traffic (the car's rules, included by name) | on a road and at its edge |
| 3 | on and off: start, reach, hand over | never onto a road; hand over before a crossing |
| 4 | parking | look, ask, park; holds the chair while it manoeuvres |
| 5 | people: slow, creep, wait, yield, detour | |
| 6 | streams of people: join, follow, leave, change | lets the chair move in a crowd instead of standing |
| 7 | the way: go on along the sidewalk, choose at a fork, speed wish | a chair domain for the sidewalk |
| 8 | the car's road planner | only on a road, taken there by hand (CH-REQ-24) |

A higher domain pre-empts a lower one and the goal is kept. Spoken or touched wishes enter as facts and hold no priority of their own.

**A chair domain for the way.** On a sidewalk the car's planner needs about sixty readings of a road that must be made up, and a missing one can let the chair speed up. The chair gets a small domain of its own for the sidewalk. The car's domains stay included, unchanged, for the road and its edge. This is a proposal to the keepers of the road rules; their table of same, parameter, added and left out stays the proof that nothing drifted.

**One way to slow for a person.** The room beside the chair (bands) is the only source. The second path is removed.

**Commands are a typed list,** not names of rules: go on, slow, creep, wait, yield, detour left or right, back up, join, follow, leave, park step, hand over with a reason, stop.

## Where the rules run

| Step | Runtime | For |
|---|---|---|
| Now | the Metis agent's Python runtime as one supervised process on the board, one image, no compiler at run time | hardware in the loop and the bench |
| Before a person rides | a compiled runtime without Python, or proof that the Python process cannot hold up anything that stops the chair | asked of the keepers of Metis |

This is acceptable because the rules are not the layer that keeps a person safe: their permission expires, and the last check and the controller stand behind them. A rule process that hangs means the chair stops within half a second.

## Permission to drive

The one message from the rules to motion. It replaces the car's behaviour message for the chair.

| Field | Meaning |
|---|---|
| command | one of the typed list |
| goal | a point or place, a side at the next fork, or a stream to follow |
| speed limit | the most the planner may use now |
| side preference and room | which side to pass, how much room the rules ask for (as a band) |
| reason | for the display and the voice: why it waits, why it hands over |
| made at, valid for | the board's clock; at most 0.5 s |
| generation | rises with every new goal; an older one is refused |

Without a fresh permission the planner plans a stop. A restart of any process gives no permission (CH-REQ-02).

## Planner

The product has none today; the path node plays fixed figures. Target: **one planner, the generated C solver, used in every simulation and on the board.** Python is for developing its model only.

- **Input:** pose and speed, the cost of the ground around the chair, the predicted tracks with their uncertainty, the permission.
- **Output:** a path with speeds for the next seconds, **and always a second one that stops,** which the follower takes when the first is late or refused.
- **Model:** the chair as a car with rear steering by wheel speeds (CH-REQ-21); limits from the one table.
- **People:** each predicted as going on, left, right or stopping; the plan must be good against each, as in the cockpit.
- **Manoeuvres** (tight corner, parking): the search that finds a car's manoeuvre gives the first guess; the solver smooths it.
- **Deadline:** a result later than 100 ms is not used; the stop path is. The time of every solve is recorded.
- **Order of work:** the cockpit's Python planner is the reference. The C solver must arrive in the same hall runs before it replaces it.

## Last check

A process of its own beside the follower, sharing no code with the rules or the planner.

- **Reads** the ground map, the tracks and the near-field sensors directly, and the command that is about to leave.
- **Computes** the stopping way of the swept outline from the measured braking and the command's age.
- **Refuses** a command whose stopping way touches a road, unknown ground or a person's predicted place, and sends the stop instead.
- **By hand it only warns** (CH-REQ-15).
- **Is tested alone** with random worlds, as the Python version is today, and against it.

It uses the raw map, not the facts. So a fault in the adapter or the rules cannot also blind the check.

## One table of numbers

Today the same quantity has several values (five for braking). Target: one file in chariot-device beside the geometry, and every program reads a generated copy.

| Quantity | Value today in the owner's decisions | Other values found |
|---|---|---|
| Speed limit | 1.5 m/s | 1.2 in one text |
| Start speed in self-driving | 0.8 m/s | |
| Slow and creep speed | 0.5 and 0.2 m/s | only in the cockpit |
| Distances to people, road, things | 0.30 / 0.20 / 0.10 m | 0.8 and 0.3 in the cockpit's planner; 0.6 before any obstacle in the path node |
| Braking assumed | 1.0 m/s² and 0.1 s | 0.7, 0.9, 2.5 |
| Turning rate | to be set | 0.7, 1.0, 1.5 rad/s |
| Wheelbase of the car model | 0.570 m measured | 0.600 |
| Parking brake after standing | 5 s | in three places |
| Age that ends driving | 300 ms | in five places, one of them 320 |
| Safety box | 0.95 / 0.25 / 0.45 m | |

Braking and turning become real numbers only when measured on the chair. Until then the table says "assumed".

## Arbiter and controller

| Change | Why |
|---|---|
| The arbiter reads the parking brake and the connector's events by name | today a brake that the controller closes looks like an unexplained stop |
| The path node refuses a map or a pose that is too old | CH-REQ-06 |
| A common fault handler: one camera lost → defensive; all lost → stop | CH-REQ-13 |
| A message from the stick to Linux: button, stick, who drives | the rules and the lamps need it |
| Controller: lock the commit with the 300 ms stop and the brake latch; add the speed limit; refuse setpoints from before a reconnect | CH-REQ-02, CH-REQ-16. Needs review, then the owner's word before it is written to a board |
| Stick firmware and receiver: the one-button rule | CH-REQ-11 |
| Cruise settings of the controller | in simulation the chair overshoots its stop by 1.3 m with the defaults and by 0.12 m with fitted ones |

## Tests

| Level | What | Passes when |
|---|---|---|
| Rules alone | every domain, then the composition: parking while people pass, a stream that crosses a road edge, a wish during a manoeuvre | records identical on replay; no case where two domains command at once |
| Adapter | each fact against drawn worlds, with missing and old sources | a missing source never gives the friendly word |
| Planner | the six test levels of [CH-VV-001](../verification/CH-VV-001-verification-strategy.md) with the C solver | as the Python reference, within the deadline |
| Last check | random worlds, against the Python check | no command passes that the reference refuses |
| Together | the product's processes drive the simulated chair in CARLA and in the crowd hall | the cockpit's numbers with product code |
| On the board | the same, hardware in the loop | within the time limits |

## Open

- A compiled runtime for the rules.
- Whether the chair's own sidewalk domain is accepted by the keepers of the road rules.
- Dense crowds: whether the stream rules end the standing.
- Full control by hand for a person in the real chair is decided only for the simulation.
- Braking, turning and the stopping distance of the real chair.
