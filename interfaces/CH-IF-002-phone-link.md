# Phone link specification

| Control | Value |
|---|---|
| ID / revision | CH-IF-002 / 0.6 · 2027-01-02 |
| Owner / scope | Chariot engineering · the link between the phone application and the chair: vocabulary, frames, the service on the chair, the plugin on the phone |
| Status | Draft for review. Nothing is built. It replaces the proposals IF-24 and IF-25 of [CH-IF-001](CH-IF-001-interface-baseline.md) when accepted |
| Requirements | [CH-REQ-002](../requirements/CH-REQ-002-phone-application.md) |

## Decision in short

There is no new application: the phone side is Nina Pocket with two plugins, **Chariot** and **Navigation**. The Chariot plugin (below also "the wheelchair plugin") speaks to the chair. The chair runs a **link service**. The two exchange **facts in one shared vocabulary**, so each side keeps its own semantic world and its own rules, and both speak the same words.

```mermaid
flowchart LR
  subgraph Phone["Phone · Nina Pocket"]
    R1["Her rules"] <--> W1["Her semantic world"]
    W1 <--> P["Wheelchair plugin"]
    P --- D["Dashboard page"]
  end
  subgraph Chair["Chair · Linux side"]
    L["Link service"] <--> W2["Chair's facts"]
    W2 <--> R2["Chair's rules"]
    S["Display service"]
  end
  P <-->|"facts and wishes, one vocabulary"| L
  S -->|"pictures"| D
  V[("chair_link vocabulary")] -.-> P
  V -.-> L
```

## Why this form: three ways to connect rules on two machines

| | A. One image, transport ports | B. Own message protocol | C. Shared vocabulary, two worlds |
|---|---|---|---|
| What crosses | atoms of one linked image | messages with names of their own | atoms of one interface package |
| Vocabulary | one, by construction | two, mapped by hand: they drift | one, declared once, checked on both sides |
| Update of phone and chair | always together: both must load the same image | free | free while the vocabulary's version is the same |
| A lost link | the waiting side reports `stuck` | own rule | every reading falls to "unseen" |
| Translation | none | in rules and code, twice | in runtime code, from one generated table |
| Exists today | the line format and a two-process proof on one machine; not on a phone, not in C++ | nothing | her plugin ports and world contracts exist; the link is new |

**C is chosen.** A is the language's own answer, but it binds two products into one image and one rhythm: the phone's image changes with every plugin, and the chair's rules must never wait for a phone. B is what the first draft of the design had, and it would give two ontologies.

C keeps the door open for A: the frames below are the transport lines of the language's image and link proposal, with three additions (identity, age, a receipt). When transport ports exist on a phone, the carrier can change and the vocabulary stays.

## The vocabulary

One interface package, `chair_link`, is the only place where a word that crosses is declared. It has a version and a hash.

- **Home:** chariot-intent, beside the rules that already use these words. The phone plugin takes it by pinned hash.
- **Form:** type and predicate declarations in the rule language, and one contract file with, for each reading: its family of words and its oldest allowed age.
- **Generated from it:** the table for the chair's service (C++), the table for the plugin, and the plugin's port onto Nina's ontology. Nobody writes a word twice.
- **Checked:** at build time on both sides, and in the handshake.

The words are the chair's own, as its rules have them today.

**Readings, chair to phone**

| Reading | Words |
|---|---|
| `drives(who)` | person, self, nobody |
| `brake(b)` | set, released |
| `pace(p)` | stand, creep, slow, free |
| `may_start` / `no_start(end)` | end: crossing, road, unknown, over_edge, no_room, near, lost, person, stop |
| `leg_end(end)` | as above |
| `margin(side, kind, band)` | left, right · road, object, person · ok, close, too_close, critical |
| `asks(number, what)` | start, park(spot, stand, room), way |
| `weather(w)` | fair, careful |

**Unknown is never a statement about the world.** When the link is lost or a reading is too old, the phone holds it as `unseen`, and nothing else. It does not say "critical", "lost" or "fair" for something nobody saw. Inside the chair, its own rules still take what they cannot see as the worst case.

A band of numbers may cross as a word (battery: full, half, low, empty). A number itself never crosses as a fact.

**Faults** use the fault contract of the infotainment system whole, per system and never per code:
`came(system, weight, drive)`, `worse(system, drive)`, `back(system)`, `cleared(system)`, `silent(system)`, `check(system)`.
Weight says when it may be said: now, parked, note. Drive says what it means: on, carefully, stop, unknown. A silent source clears nothing.
The systems are classes of her ontology: braking, traction_battery, power_unit, vehicle_network. Cameras, map and stick have no class yet; each is proposed with its parent.

