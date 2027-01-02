# Phone link specification

| Control | Value |
|---|---|
| ID / revision | CH-IF-002 / 1.0.1 · 2027-01-02 |
| Owner / scope | Chariot engineering · the link between the phone application and the chair: vocabulary, records, the service on the chair, the plugin on the phone |
| Status | Settled for the first slices, after four independent reviews. The transport exists on both sides and has been run against each other on one computer; not on a phone, not on a cable. It replaces the proposals IF-24 and IF-25 of [CH-IF-001](CH-IF-001-interface-baseline.md) when accepted |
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
| A lost link | told to the rules as a missing world reading or as `stuck` | own rule | every reading falls to "unseen" |
| Translation | none | in rules and code, twice | in runtime code, from one generated table |
| Exists today | the line format and a two-process proof on one machine; not on a phone, not in C++ | nothing | her plugin ports and world contracts exist; the link is new |

**C is chosen.** A is the language's own answer, but it binds two products into one image and one rhythm: the phone's image changes with every plugin, and the chair's rules must never wait for a phone. B is what the first draft of the design had, and it would give two ontologies.

C keeps the door open for A: when transport ports exist on a phone, the carrier can change and the vocabulary stays. The records below are not the language's transport lines; those mean one image, one plan and one tick.

## The vocabulary

One interface package, `chair_link`, is the only place where a word that crosses is declared. It is a **contract and not a word list**: for each reading it says who writes it, its words, how long a sample lives, and who may read it. It has a version and a hash. The file is `service/link/contract/chair_link.contract` in chariot-intent; the lifetimes, the writers, the words of refusal and the numbers of the fields are there and not repeated here.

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
`go_on`, `resume_plan`, `set_pace(easy, normal, brisk)`, `turn_at(way)` with the fork it means, `park_at(spot, stand)`, with the picture's number and the point when the spot was touched, and `what_around`.
Answers are `agree` and `never_mind`. The stop is not among the wishes: it has a record of its own.

A wished pace and the pace the chair reports are different words. A destination is no wish: it lives in Navigation, which sends the next fork only. The weather is no wish either: it is an observation that expires.

The words for pace and direction are the ones her ontology already has for a driving wish. The chair gets no second set.

**One question.** Only the chair asks. The assistant carries the question and the answer. `agree` and `never_mind` name the number of the open question; without it, or for an older question, they are refused.

**Who wishes.** The paired phone is the rider's, by rule: pairing is done by the rider at the chair, and there is one phone. A helper's phone is not in the first version. If it comes, the wish carries a role and the chair's rules decide.

No wish arms, releases the brake or sets a speed. The vocabulary has no such word, so no record can carry one.

**How the words reach Nina.** The plugin's port says what each verb and reading is in her ontology. Her ontology has no class for riding yet; it gets a field for the chair and a contract, as a composition of their own beside what she ships today. Every wish but the stop is marked "ask": the chair asks, a person agrees. That change goes through her ontology's own gate. A route step takes the form her wayfinding field already has.

## Records

