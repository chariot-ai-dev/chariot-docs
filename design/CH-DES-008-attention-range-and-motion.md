# Perception on the board: views in turn, range, motion of people, surround picture

| Control | Value |
|---|---|
| ID / revision | CH-DES-008 / 0.1 · 2027-01-02 |
| Owner / scope | Chariot engineering / what runs on the board between the cameras and the planner, and in what order it is looked at |
| Status | Proposed target design. Numbers marked *measured* come from the board or from CARLA; all others are computed or proposed. Nothing of it has seen a real camera |

It answers findings P-1 to P-15 of [CH-ARC-004](../architecture/CH-ARC-004-architecture-review-2027-01.md). The work packages are in [CH-PLN-001](../plan/CH-PLN-001-work-plan-and-milestones.md). It extends [CH-DES-002](CH-DES-002-camera-and-perception.md) and [CH-DES-003](CH-DES-003-spatial-representation.md) and replaces their data-path diagrams where they differ.

## Owner's direction (2027-01-02)

The camera belt sees all round, but not every direction matters alike. Ahead matters most when driving ahead; the sides and the back are looked at in turn, as a driver checks the mirrors. A person who is being followed by the system takes part of the attention. Where two cameras overlap, the distance to a followed person comes from both pictures. The chair's own motion must be taken out before a picture position becomes a position on the ground. The surround picture is made on the same board. Research first, then experiments.

## What the numbers say

1. **All four views fit.** At 15 picture sets per second the whole way takes 54 ms and the C7x is 61 % busy; at 20 it is 89 % busy (*measured*, network of 16 bit, four views of 384 × 288). Looking in turn is therefore not needed to see all round. It pays only for what the freed time buys: side crops, sharper crops of a followed person, or a second network.
2. **The chair's own turning is the largest error,** and a faster network does not remove it. Uncorrected, a standing person 3 m away is placed wrong by 0.27 m after 60 ms and by 0.90 m after 200 ms, when the chair turns at 1 rad/s and drives at 1.5 m/s (computed). The passing distance to people is 0.10 to 0.30 m.
3. **Gaps of a second, as a driver's glance, are too long near people.** With the chair's motion taken out, the predicted position of a walking person is wrong by about 9 cm at 50 ms between looks, 17 cm at 200 ms and 66 cm at 1 s (computed, assumed restlessness of a walker).
4. **No published scheme we read gives a hard longest age per direction.** A fixed table does.
5. **Range from two cameras:** about 1 cm at 1 m, 8 cm at 3 m, 22 cm at 5 m for the front pair (0.58 m apart) and 11 cm at 3 m for the rear pair (0.42 m), with half a picture cell of matching error (computed). The place where the feet touch the ground gives about the same accuracy and fails for other reasons (a tilted chair, hidden feet). Use both.
6. **The network's views leave gaps.** Each camera gives a 100° view. The sides between about 75° and 90° are not seen, nor the ground next to the chair. Side crops from the front lenses close most of the side gap. A first test in simulation found people in such crops about as reliably as straight ahead, without new training; ground near the chair, above all grass in rain, was more often taken for an obstacle. Kerbs in side crops are not tested. The rear lenses cannot give side crops because the rider hides them.

## Data path

```mermaid
flowchart LR
  C["4 cameras<br/>full-lens pictures + capture time"] --> I["Ingest<br/>newest set, health, age"]
  I --> V["View maker<br/>table of views → 4 slots"]
  T["View table"] --> V
  V --> N["Network on the C7x<br/>class, distance bin, ground use per cell"]
  N --> L["Lift<br/>cells → ground points at capture pose"]
  P["Pose history 1 s<br/>gyro + controller's estimate"] --> L
  L --> G["Ground map in the odometry frame<br/>age per view"]
  N --> O["Grouping<br/>person cells → detections"]
  O --> K["Tracks<br/>one list for all cameras"]
  P --> K
  S["Range from two views<br/>per followed person"] --> K
  V --> S
  K --> T
  NF["Near-field sensors"] --> G
  G --> F["Facts and cost for rules and planner"]
  K --> F
  W["Sector watchdog"] --> F
  I --> E["Surround picture (display only)"]
```

Each box is a stage with a contract at both ends. The stages marked below as *spine* are needed for a first closed chain; the others improve it.

| Stage | Task | Runs on | Spine |
|---|---|---|---|
| Ingest | Receive, keep the newest complete set, count losses, give each picture its capture time on the board's clock or mark it invalid | A72 | yes |
| View maker | Cut and rectify the views the table asks for into the network's four slots | A72 first (8.5 ms per set on one core, *measured*); the board's rectifier when it works | yes, fixed table |
| Network | As today | C7x | yes |
| Lift | Each cell with ground or obstacle becomes a point on the ground, using the view's direction and the pose at its capture time | A72 | yes |
| Pose history | One second of poses in a frame that never jumps | A72 | yes, from the controller's estimate alone |
| Ground map | Cells of 0.10 m in the odometry frame with class, age per view and "not seen" | A72 | yes |
| Grouping | Person cells that touch and agree in distance become one detection with direction, foot point and size | A72 | no |
| Tracks | One filter per person on the ground; update at capture time; predict to now | A72 | no |
| Range from two views | For a followed person in an overlap: search a short band in the other view | A72 first; the board's stereo block if it proves usable | no |
| Sector watchdog | Longest age per direction; slows, then stops | A72 | yes |
| Surround picture | Full-lens pictures onto the "egg" for the phone | GPU or rectifier; lowest priority | no |