**Wishes, phone to chair.** They are the intents the chair's rules already take:
`go_on`, `resume_plan`, `set_pace(pace)`, `turn_at(way)`, `park_at(spot, stand)`, `agree`, `never_mind`, `goal(dest)`, `careful(until)`. The stop is not among them: it has its own frame.

The words for pace and direction are the ones her ontology already has for a driving wish. The chair gets no second set.

**One question.** Only the chair asks. The assistant carries the question and the answer. `agree` and `never_mind` name the number of the open question; without it, or for an older question, they are refused.

**Who wishes.** The paired phone is the rider's, by rule: pairing is done by the rider at the chair, and there is one phone. A helper's phone is not in the first version. If it comes, the wish carries a role and the chair's rules decide.

No wish arms, releases the brake or sets a speed. The vocabulary has no such word, so no frame can carry one.

**How the words reach Nina.** The plugin's port says what each verb and reading is in her ontology. Her ontology has no class for riding yet; it gets a field for the chair and a contract, as a composition of their own beside what she ships today. Every wish but the stop is marked "ask": the chair asks, a person agrees. That change goes through her ontology's own gate. A route step takes the form her wayfinding field already has.

## Frames

Text lines over one connection. Each frame begins with a letter and ends with a line holding one dot.

| Frame | Direction | Content |
|---|---|---|
| `H` | both, first | protocol version, vocabulary hash, chair identity, boot number of the chair, session number |
| `S` | chair → phone | sequence number, chair time, then `+ atom` and `- atom` lines: what became true and what ended. The first `S` after `H` is the whole state |
| `X` | phone → chair | stop. Nothing else in it |
| `C` | phone → chair | wish number, chair time when made, valid for how long, the question it answers if any, then one atom line |
| `R` | chair → phone | wish number and one of: asked, refused with the reason, confirmed, overtaken, not_seen |
| `F` | chair → phone | figures for the page only: speed, battery, pose, the planned way, people near. Never read by rules |
| `T` | both | clock question and answer, so the phone can state ages in chair time |

Rules of the frames:

1. **Handshake.** A vocabulary hash that differs is told in words: which side is older. Then only `F` frames flow: the page shows, and no wish is taken but the stop.
2. **Copies.** A reading is a copy. Each side's rules read it at their own next tick. Nothing waits for the other side.
3. **Age.** A wish is dead after its time. The chair judges that with its own clock.
4. **Once.** Wish numbers only grow within a pairing. The chair keeps the last one across restarts and refuses anything not newer.
5. **Receipts.** `confirmed` comes from what the chair then does, never from the echo of the wish. After `not_seen` the phone reads the state again and asks the person; it never sends the wish again by itself.
6. **Silence.** Two seconds without `S`: the phone sets every reading to `unseen` and shows the link as lost. (A plugin is woken once a second, so one second cannot be kept.) Two seconds without any frame: the chair closes the session. Its driving does not change.
7. **Stop always passes.** It has its own frame. It needs a paired phone and nothing more: no matching vocabulary, no newer number, no question, no age. A repeated stop does no harm. On both sides it passes every queue.

## The link

The phone sits in a holder on the chair and is **connected by a USB cable** (owner, 2027-01-02). The cable charges it and carries the link. There is no radio link and no search for the chair on a network.

- **Carrier:** TCP over the USB cable, to one fixed address of the chair. One frame per line.
- **Secrecy and identity:** TLS, with the chair's key and the phone's key fixed at pairing. Neither side trusts a key it was not paired with. No internet is needed.
- **Pairing:** plugging the phone in at the chair, and a person confirming at the chair. One phone. Taking it away is done at the chair. The phone keeps its last wish number with the plugin's data; a reinstall means pairing anew.
- **Cable pulled:** it is a lost link as in rule 6. The chair drives on by its own rules; the stick stays the person's control.

**Pictures** go the way the simulated chair's dashboard gets them today: the page fetches them itself from the display service, over the same cable, and not through the plugin. The views are the egg, front, left, right and rear. Each answer carries the picture's number and its age; the page asks for "the picture after number N" and waits. A picture too old is shown as old.

**How the bytes get onto the cable is not settled.** The phone side's keeper has looked at it (from Android's documented behaviour, nothing tried on a phone yet):

| Way | Rider's action | What it needs |
|---|---|---|
| USB tethering, TCP | a switch in the phone's settings at every plug-in; an application cannot do it | nothing new |
| USB-C adapter with network and charging, TCP | none | a new facility to bind sockets to that network; the page cannot be bound without cutting the assistant's internet |
| Accessory mode, as wired car displays use it: the chair is the USB host, charges the phone and opens a byte stream to the application | one question at the first plug-in, then none | the accessory handshake on the chair (C++), a holder for it in the application |

