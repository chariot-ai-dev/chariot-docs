# Phone side and link service: what exists, what is built, in which order

| Control | Value |
|---|---|
| ID / revision | CH-DES-011 / 0.1 · 2027-01-02 |
| Owner / scope | Chariot engineering · technical document for the builders of both sides |
| Reads with | [CH-REQ-002](../requirements/CH-REQ-002-phone-application.md) what is wanted · [CH-DES-007](CH-DES-007-phone-and-nina.md) the design · [CH-IF-002](../interfaces/CH-IF-002-phone-link.md) the protocol, which wins in a conflict |
| Status | Plan. The column "State" says what has been run and where |

## Rules that do not move

1. No new application: Nina Pocket with two WASM plugins, **Chariot** and **Navigation**.
2. What a plugin lacks is added to the application in a general way, for any plugin. Nothing in the application is named after the chair.
3. One vocabulary, `chair_link`. Everything that maps words is generated from it.
4. The phone has no safety role. No word arms, releases the brake or sets a speed.
5. A spoken "go" works in simulation only; the switch is on the chair.
6. The application as shipped is GPL-3.0; the chair's software stays Apache-2.0. No code of Nina Live is copied into the chair.

## What exists and is taken over

| Need | Taken from | State | To change |
|---|---|---|---|
| Talk, tasks, plugins, cards | Nina Pocket, Nina Live, FSTTM Live | runs on phones and a tablet | see "general facilities" |
| Encrypted stream a plugin opens by name | Nina Live: `service://` with length framing and Noise | run on a computer against the chair's transport | follow Noise revision 34 on this link; the other messenger keeps its variant |
| USB accessory on the phone | Nina Pocket: accessory holder | written; no phone has met a real accessory host | first test with a cable |
| Chair's transport | chariot-intent `service/link`: handshake, records' carrier, TCP for development, accessory host | tests pass, run against Nina Live's code over TCP; the USB part only against a stand-in | records instead of provisional lines; Bazel build |
| Wishes | chariot-intent: task rules and intent card | work in the simulated cockpit by word and touch | generated from `chair_link` |
| Egg and views | chariot-hmi: surround engine; cockpit page | work for the simulated chair, server in Python | C++ display service on the board; page as a plugin card |
| Faults | the car's fault contract in Nina's narratives, its rules for weight and "told once" | shown in an emulator with made-up faults | the chair's systems as classes; same rules |
| Maps, search, router | IVX navigation plugin: map build, style, search, router interface, Valhalla | runs in an emulator and on a small computer, for cars only, under Qt | router and search built for Android; pedestrian costing with a wheelchair profile; the map drawn by the Android library of the same renderer |
| Receipts | the car's "reach" contract: asked, confirmed, refused, overtaken, not seen | written | phases of CH-IF-002 rule 6 |

## What nobody has yet

**General facilities of the application** (Nina Pocket side)

| Facility | Accepted when |
|---|---|
| Token on the local panel, per installation | another application on the phone is refused on every path |
| Typed readings of a plugin's contract into her semantic world | an undeclared word is refused; a sample past its lifetime is `unseen`; her rules, not only her model, see it |
| Page requests for pictures passed down a plugin's stream, in chunks, below everything else | a stop sent during a picture arrives within one record |
| Stop word handed to the plugin that asked for it | works in flight mode and while she speaks. The part is shared with the infotainment system: agree first |
| Hash check of a plugin's module before it is loaded | a changed module is refused |
| Location for plugins | asked once, off by default |

**Chair side** (chariot)

| Piece | Accepted when |
|---|---|
| `chair_link`: contract, generator, records for both sides | one source; both sides' build fails when it drifts |
| `link` service | every rule of CH-IF-002 has a test; killed at any moment the chair drives on |
| `display` service | egg 10 a second within its share of the computer; killed, nothing else changes |
| Pairing at the chair, and taking it back | unpaired, revoked and replayed phones are refused |
| Fake chair | the plugin's builder needs nothing else of ours |

**Ontology** (Nina's narratives, through its gate): a field for the chair, riding deeds, classes for camera, map and stick; a composition of its own beside what ships today. Draft by chariot, landing by its keeper, after 4 January.

## Order of building

Each slice is shown against the fake chair first, then against the simulated chair on the board.

| Slice | Phone side | Chair side | Shown by |
|---|---|---|---|
| 1 | Chariot plugin with a card: brake, driver, link; stop button; token on the panel | `chair_link` with these words, records, fake chair | over the debug bridge: values change, a frozen sample grows old, stop arrives in the rules' log |
| 2 | the same on the cable | accessory host on a PC, then on the board's port | plug in, pull out, plug in, restart each side; charging measured |
| 3 | typed readings; wishes by touch and word; questions and answers | `link` under the supervisor, wishes into the rules | each wish once in simulation, by both ways; replay and late wishes have no effect |
| 4 | dashboard page with pictures | `display` service | stop during pictures; weak link |
| 5 | faults, weather | fault list of the chair | each fault once; source cut; warning on, off, lost |
| 6 | Navigation plugin: map, search, wheelchair routes, GPS | route steps to forks | one town checked on foot; three crossings in simulation |

Navigation is a separate task and can start at any time; it meets Chariot only in slice 6.

## To be measured, not assumed

Delay from touch and from the word to the rules; net charging with the screen on; which port of the board is the host and its current; the egg's rate on a mid-range phone; how many kerbs and steps the map of a real town knows; wrong wishes in street noise.

## Open

1. Whom does a call for help reach, and what confirms it? (owner; not needed before slice 6)
2. How she knows that the person in the chair is speaking (APP-15). Until solved, no spoken start outside simulation.
