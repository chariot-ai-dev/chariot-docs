# SURROUND-VIEW: one reprojected view instead of four camera tiles (v1, 2026-11-20)

> Research note from the prototype, not a specification. The current design is
> [CH-DES-004](../design/CH-DES-004-surround-and-human-interface.md). The prototype kept the EGG layout and
> retired VISOR. File paths name prototype repositories that are not public. Camera distances in this note are
> estimates, superseded by the [measured geometry](../hardware/geometry-and-camera-placement.md).

Status on 2026-11-20: design for implementation. The user's request: replace the four camera
views with one reprojected view. It may be non-Euclidean. It shows the front, a little of the rear (80 / 20 %)
and the sides.

## 0. What this is and is not

- One synthesized image from the four chair cameras (fl, fr, rl, rr), in the camera tree of viz as a new
  node `surround` (exclusive picture-in-picture like the others; ONE encoded stream, on demand).
- A DISPLAY for awareness. It is not metric, not a 3D reconstruction, and never the basis for clearance:
  distances come from the occupancy / planner world model. The view says so with its overlays (5.3).
- Lineage: one engine driven by a rig file. It must render the car rig of carla_ws from its rig params as
  well (no chair-only path); the chair is the first profile.

Sources (what I could read): Kopf et al., "Locally Adapted Projections to Reduce Panorama Distortions"
(EGSR 2009): abstract only: ONE continuous projection surface with near-planar parts (regions of interest,
straight lines stay straight) joined by curved parts. Baek et al. (CMU), "Thin-Plate Spline-based Adaptive
3D Surround View" (IV 2019): abstract only: the projection mesh is chosen / deformed to match the
surroundings instead of one fixed bowl, with configurable vantage points. Patents on depth-adaptive bowls
and seam placement (a seam through a near object doubles it; move the seam or the surface). FlyVIZ
(Inria, VRST 2012): people can walk and act with a 360 deg strip shown in a normal display. The formulas
below are mine: nothing here is copied from a paper, so nothing needs the papers to be implemented.

## 1. The engine (shared by every layout)

For every output pixel: display (u, v) -> a point P on a virtual surface around the chair (base_link frame
of config/rig_sitl.json: x forward, y left, z up, origin on the floor) -> each camera's pixel -> colour.

    p_i = project_i( R_i^T (P - C_i) )          C_i, R_i, model from the rig file

Three independent functions, each a parameter set (config/surround.yaml):

1. LAYOUT   (u, v) -> (azimuth theta, profile coordinate s)      what gets screen space (section 2)
2. SURFACE  (theta, s) -> P                                      where the world is assumed to be (section 3)
3. SOURCES  P -> per camera (x, y, weight)                       which camera paints it (section 4)

Because P is sampled from each camera's REAL position, everything that lies on the surface (the floor
inside R0, things near the wall radius) lines up exactly across seams. Things off the surface show
parallax: section 4 limits how visible that is, section 6 (later) moves the surface to them.

### 1.1 Camera models

`project_i` comes from the rig file, per camera: `pinhole` (the SITL today: 640 x 480, hfov 135) and
`fisheye` (OpenCV fisheye K, D: the real lens). A point is usable if it is in front of the camera, inside
the image with an 8 px margin, and (fisheye) within 66 deg of the axis. Pinhole at 135 deg is very
stretched at its edge: weight it down there (section 4), do not trust the outer 10 %.

### 1.2 Implementation shape: a mesh, not a per-pixel LUT

Compute the mapping on a COARSE GRID of the output (16 px cells: 81 x 46 vertices for 1280 x 720): per
vertex and camera (x, y, w). Upsample to per-pixel maps (cv2.resize, bilinear) and cv2.remap each camera,
then blend with the weights. 3 726 vertices x 4 cameras is cheap enough to recompute EVERY FRAME, which is
what makes the motion-adaptive layout (section 5) free. The same vertex arrays are exactly an OpenGL ES
mesh with one texture per camera, so the AI-64 port (PowerVR, GLES 3) is a renderer swap, not a redesign.
Derive it from camingest's RemapLut (one view = one LUT today): a multi-source LUT is its extension.

