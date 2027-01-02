# Near-field sensing: feet, the strip behind, and the ground beside the wheels

| Control | Value |
|---|---|
| ID / revision | CH-DES-009 / 0.1 · 2027-01-02 |
| Owner / scope | Chariot engineering / what the four cameras cannot see close to the chair |
| Status | Proposal for the owner. Nothing is bought or built. Figures marked D are from a maker's data sheet or page, E are our estimates |

## The gap

The cameras sit high and look outward. They do not see:

| Zone | Size | Why |
|---|---|---|
| Before the footplate | 0 to about 0.4 m ahead, low | under the front cameras' view |
| Behind the chair | 0 to about 1 m, ground to 0.5 m height | rider, seat and backrest hide it from the rear cameras |
| Along both sides | next to the wheels, and 75° to 90° sideways | between the front and rear views; partly closed by side crops, see [CH-DES-008](CH-DES-008-attention-range-and-motion.md) |

In simulation, 14 % of the places within 3 m show less than a third of a standing person to the network; with side crops and a better lens calibration about 7 % remain. Those are the zones above.

**Needed there:** a foot, a child, a pet, a post, and an edge going down of 40 mm or more (20 mm for self-driving, CH-REQ-22), from 0.05 to 1.5 m, ten times a second, in sun, dark and rain, cheap and with little power.

## What others use

| Product | Near-ground sensors |
|---|---|
| Sidewalk delivery robot | cameras, 8 ultrasonic sensors, 4 radars, a time-of-flight camera |
| Add-on for powered wheelchairs (collision and drop-off) | stereo with infrared light, ultrasonic, radar; drop-offs from the stereo ground map. Its maker says a fast approach can overrun it |
| Blind-spot add-on for wheelchairs | rear arc of 180°, warning distance adjustable |
| Robot mowers | radar or ultrasonic, stated "not a safety feature"; flat objects may be missed |
| Outdoor safety laser scanner | works under 10 mm of rain per hour, switches off safely above 30 |

No maker relies on one kind of sensor near the ground.

## Comparison

| Kind | Example | Range, view, rate (D) | Sun and rain | Connects by, price | For us |
|---|---|---|---|---|---|
| Multi-zone time of flight | ST VL53L8CX | 8 × 8 or 4 × 4 zones, 45°, to 60/s; to 4 m in the dark | specified only to 5 klux; full sun is about 100 klux. Needs a window | I²C or SPI, 0.2 W, 10 to 25 EUR (E) | best cheap drop-off sensor if aimed steeply down at under 0.6 m. **Sun must be tried** |
| Single-beam time of flight, sun-proof | Broadcom AFBR-S50 | up to 16 pixels, 10 m | rated to 200 klux | SPI, about 55 EUR | narrow; one per kerb line is dear |
| Sealed ultrasonic | A02YYUW class | 0.03 to 4.5 m, about 10/s each (E) | sun-proof, IP67 | UART, 15 to 35 EUR | best for foot, child, pet, post. Sees no edge going down |
| Ultrasonic, car grade | closed transducer with a driver chip | as on a car bumper | car grade | more design work | the later product route |
| Radar 60 GHz, ranging | TI IWRL6432AOP, Acconeer XM125 | ±70°, to 20 m | weather-proof | UART or SPI, 10 to 25 EUR | backup in rain. A kerb of 19 cm was shown; **no evidence for 40 mm** |
| Radar, presence modules | low-cost tracking modules | moving people | | UART | unsuitable: weak on what stands still |
| Small depth cameras | stereo or time-of-flight modules | from 0.2 m | time of flight weak in sun; stereo needs light and texture | USB, 80 to 330 EUR | too heavy for four zones |
| Flat laser scanner | low-cost 360° units | 0.03 to 12 m or more, one plane | 40 to 60 klux | UART, 70 to 160 EUR | one plane: misses what is below it and every drop |
| Contact edge | safety edge as on transport robots | touch | | switch | last layer only |
| More cameras looking down | same Ethernet camera | | need light at night; dirt low down | | best evidence for a kerb per euro, but two more streams on a full board |

## Proposal

**Three layers, each for what it does best.**

| Layer | Parts | Where | Covers | Still misses |
|---|---|---|---|---|
| Things | 8 sealed ultrasonic sensors | 2 at the footplate, 3 across the back at about 0.25 m height, 1 or 2 per side near the wheels | foot, child, pet, post from 3 cm | thin or soft things at a slant |
| Edges going down | 4 multi-zone time-of-flight sensors behind shaded windows, 4 × 4 zones at 30/s | the four corners, aimed steeply down at 0.3 to 0.5 m | a step down, by comparing neighbouring zones, not by absolute range | low sun shining in; a wet, mirror-like ground; 40 mm is near the sensor's limit and 20 mm is beyond what we may promise |
| Touch | a contact edge | footplate and back | what all else missed | it acts only at contact |

Cost about 250 to 350 EUR (E). If time-of-flight fails in sun: a rear camera looking down with an infrared lamp for kerbs, and two or three ranging radars at the back for rain.

**Reading them out.** Two small nodes low on the chair, one at the front and one at the back, of the same kind as the camera nodes: the same controller, the same frame on the wire, the same time stamps. They need no picture. Non-neighbouring ultrasonic sensors fire together to keep ten rounds a second.

**Use of the data.**

- The readings go into the ground map as a source of their own, with their age, beside the cameras ([CH-DES-008](CH-DES-008-attention-range-and-motion.md)).
- The last check reads them directly, not through the map ([CH-DES-010](CH-DES-010-behaviour-and-planning.md)).
- By hand they only warn (CH-REQ-15). In self-driving a thing within the creep distance stops the chair; starting from rest with something at the feet or behind is refused.
- A sensor that is silent counts as "not seen", never as "free".

## First step: a test kit

Before anything is designed in, buy and try:

| Part | Count | Question |
|---|---|---|
| Sealed ultrasonic sensor | 2 | a shoe, a small dog-sized box, a 5 cm post at 0.05 to 1.5 m; two sensors firing side by side; in rain |
| Multi-zone time of flight | 2 | a kerb of 40, 60 and 100 mm going down, on a moving trolley at 0.5 and 1.0 m/s, in shade, in full sun, on wet ground, in the dark |
| Ranging radar module | 1 | the same kerbs and a still foot, in rain |

About 100 EUR. One afternoon of measuring with a tape. The result decides the layer for edges, and whether CH-REQ-22 can ever be met by a sensor or needs a drawn map for every route.

## What this does not solve

- A step of 20 mm. No cheap sensor has been shown to see it from a moving chair. Until one is, self-driving over unknown ground edges stays forbidden and a drawn map clears the ground.
- Height of a kerb going **up**. The front ultrasonic sensors see that something is there, not how high it is.
- Hanging things at head height. That stays with the cameras.

## Owner's decisions

1. Buy the test kit?
2. Two low nodes of the camera-node kind, or wires to the existing nodes at the cameras?
3. May the chair in self-driving refuse to start when something is at the feet or behind, and say so?
