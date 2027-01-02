# Phone application requirements

| Control | Value |
|---|---|
| ID / revision | CH-REQ-002 / 0.2 · 2027-01-02 |
| Owner / scope | Chariot engineering · the Android application for the person in the chair, and the chair's side of its link |
| Status | First draft. "Owner" marks a direction of the project owner, "proposed" everything else. Nothing here is built |
| Parents | [CH-REQ-001](CH-REQ-001-initial-requirements.md) CH-REQ-01/03/04/05/20, NFR-02/06/07/12/15 · [ADR-001](../adr/ADR-001-personal-phone-and-nina.md) |
| Design | [CH-DES-007](../design/CH-DES-007-phone-and-nina.md), to be revised from this document |

## What the application is

There is no new application. The person in the chair uses Nina Pocket on their own phone, with two plugins: **Chariot** and **Navigation** (owner, 2027-01-02). "The application" below means Nina Pocket with these two.

Together they give this: It talks with the person, shows what the chair sees and does, takes wishes by voice and by touch, and plans a way through the town.
The plugins take over parts of the IVX infotainment system where they fit: offline maps and search, the router, and the way faults are told.

The phone is a comfort, never a part of safety. The chair drives, refuses and stops by its own rules, with the phone or without it.

## Who uses it

| Person | Needs |
|---|---|
| Person in the chair | large targets, one hand, also with a weak or unsteady hand; voice alone must be enough, and so must touch alone |
| Person who helps | sees the state, explains a fault; no driving from this application |
| Person who sets it up | pairs the phone, loads the map of a region |

## Words used

- **Wish**: what the person wants, said or touched. The chair may refuse it.
- **Question**: what the chair asks back. Only an answer to this one question counts.
- **State**: what the chair reports about itself, with its age.

## Limits that hold for every function

| ID | Requirement | Source | Pass condition |
|---|---|---|---|
| APP-01 | The phone shall have no safety role. Loss of the phone, the application, the voice service, the network or the link shall change nothing in the chair's ability to drive safely, to refuse and to stop. | Owner | Each of the five taken away during a simulated drive: no touch, no wrong stop, no new movement |
| APP-02 | No word and no touch shall release the parking brake, arm the chair, or set a speed, a steering angle or a motor value. The link shall offer no such request. | Owner | The interface has no such message. A forged one is refused and counted |
| APP-03 | Every wish shall carry a number of its own, the session, the time it was made and how long it is valid. A late, repeated, or unknown wish shall have no effect. | Proposed | Recorded wishes replayed after loss of the link and after a restart of either side: zero effects |
| APP-04 | After a lost link or a restart the application shall first read the chair's state. It shall never repeat a wish by itself. | Proposed | As APP-03 |
| APP-05 | Only a phone paired with this chair may send wishes or see pictures. Pairing needs a person at the chair. It can be taken back at the chair. The link shall be encrypted and both ends identified. | Proposed, [CH-SEC-001](../security/CH-SEC-001-security-architecture.md) | An unpaired phone, a phone taken back and another application on the same phone are refused |
| APP-06 | "Stop" shall be taken at any time, in any wording, without a question back, and on a path that does not wait for other work. The application shall say that it does not replace the button on the stick. | Owner (meaning of stop); path proposed | Stop during speech, map download and a full queue. Delay measured, see budgets |
| APP-07 | The application shall show a wish as sent, accepted, refused with the reason, carried out, or unknown. It shall never report "done" before the chair says so. | Proposed, NFR-07/15 | Each of the five states provoked once |
| APP-08 | Old data shall look old. State or picture older than its limit shall be greyed out with its age. An empty picture shall never look like free space. | Proposed, CH-REQ-03 | Stream frozen, slowed and cut |

## Voice