A vertex no camera sees gets weight 0 everywhere: paint it with a HATCH pattern (the near-floor blind
zone, the chair's own body). Never extrapolate or leave stale pixels there.

## 2. Layouts (two to build, one engine)

### 2.1 VISOR (default): windshield + rear-view mirror, joined at the sides

    +--------------------------------------------------+
    |  left-rear        REAR (mirrored)     right-rear |   20 % of the height
    +--------------------------------------------------+
    |                                                  |
    |  LEFT             FRONT                   RIGHT  |   80 % of the height
    |                                                  |
    +--------------------------------------------------+

- Lower pane: azimuth +A (left edge) ... 0 (centre) ... -A (right edge), A = 110 deg.
- Upper strip: the rest, shown AS A MIRROR: left edge = +A' (chair's left), centre = 180 deg (straight
  back), right edge = -A', with A' = 100 deg (10 deg shown in both panes).
- Why mirrored: (a) everybody already reads a rear-view mirror; "left on the screen is on my left" holds
  in BOTH panes; (b) topology: the panorama strip is folded like a hairpin at +-A, so the image is
  continuous AROUND the left and right ends: something passing along the chair's left side slides out of
  the lower pane's left edge and into the strip's left edge. No object ever jumps across the screen.
  (The plain horseshoe strip "rear | left | front | right | rear" cuts the rear in two at the screen ends:
  build it as `layout: strip`, a trivial variant, for comparison only.)

Horizontal mapping (both panes): not linear in azimuth. A density w(theta) says how many pixels a degree
gets; u is its normalized integral (a 1 deg table is enough):

    w(theta) = 1 + (rho - 1) * box(theta - theta0)      box = 1 inside +-H, cosine edges of width E
    u(theta) = W * integral(w) / integral over the pane

Lower pane defaults: theta0 = 0, H = 40 deg, E = 50 deg, rho = 3: the central 80 deg are nearly uniform
(looks rectilinear there: door frames and people in front keep their shape), the sides compress smoothly
to 1/3. Upper strip: rho = 2 around 180 deg.

Vertical mapping: v depends on elevation only through one function per column, so VERTICAL LINES STAY
VERTICAL everywhere (door frames, walls, people): v = v_h - f(theta) * tan(phi), elevation phi from
-50 deg (bottom) to +25 deg (top) in the lower pane, -45 ... +15 in the strip. f(theta) = f0 *
(1 - k + k * w(theta) / rho), k = `aspect_keep` (default 0.5): k = 0 fills the pane (side objects look
thin, as in a convex mirror), k = 1 keeps shapes (sides shrink both ways, the corners go unused). The
horizon is a straight horizontal line at v_h in every case: it is the user's level reference.

Share check: lower pane 80 % of the height and it holds |theta| <= 110: the user's 80 / 20.

### 2.2 EGG: the plan view that grows into a panorama (the better BEV)

The chair is drawn at 28 % from the bottom of the screen, heading UP. Screen direction = true direction
(an obstacle 30 deg to the left of straight ahead is 30 deg left of "up"). Screen radius follows the
surface profile:

    rho_px = k * s                                              for s <= R0   (metric floor: circles are circles)
    rho_px = k * R0 + (edge(alpha) - k * R0) * ((s - R0) / (s_max - R0)) ^ gamma       beyond

`edge(alpha)` = the distance from the chair to the screen border in direction alpha. Because the chair
sits low, the front has ~520 px of wall, the sides ~640, the rear ~200: the front / rear weighting comes
from the ECCENTRICITY, with no extra warp. Near the chair it is exactly today's BEV (same scale k,
default 110 px/m, R0 1.5 m); beyond R0 the floor curls up into the walls and the horizon instead of
smearing to infinity as a ground-plane BEV does. Upright things in front stand upright; things at the
sides lean outward; the rear is small. gamma 0.8.