## Time

One time base: the board's monotonic clock.

- **Pictures.** The camera stamps at the middle of the exposure. The board maps the camera's clock to its own by a measured offset. A stamp that cannot be mapped makes the picture **invalid**; the receive time is never put in its place.
- **Controller.** Its time since start is mapped to the board's clock by the time-sync messages of the link, with the measured error carried along.
- **Camera-node IMUs.** Their samples carry the node's time, mapped the same way. The delay between picture and IMU is calibrated once and watched afterwards.
- **Every view has its own time** in every message after the ingest. One stamp for four views is not enough.
- **Open:** whether the cameras can be triggered together and whether their shutters roll. With a rolling shutter, each picture row has its own time (33 ms readout at 1 rad/s are 1.9°).

## Pose history

A service keeps one second of the chair's pose in the **odometry frame**: rotation from the gyro, travel from the controller's estimate. GPS corrections move the map frame against the odometry frame; they never make the odometry frame jump. Every stage asks "where was the chair at this time" and gets a pose with an error, or "not known".

The ground map lives in this frame and is cut to a window around the chair. Its accuracy demand is local: a few centimetres over the few seconds a cell is relied on, not 2.5 cm over 20 s in a map frame.

Indoors there is no GPS. Speed must then come from the cameras (static ground points). This is open and is the main risk of the whole design.

## The table of views

One call of the network has four slots. A table says which view fills which slot in which call. The table is fixed for a driving state and is changed only between calls.

**Views.** A view is a camera, a direction inside its lens and an opening angle: the four straight views of today, two side views from the front lenses, and crops around followed persons.

**Table A, the start:** all four straight views in every call, 15 calls per second.

**Table B, to be earned by experiment:**

| Call | Slot 1 | Slot 2 | Slot 3 | Slot 4 |
|---|---|---|---|---|
| odd | front left | front right | rear left | rear right |
| even | front left | front right | side left or crop | side right or crop |

The rear pair is always taken in the same call, so range from two views works behind as well.

**Longest age of a direction when its result is replaced** (computed, 60 ms from capture to result):

| | A, every view | B, front | B, rear and sides | B, one call lost |
|---|---|---|---|---|
| 20 sets per second | 110 ms | 110 ms | 160 ms | 210 ms |
| 15 sets per second | 127 ms | 127 ms | 193 ms | 260 ms |

**Limits (proposal):** front 200 ms, sides and rear 300 ms, counted from capture. A watchdog per sector slows the chair when a limit is passed and stops it when it is passed twice. The final values need the measured braking of the chair.

**What changes the table:**

| State | Change |
|---|---|
| Driving ahead | as above |
| A turn or a way to the side is asked for | that side's view goes into every call **before** the chair turns |
| Driving back | rear pair in every call, front pair in every second |
| A followed person is critical (close in time, uncertain, or long not looked at) | a crop of it takes a free slot, at most four such persons, each at least every second crop call |
| Standing | all directions alike |

Priority of a crop = closeness in time × uncertainty of position × time since the last look. A patent exists on choosing camera rates from the latency each actor can tolerate; its claims are to be read before such a rule is built. A fixed table with priorities for the spare slots is the start.

## Persons: from cells to tracks

1. **Grouping.** Cells of class person that touch and agree in their distance bin form a detection: direction of its centre, lowest point (feet), width, height, and the view's time.
2. **Merge per moment.** Detections of all views from the same moment are brought to the odometry frame with the pose at their own time and merged where they fall together. Hand-over between cameras then needs no logic of its own.
3. **One filter per person** on the ground: position and speed, nearly constant speed.
4. **Measurements, each with its own uncertainty:**
   - direction: always;
   - range from the foot point on the ground, when the feet are seen;
   - range from two views, when both see the person;
   - range from the network's distance bin, as the weakest.
   A missing range is never replaced by a guess. Between range updates the uncertainty grows along the line of sight, and planning uses its near end.
5. **Late measurements.** The filter keeps half a second of states. A measurement that arrives late is put in at its own time and the later ones are replayed.
6. **Output predicted to now** and to the moment the brakes would act, with uncertainty.
7. **Time to meeting from relative speed.** An error in the chair's own speed cancels there.

Inside 1.5 to 2 m the head leaves the picture before the feet; the height of a person is then useless for range. Nearer than about 0.4 m the feet leave too: the near-field sensors take over ([CH-DES-009](CH-DES-009-near-field-sensing.md)).