| ID | Requirement | Source | Pass condition |
|---|---|---|---|
| APP-10 | The person shall be able to say all wishes the chair's rules take: slower, normal, faster, left, right, straight on, stop, go, drive as usual, park and how to stand, yes, no, what is around. | Owner | Each wish in ten wordings and with background noise; count of wrong wishes reported |
| APP-11 | Voice and touch shall take the same path. The chair shall not see a difference except the origin in its record. | Proposed | Same wish by both ways, same result |
| APP-12 | When unsure, the assistant shall ask, never guess. Between stop and anything else it shall choose stop. | Owner | Set of unclear sentences |
| APP-13 | A "yes" shall count only for the question the chair asked last, and only while it is open. | Owner (consent lapses, CH-REQ-20) | Yes without a question, a late yes, a yes to an older question: no effect |
| APP-14 | The assistant shall answer why: why the chair stands, why it drives slowly, why it refused, using the reason the chair gives. It shall not invent a reason. | Proposed | Each reason of the rules provoked once in simulation |
| APP-15 | Other people speak near a chair. A wish that starts a movement shall not come from a bystander by mistake. Which way is used (button to talk, a wake word, the speaker's voice) is open. | Proposed, **open** | Recorded street and family talk without a wish: zero starting wishes |
| APP-16 | Stop, yes and no should work without the internet. | Proposed, **feasibility open** | Flight mode with the link to the chair up |
| APP-17 | A spoken "go" shall start the chair in simulation only, for now. The real chair refuses it with this reason. The setting is on the chair, not on the phone. Whether a spoken "yes" to the chair's own question counts on the real chair follows the same setting until decided. | Owner, 2027-01-02 | Real chair setting: refused with this reason; stop still works |

## Dashboard

| ID | Requirement | Source | Pass condition |
|---|---|---|---|
| APP-20 | The first page shall show the chair from above with its surround picture (the "egg"), the planned way, and people and things near it. The person can switch to the front, left, right and rear view, as on the simulated chair's dashboard today. | Owner | Against the simulated chair |
| APP-21 | It shall always show: who drives (by hand, by itself, nobody), speed, parking brake, battery, link, and the one most important message. | Proposed | Readable in daylight at arm's length |
| APP-22 | The person shall be able to touch a place to park and a way at a fork. The chair then asks. | Owner, CH-REQ-20 | As in the simulated cockpit |
| APP-23 | A large stop shall be on every page at the same place. | Proposed | One touch from every page, also during a dialogue |
| APP-24 | Without pictures the dashboard shall still work from the chair's map and state. Pictures are the first to go when the link is weak. | Proposed | Link limited step by step |
| APP-25 | The dashboard shall work without the voice service and without an account. | Owner, ADR-001 | Voice service off |

## Route planner

| ID | Requirement | Source | Pass condition |
|---|---|---|---|
| APP-30 | The person shall be able to name or touch a destination and get a way for a wheelchair: pavements, paths and crossings, not the car road. | Owner | Set of routes in one town, checked by a person |
| APP-31 | The router shall avoid steps and take into account kerb height, surface, width and slope where the map knows them. Where the map does not know, it shall say so. | Proposed | Routes around known steps; share of unknown stretches shown |
| APP-32 | Steps the chair may take are limited: 20 mm by itself, 40 mm with the person driving. The router shall use these numbers from the chair, not its own. | Owner, CH-REQ-22 | Change the value, the route changes |
| APP-33 | The route is advice. What the chair's cameras see and its rules decide always has priority. The chair shall never leave the pavement because the map says so. | Owner, CH-REQ-09 | Wrong map on purpose in simulation |
| APP-34 | The chair shall get the route as a wish: the next fork and the direction there. It hands over before a car road; the person crosses. The planner shall show each such crossing beforehand. | Owner, CH-REQ-09 | Route with three crossings |
| APP-35 | Maps, search and routing shall work without the internet for a loaded region. | Proposed | Flight mode |
| APP-36 | When the chair cannot get through, the application shall offer another way and, if the person agrees, remember the place on this phone. | Proposed | Blocked pavement in simulation |
| APP-37 | Before a start the application should compare the length of the way with the battery. | Proposed, later | Needs a measured use per kilometre |

## Faults and warnings

| ID | Requirement | Source | Pass condition |
|---|---|---|---|
| APP-40 | A fault shall be told once, in plain words, with what it means now: go on, go on carefully, have it looked at, or do not drive. Codes only on request. | Proposed, from IVX | Each fault of the chair's list once |
| APP-41 | Only the chair decides what a fault does to driving. The application explains it. | Proposed | The application has no such setting |
| APP-42 | A silent source is not a healed fault. | Proposed, from IVX | Source cut while a fault is open |
| APP-43 | The application shall pass the phone's weather warning to the chair, which then drives carefully. No rain sensor. Without the phone nothing changes. | Owner | Warning on, off, and link lost in between |
| APP-44 | A call for help from the application (to a helper or an emergency number) is wanted, but its form is open. | Proposed, **open** | To be decided |

## Privacy

| ID | Requirement | Source | Pass condition |
|---|---|---|---|
| APP-50 | Pictures of the chair's cameras shall not leave the phone and the chair. They are not stored without the person's explicit wish. | Proposed | Network record of a drive |
| APP-51 | What is sent to the voice service shall be written down and shown at the first start. Places are sent only if needed for the answer. | Proposed | Network record |
| APP-52 | Speech shall not be recorded by default. | Proposed, owner decision open | Files after a drive |

## Budgets

The values are goals to design against, not limits that have been measured.

| Measure | Goal |
|---|---|
| Touch on stop until the chair's rules have it | 150 ms |
| Spoken "stop", end of the word until the chair's rules have it | 700 ms, without the internet |
| Other wishes, end of speech until the chair's answer | 2 s |
| Age of the state on the page | 300 ms, old from 1 s |
| Egg | 10 pictures a second or more, old from 500 ms |
| Load on the chair's computer for picture and link | not more than a tenth of one core besides the picture's own unit |
| Use of the phone | the cable must charge it faster than the application drains it, screen on |

## Out of scope for the first version

Driving from the phone, crossing car roads by itself, several users, a second phone, an iPhone, and a doctor's or care service's access.

## Open questions

1. APP-15: how does the assistant know that the person in the chair is speaking?
2. APP-16: is there a small recogniser for a few words that runs on the phone?
4. APP-31: how complete are kerbs, steps and surfaces in the map of a real town?
5. APP-44: what should a call for help do?
6. Decided by the owner, 2027-01-02: the phone is connected by a USB cable, which charges it and carries the link (TCP with TLS). Open below it: how the link comes up without the rider switching anything on.
7. Decided by the owner, 2027-01-02: the application as shipped is GPL-3.0, because it contains Nina Live. The chair's own software, which the application only reaches over the link, stays Apache-2.0.