This replaces the `bev` node's content for the chair once accepted (the user asked to improve the
reprojected view: this is it); the car keeps its BEV until its profile is tried.

## 3. Surface: an asymmetric bowl

From the virtual centre O = (0.2, 0, 0) on the floor, direction theta, ground distance d:

    z = 0                         d <= R0(theta)           the floor: metric, seam-exact
    z = a * (d - R0(theta))^2     d >  R0(theta)           the wall rises (parabola), capped at z_max 2.5 m

    R0(theta): an ellipse-like curve: front 2.0 m, sides 1.2 m, rear 1.2 m (corridors and doors are
    close at the sides); a = 0.10 /m (eye height 0.9 m is reached 3 m beyond R0: things about 4-5 m away
    at camera height line up across the seams).

Profile coordinate s = arc length along this curve from O (used by EGG); VISOR intersects the viewing ray
from the eye E = (0.2, 0, 0.9) (azimuth theta, elevation phi) with the surface: closed form (plane, then a
quadratic), rays above the cap go to a far sphere (radius 30 m: sky / ceiling, parallax-free).
All of R0, a, z_max per profile in surround.yaml. Section 6 makes R0(theta) follow the scene.

## 4. Sources: which camera paints a point

- Weight per camera: q_i = cos-falloff of the angle between the ray C_i -> P and the camera axis (0 at
  the usable limit of 1.1), times a border ramp (0 at the margin, 1 from 40 px inside).
- Winner-take-most: w_i = q_i^8 / sum(q^8). This gives a feather only a few degrees wide. Do NOT average
  two cameras over a wide zone: a person 1 m away seen from two centres 0.55 m apart would be doubled.
- Seam positions are a CHOICE inside each overlap, and the overlaps are wide (front 82, rear 52, sides
  18 deg), so add a bias b_i(theta) to q before the power:
    - front seam: NOT straight ahead. Default at theta = -20 deg (fl paints the centre). With motion
      (section 5) it moves to the side AWAY from the turn, with hysteresis (switch at |turn| > 0.15,
      back at < 0.05), cross-faded over 0.3 s.
    - side seams: fixed in the middle of the 18 deg overlap.
    - rear seam: at 180 deg while driving forward (nobody looks there); when reversing it moves like the
      front one.
- Photometric: per camera gain so the mean luminance in each overlap agrees (one gain per camera, low-
  passed 1 s): the SITL needs none, the real cameras do (independent auto-exposure).

## 5. Motion-adaptive view (the user's reference: the view follows the motion pattern)

Inputs: the commanded / measured v (m/s) and yaw rate omega (rad/s) (SITL: the bicycle's state; chair:
the drive command; one small struct, so both feed it).

    look = atan2 of the point reached in T = 1.5 s on the arc (v, omega), clamped to +-60 deg
    VISOR: theta0 = look (the dense zone slides toward where the chair is going)
           reverse (v < -0.05): the panes SWAP ROLES: the mirror strip grows to 60 % of the height,
           the windshield shrinks to 40 %; standstill: 80 / 20, theta0 = 0
    EGG:   the chair's screen position moves against the motion: 28 % from the bottom forward,
           50 % at standstill, 72 % reversing; sideways +-10 % of the width with `look`

Rules so the picture does not swim: all layout parameters pass a critically damped low-pass (time
constant 0.6 s); no change while |v| < 0.05 and |omega| < 0.05; the role swap has a 0.3 m/s hysteresis
and a 0.8 s cross-morph; a switch `adaptive: off` freezes the forward layout.

### 5.3 Overlays (drawn through the same mapping, so they bend with the picture)