Every sealed message on the stream holds one record. A record is a protobuf message, generated for both sides from the contract; only the stop is a single fixed byte. [CH-DES-007, section 4](../design/CH-DES-007-phone-and-nina.md#4-message-fields) lists the fields.

| Record | Direction | Purpose |
|---|---|---|
| Hello | both, first | versions, vocabulary hash, chair identity, boot number, session |
| State | chair → phone | a small, **complete** snapshot, 10 times a second: every reading with the time of its sample and its validity, the open question, active faults, recent receipts |
| Figures | chair → phone | numbers for the page only. Never read by rules |
| Stop | phone → chair | the fixed byte `X`. Nothing else in it |
| Stop receipt | chair → phone | how many stops were taken in this session, and when the rules had the last one. A stop also ends every open request as failed |
| Request | phone → chair | one wish, one answer or one cancellation, with its number, time and lifetime |
| Question, Receipt, Fault | chair → phone | events with a number and an order |
| Weather | phone → chair | an observation with an expiry |
| Clock | both | once a second: heartbeat and time |
| Picture | both | a request for "the picture after number N"; the answer comes in chunks |

Rules of the records:

1. **Age belongs to the sample.** A new snapshot does not make an old sample young. If a camera freezes while the link runs, the phone must see "person near" grow old. A sample past its lifetime is `unseen`.
2. **Snapshots replace, events do not.** A snapshot may be dropped for a newer one. Requests, questions, receipts and fault events keep their order and their number.
3. **Copies.** A reading is a copy. Each side's rules read it at their own next tick. Nothing waits for the other side.
4. **Handshake.** With a different vocabulary hash both sides say "update needed". Then only the clock and the stop are taken.
5. **Once.** Request numbers only grow within a pairing. The phone stores its number before it sends; the chair stores the highest one before it acts, across restarts. The same request again gets its old receipt; an old number with new content is refused.
6. **Receipts.** Sent, asking, accepted, executing, done, refused with the reason, failed, unknown. "Done" comes only from something the chair observed after the request. After "unknown" the phone reads the state and asks the person; it never sends the request again by itself.
7. **Questions expire.** One question at a time. Stop, takeover, a lost link, a new question or the time end it, and with it the consent.
8. **Silence.** Two seconds without State: the phone sets every reading to `unseen` and shows the link as lost. Two seconds without anything from the phone: the chair closes the session. Its driving does not change.
9. **Stop always passes.** It needs a paired phone and nothing more: no matching vocabulary, no number, no question, no age. A repeated stop does no harm. On both sides it has a slot of its own and is looked at between any two records.
10. **No record is longer than 16 KiB, its seal of 16 bytes included**, so nothing holds up a stop for longer than one short write. A picture is at most 256 KiB, sent in chunks; a newer picture ends an older one.

## The link

The phone sits in a holder on the chair and is **connected by a USB cable** (owner, 2027-01-02). The cable charges it and carries the link. There is no radio link, no network and no search for the chair.

- **Carrier: accessory mode** (owner, 2027-01-02), as wired car displays use it. The chair is the USB host. It charges the phone, asks it into accessory mode and opens one byte stream to the application. Android asks the rider once, at the first plug-in, whether the application may open this accessory; after that nothing.
- It is a cable and not a network: there is no address to find, to bind or to attack, and no TCP.
- **On the stream** every message is a length of three bytes, high byte first, then its bytes. The first three messages are the handshake (`Noise_XX_25519_AESGCM_SHA256`): phone's ephemeral key; chair's ephemeral key, sealed static key and payload; phone's sealed static key and payload. After that each message is sealed and holds exactly one record as specified above. The handshake follows revision 34 of the Noise specification to the letter: the empty payload of the first message is mixed into the hash too. (Some messengers leave that out; such a peer fails at the second message.)
- **Bounds:** the prologue on both sides is the text `chair_link 1`, so a different protocol fails in the handshake. A record is at most 16 KiB. Anything longer closes the session before it is read. A failed seal closes it too.
- **Secrecy and identity:** the encrypted handshake with fixed keys that the phone side has today (Noise XX: 25519, AES-GCM, SHA-256). The chair's key is on a label on the chair; the phone's key is held by the application's host, and its private half never enters the plugin.
- **Pairing:** plugging in at the chair, scanning the label, and a person confirming at the chair. One phone. Taking it away is done at the chair. The phone keeps its last wish number with the plugin's data; a reinstall means pairing anew.
- **Cable pulled:** a lost link as in rule 6. The chair drives on by its own rules; the stick stays the person's control.

**Pictures** go the way the simulated chair's dashboard gets them today: the page asks for "the picture after number N" and gets it with its number and age. The views are the egg, front, left, right and rear. The page asks the application's own local address; the application passes the request down the cable. Stop first, then the other records, pictures last. A picture too old is shown as old.

**On the chair** the link service does the accessory handshake (vendor control requests, then two bulk endpoints) in C++. Which USB port of the board is the host for the phone, and how much current it gives, is to be settled with the hardware.

**During development** the same records run over Android's debug bridge, so the plugin does not wait for the USB side. The application accepts an accessory with manufacturer `Nina` and model `chair`. Nothing of this has been tried on a phone yet.

Considered and not taken: USB tethering (the rider must switch it on at every plug-in; an application cannot), and a USB network adapter (needs sockets bound to that network, and the page cannot be bound without cutting the assistant's internet).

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
| A stream over the cable that a plugin opens by name | the records | any device on a cable |
| Typed readings of a plugin's declared contract into her semantic world | the chair's facts | any device with a contract |
| Passing a page's requests for pictures down a plugin's link, other records first | egg and the four views | a camera, a map |
| The on-device stop word handed to the plugin that asked for it | stop | anything that must end at once |

## The plugin on the phone

- Holds the connection, turns State into readings of her world and her deeds into Requests, from the generated table. Her deeds reach a plugin as tool calls today. Typed readings do not: a plugin can only leave a line of text for her model. A facility that takes typed readings of the plugin's declared contract into her semantic world, checked against the chair's field and refused otherwise, is new work on the phone side.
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
| A fake chair that speaks these records, for the plugin's development | chariot, first |

## Open

Not in the vocabulary yet, each comes with the slice that needs it: the mode, the words for why it waits or is slow, the battery as a word, the ground cells for the page, the request for a fault's code, and the declarations in the rule language with Nina's port.

00. The board's USB host port for the phone, and its charging current.

0. Classes for the chair's cameras, map and stick in her ontology, each with its parent.

1. Is one fixed key on a label enough for the chair's identity, or must it be changeable?
2. The bands of the figures that may cross as words (battery, distance to the goal).
3. The form of a route step between Navigation and Chariot, in her wayfinding words.
4. Whether both sides should later run as one image with transport ports, as an experiment. This specification does not need it.