The third is recommended by the keeper and by this document: it is a cable and not a network, so there is no address to find, bind or attack. It carries no TCP and no TLS. The frames stay as they are, as lines on the stream. Secrecy and identity come from the encrypted handshake with fixed keys that the phone side has today (Noise XX), the chair's key from its label and the phone's held by the host. The page then fetches its pictures from the application's own local address, and the host passes the request down the cable, stop and frames first, pictures last.

For the first days of development the same frames run over the debug bridge of Android, so the plugin does not wait for the USB side.

**Decision asked of the owner:** accessory mode with that handshake, or TCP with TLS as first said.

## The service on the chair

| | |
|---|---|
| Processes | two under the supervisor: `link` (facts, wishes, figures) and `display` (pictures: egg, front, left, right, rear, fetched by the page). A full picture queue cannot delay a stop |
| Language | C++, as everything on the board |
| May publish | the person's wish, on the same port the stick's wishes use. Nothing else |
| May read | rules' state, plan state, faults, battery, pose, map and tracks for the figures |
| May not reach | the vehicle controller, the arbiter, arming, the brake |
| Keeps | pairing keys, the last wish number, a bounded record of wishes and refusals |
| When it dies | the chair drives as before; the supervisor starts it again; the session starts anew with a handshake |

## How the phone side is extended

The owner's rule for the application, 2027-01-02: a plugin is a module in the WASM runtime and nothing more. Where a plugin needs something the runtime does not have, such as the end of an outside protocol or a stream of pictures, the **application** is extended, in a general way, so that any other plugin can use the same transport. Nothing of the chair is built into the application.

For this link that means four general facilities of the application, none of them named after the chair:

| Facility | Used here for | Another plugin could use it for |
|---|---|---|
| A stream over the cable that a plugin opens by name | the frames | any device on a cable |
| Typed readings of a plugin's declared contract into her semantic world | the chair's facts | any device with a contract |
| Passing a page's requests for pictures down a plugin's link, frames first | egg and the four views | a camera, a map |
| The on-device stop word handed to the plugin that asked for it | stop | anything that must end at once |

## The plugin on the phone

- Holds the connection, turns `S` frames into readings of her world and her deeds into `C` frames, from the generated table. Her deeds reach a plugin as tool calls today. Typed readings do not: a plugin can only leave a line of text for her model. A facility that takes `+ atom` and `- atom` of the plugin's declared contract into her semantic world, checked against the chair's field and refused otherwise, is new work on the phone side.
- Brings the dashboard page and the chair's field for her ontology.
- Takes the stop button of its page directly, not through the voice service. The on-device stop word ends only her own speech today; a hook from it to the plugin is new work in a part shared with the infotainment system. Until it exists, the stop on the phone is the button.
- The application's local control port must ask for a token that only the application holds, before a chair is paired.

## Navigation is a plugin of its own

Maps, search, GPS and the router are a second plugin of the application, and a separate piece of work. It does not speak to the chair.

- It knows places and ways. It tells her world the route as steps, in her wayfinding words.
- The wheelchair plugin turns the next step into a wish (`turn_at`, later `goal`), and tells back where the chair could not get through.
- The two meet only in her world, through her ontology. Either works without the other: the dashboard and the voice without a map, the map without a chair.

## What must be built, and by whom

| Piece | Where |
|---|---|
| `chair_link` package and the generator | chariot-intent |
| `link` service | chariot-intent, service |
| `display` service | chariot-hmi, display |
| Chariot plugin, dashboard page, token on the local port | Nina Pocket side |
| Typed readings from a plugin into her semantic world; a hook from the stop word to a plugin; TCP over the cable with fixed keys | Nina Pocket side, in its host |
| Navigation plugin: offline map, search, a wheelchair profile of the router, GPS | Nina Pocket side, a separate task; router and map building from the IVX navigation plugin |
| The chair's field in her ontology | her ontology, through its gate |
| A fake chair that speaks these frames, for the plugin's development | chariot, first |

## Open

00. The owner's decision under "The link": accessory mode, or TCP with TLS.

0. Classes for the chair's cameras, map and stick in her ontology, each with its parent.

1. Is one fixed key on a label enough for the chair's identity, or must it be changeable?
2. The bands of the figures that may cross as words (battery, distance to the goal).
3. `goal(dest)`: the navigation plugin knows places, the chair knows only "the next fork". The form of a route step is not settled.
4. Whether both sides should later run as one image with transport ports, as an experiment. This specification does not need it.