**If grouping of cells proves too coarse** (two people side by side merge into one), the network needs an output that separates persons. That is a training task and is decided after the first experiment with tracks.

## Range from two views

Per followed person, not for the whole picture:

1. Predict where the person is in both views of the pair.
2. Cut a rectified band from both full-lens pictures at a finer scale than the network's view.
3. Search along the band with large patches; accept only a clear best match; reject a range more than three times its uncertainty away from the track.
4. Watch the pair's calibration: a steady disagreement between this range and the foot-point range is a sign that a camera has moved.

Both pictures of a pair must be from the same moment, or be turned to the same moment by the gyro.

The board has a stereo block and a flow block beside the C7x. On paper they are free. On our firmware set the neighbouring picture blocks finish no job yet, so the first version runs on an A72 core for a few persons. The hardware block is tried when the rectifier works.

## Surround picture

Display only, never a basis for clearance ([CH-DES-004](CH-DES-004-surround-and-human-interface.md)). It needs the full-lens pictures, which the ingest keeps for the view maker anyway. It has the lowest priority on the board: when time is short, its rate falls first, and it shows its own age. The board's graphics unit has no open driver; the choices are the vendor's driver or the rectifier with a DSP fallback. Decided by experiment E5.

## Budget on the board (to be measured together)

| Resource | Today | With this design | Limit to respect |
|---|---|---|---|
| C7x | 61 % at 15 sets/s, 89 % at 20 (*measured*) | same; side crops use the slots of table B | never above 90 % in steady state |
| A72, two cores | ingest, rectify 8.5 ms per set (*measured*) | + lift, map, grouping, tracks, range for up to 4 persons, driving software | each stage with its own worst time; motion never waits for perception |
| Rectifier, scaler | not usable yet | view maker, surround picture | |
| Stereo and flow blocks | untried | range, later speed from the ground | |
| Memory traffic | estimated at half of what the board can move | | measure |
| Temperature | 45 °C at rest (*measured*) | | under 75 °C in a closed box at full load |

## Faults

| Fault | Seen by | Response |
|---|---|---|
| A view older than its limit | sector watchdog | slow, then stop (self-driving); warn only (by hand) |
| One camera lost | ingest health | defensive driving: its sector counts as not seen (CH-REQ-13) |
| All cameras lost | ingest health | stop and hand over |
| Pose not known for a picture's time | pose history | the picture is not used; counts as a missed view |
| Network late or silent | watchdog on results | as an old view |
| A pair's calibration drifts | range monitor | range from that pair off; foot-point range only; report |
| Map cell not looked at | age per view in the cell | "not seen" is never "free" (CH-REQ-06) |

## Experiments

| # | Question | Where | Passes when |
|---|---|---|---|
| E1 | Does taking out the chair's motion work? Compare: off, rotation only, full; with 60, 100 and 200 ms delay | CARLA, no board | at 3 m and 200 ms, 95 % of position errors under 0.15 m; standing people get a false speed under 0.15 m/s in the median; 60 and 200 ms differ by less than 5 cm |
| E2 | Do the stereo and flow blocks run beside the network without slowing it? | board | network time unchanged within 5 %; no job hangs in one hour |
| E3 | One track per person across cameras, with foot point and two-view range | CARLA, then recordings | error within 3 m under 10 cm in the median; no more than one change of identity per 100 hand-overs |
| E4 | Table B against table A on the same pictures, with calls dropped on purpose | replay, then board | no sector over its limit in one hour; B is kept only if its 95th-percentile position error within 3 m is at least 20 % lower and no person behind is missed more often. **Otherwise A stays** |
| E5 | Surround picture on the board beside everything else | board | 10 pictures per second without changing network or motion timing |
| E6 | Range on the real chair: a person at 0.5 to 8 m, ahead and behind, against a tape measure; again after an hour of driving | real cameras | fused error under 10 cm to 3 m; calibration shift under 3 mrad |

E1 needs no board and starts first. E2 and E5 wait for the board's picture hardware. E6 waits for real cameras.

## Calibration demand

- All four lenses measured to at least 65° off axis (today one lens to 56.9°). Side crops and the overlaps need it.
- Lens offsets from the mount points, and the pair angles to about 1 mrad for stereo at 5 m; 5 mrad is enough for 3 m.
- Delay between picture and IMU for each camera node.
- A check after every ride: does the foot-point range agree with the two-view range?

## Open

- Are the cameras triggered together? Rolling or global shutter? Which stream do they really send?
- Speed of the chair indoors, without GPS and without wheel sensors.
- Braking delay and deceleration with a rider: they set the age limits.
- Whether the rear cameras' motion on the backrest can be corrected by their IMUs.
- Kerbs and a step of 20 mm: no camera result yet.
- Datasets with robots among people exist, but their licences exclude commercial use or are unclear, and none has cameras turned outward like ours. Ranges must be tested on our own recordings.