- Distance rings on the floor at 0.5, 1, 2, 4 m and azimuth ticks every 30 deg: the scale of a
  non-Euclidean picture. Exact on the floor.
- The predicted swept path: the chair's footprint (rig file) along the arc (v, omega) for 2 s, two
  edge lines on the floor. Cheap, and the most useful driving aid in the view.
- The chair footprint outline (EGG) / the chair's front edge line (VISOR).
- Hatch where no camera sees. Mode label in a corner (VISOR / EGG, ADAPTIVE on / off).

## 6. Later, not in this implementation (keep the interfaces open)

- Scene-adaptive bowl: R0(theta) = clamp(nearest occupied cell in that direction - margin) from the
  occupancy the planner already consumes, low-passed in theta and time: a wall or a person 0.8 m away
  then lies ON the surface, so it stops doubling at seams and stops being smeared on the floor. Input:
  an array R0[72] (5 deg bins) on the engine's API from day one (default: the static ellipse).
- Front stereo depth for the front sector; hazard emphasis (extra density w(theta) toward the nearest
  obstacle: needs a human-factors look first, it may be disorienting).
- GLES renderer on the AI-64 with the same vertex arrays.

## 7. Where it lives

- Engine: next to camingest's RemapLut (library + a small tool `surround_preview` that renders a PNG /
  MKV from four image files or clips and a rig file: usable with no CARLA at all).
- Config: chariot_ws config/surround.yaml (every number above), rig from config/rig_sitl.json (chair) or
  the carla_ws rig params (car).
- SITL: rendered beside the camera sources (SimTick side), published as the camera-tree node `surround`
  with sub-modes `visor`, `egg`, `strip`; viz gets the node and a mode toggle.
- Output 1280 x 720, target 15 fps in the SITL; report the measured time per frame and its split
  (mesh, remap, blend, overlays).

## 8. Build order (each step leaves something to look at)

1. Engine + SURFACE + SOURCES + `layout: strip` from still images of the running SITL (the simplest
   layout proves the rig maths: floor markings must cross the seams unbroken).
2. VISOR (static, forward). 3. EGG (static). 4. Overlays. 5. Motion adaptation. 6. viz node + toggle.
7. Report + a short clip of each mode (straight, turn left, turn right, reverse) for the user's review.

## 9. Acceptance

| # | Check | Pass |
|---|---|---|
| 1 | Floor line crossing each of the 4 seams inside R0 (SITL scene, known geometry) | break <= 2 px at 1280 x 720 |
| 2 | Coverage | every output pixel has a source or is hatched; none stale / black |
| 3 | VISOR vertical lines (a door frame at the side, CARLA building edges) | vertical within 1 deg |
| 4 | VISOR horizon | one straight row, same in both panes' own reference |
| 5 | Shares, forward state | lower pane 80 +- 2 % of the height; central 80 deg >= 45 % of its width |
| 6 | EGG: the 1 m ring | a circle (radius error <= 2 px); directions true within 1 deg |
| 7 | Mirror logic | an object on the chair's left is on the screen's left in both panes; it passes the left end continuously |
| 8 | Motion: straight -> left turn -> reverse -> stop | no jump > 8 px between frames anywhere; no oscillation at standstill |
| 9 | Seam through a near person (CARLA walker at 1 m in the front overlap) | not doubled (the seam is elsewhere or the feather is <= 5 deg) |
| 10 | Time per frame, SITL host | <= 66 ms (15 fps), split reported |
| 11 | Same engine on the car rig (carla_ws params) | renders, checks 1-2 pass |
| 12 | Unit tests: layout inverse / forward round trip, surface intersection, source selection | in CI |

Known limits to state in the report: the SITL cameras are 135 deg pinholes (edges stretched, vertical field
~122 deg instead of the real 100.7): the real fisheye will have a larger near-floor blind zone; camera
positions are PROVISIONAL; a fixed bowl is wrong for anything not on it (section 6).
