> **Note:** these are the working design notes, kept as a record of how the design developed.
> File names in older sections refer to the pre-release layout. The current source is
> `cad/workspace/openstadium_phone-mount.sc`, and the print files are in `cad/parts/`.

# OpenStadium dual-phone rig: CAD plan

Working file: `phone_rig.sc` (SolidCraft). Units mm, Z up, tripod hole on the origin.
Backups: `phone_rig.before_claude.sc` (as found), `phone_rig.sc.bak` (older).

## 0. Fix the import (done)
- `phone_holder_3m.stp` was written by convert3d with `SI_UNIT($,.METRE.)` while its numbers are mm, so it came in 1000x too big
  and one face (#363) failed (its 0.0006 mm gap became 0.6 mm). Corrected copy: `phone_holder_3m_mm.stp` (unit line only).
- Re-imported as component **holder_ref**: one closed solid, 214 cm3, 309 x 152 x 92 mm. Placed with the 1/4" hole on the origin,
  symmetric about YZ, cameras looking toward -Y. The broken mesh/1000x body is removed in the timeline (`remove_bad_import`).
- Measured from it (the design intent we keep): walls 4 mm, 97 deg between walls (cameras diverge 83 deg, 41.5 deg each side of -Y),
  walls lean back 10 deg (cameras pitch down 10 deg), window 62 x 44 mm R8 starting ~20 mm from the apex, tripod hole d7.5 with a
  d40 x 2 counterbore ~62 mm behind the apex, rubber-band notches for retention.

## Problems with v1 (why rebuild)
1. Dumb solid (no parameters): can't adapt to phone size, angle or tilt.
2. Window 62 x 44 fits only some camera layouts (Pixel's full-width bar, S-Ultra column, iPhone Pro Max block differ).
3. No end stop: camera position along the wall depends on how the user places the phone.
4. Rubber-band notches only; nothing positive at the bottom edge; phones in cases overhang the walls.
5. Bare d7.5 hole, no thread or nut: needs a separate nut; no other mount standard.

## 1b. Holder v3 (current, 2026-12-10) - replaces v2 after review
Feedback on v2: smaller than v1; the flipped (right) phone's camera sits LOW, near the ledge, and v2's window/rim blocked it;
fixed slot depth can't serve thin and thick phones (wobble / wrong angle); looked like a toy.
v3 design rules:
- **Locating = 3 datums, not a slot.** Phone back on the wall (datum 1), bottom edge on the ledge (datum 2), camera end
  against the full-height centre spine (datum 3). An **elastic band** presses the phone onto the wall, so angle and position
  don't depend on phone/case thickness (8-18 mm tested). Same idea as Veo Go's rubber loops and reco's rubber bands.
- **Band hooks**: 2 stations per phone (band_s1 104, band_s2 147 mm from the apex), each a top and a bottom mushroom hook on
  the outer face + a notch in the top flange and under the ledge. Band path: top hook > over the flange > across the screen >
  round the ledge > bottom hook. Use 3-5 mm silicone bands / O-ring cord loops / hair ties.
- **Window covers the whole phone height** (win_b 1.5 mm above the ledge to ph_W + 4) and 62 mm from the stop, with a 2.5 mm
  45 deg chamfer outside, so the camera is clear whether it ends up high (left phone) or low (right phone, flipped).
- **Stiff C-channel wings**: 5 mm wall + top flange (8 mm, 45 deg gusset so it prints without support) + ledge 20 mm deep with
  a 5 mm lip; R25 wing tips, 2.5 / 1.5 mm edge rounds, R8 front apex, R3 hub.
- Size: 331 x 177 x 110 mm (v1 309 x 152 x 92). Holder 344 cm3 (print at 3-4 walls, 20-25 % infill).
- Phone envelope defaults: ph_L 178, ph_W 84, ph_T 18 (big phone in a rugged case). Dummies: PhoneMax (shown), PhoneThin
  148 x 72 x 8 (hidden). Neither intersects the holder; max phones clear each other by 9 mm at the apex.
- Rebuilds without errors for yaw 35-48 deg, tilt 5-15 deg, ph_L 160-178, ph_W 78-84, ph_T 12-18.
Open items: lighten the solid base web / spine (pockets from below), print test of hook strength, window top bridge (62 mm).

## 1. Holder v2, parametric (superseded by v3; saved as phone_rig.v2.sc)
Status: body **Holder** (170 cm3, 274 x 148 x 83 mm, one closed solid), phone dummies **PhoneEnvelope** (blue, see-through).
Checked: no interference with a 172x82x13 phone; phones 6.4 mm apart at the apex; rebuilds as one piece with no errors at
yaw 35-50 deg, tilt 10-15 deg, ph_T 10-16, ph_L 150-172. Old v1 kept hidden as `holder_ref` for comparison.
SolidCraft quirk: sketches on "XY"/"YZ" take the ACTIVE component's frame; the root (component 0) is the world frame, so
activate it before sketching. Box/cylinder positions are world.
Still to do on the holder: lightening pockets in the base web, 45 deg chamfer on the window's outer edge (ultra-wide FOV),
fillets on outside edges, optional bottom strap guides, print orientation (prints on its base, no supports except windows' top).
Built as one right "cradle" in a local frame, moved by `tilt` then `yaw`, cut on YZ and mirrored, so every number follows a parameter.
Phone envelope parameters (max phone incl. case): `ph_L 172`, `ph_W 82`, `ph_T 13`, `clr 1.5`.
Covers iPhone 11-17 (incl. Pro Max), Galaxy S2x/S Ultra, Pixel 7-10 Pro XL in normal cases.
- Back plate per phone, phone lies on the inner face (reclined `tilt`), camera looks out through the window.
- **Camera-end stop** at `stop_off` from the apex: the phone's camera end is pushed against it, so lenses always land in the window,
  and the two phones' lenses sit as close together as possible (less stitching parallax). `stop_off` >= ph_T / tan(48.5 deg).
- **Large window** `win_L x (plate_H - 2*rim)`: the whole camera end of any phone is open.
- **Ledge + front lip** carries the phone's bottom edge (the ledge rises toward the lip, so the phone sits in a trough).
- **Strap slots** (2 stations per phone, top and bottom slot) for 20 mm hook-and-loop or silicone straps, instead of rubber bands.
- **Hub**: flat base, 1/4"-20 hex-nut trap from the top + 6.6 through hole (tripod screw from below).

## 2. Mount interface (next)
A single interface on the hub that all mounts share:
- 1/4"-20 (photo standard, nut trap) **and** a 3/8"-16 option (heat-set insert) for heavier stands.
- **Arca-Swiss dovetail** foot (38 mm) under the hub: any Arca clamp / ball head / quick-release works, and our own mounts use it.
- Accessory mounts, each printable, all ending in an Arca clamp or 1/4" screw:
  a. Tripod / light stand: direct 1/4" or Arca.
  b. **Pole / fence-post clamp** for 20-50 mm tubes (net posts, goal frames, fence rails): two-piece clamp with M5 bolts + TPU liner.
  c. **Net / mesh mount**: strap-through plate with hook-and-loop or cam-buckle straps (25 mm) + backing hooks for chain-link,
     or a carabiner hard-point.
  d. **Pitch (tilt) hinge**: friction / rosette joint between clamp and rig, so a mount on a vertical post can be aimed down
     (posts give 0 deg; the rig needs 10-30 deg down).

## 3. Weather housing (after 2)
Enclosure around holder + phones (phones overhang v1; housing must not):
- Internal envelope from the phone envelope + margins (~180 x 90 x 18 per phone), same yaw/tilt as the holder.
- Clamshell: rear cover + front frame, tongue-and-groove with a TPU/foam gasket, 2-4 latches or M4 thumbscrews.
- Flat camera windows (2-3 mm polycarbonate/acrylic) in front of each camera zone, set in a gasketed pocket; outer visor/hood
  over each window against rain and sun flare. Windows square to the camera axis (no refraction tilt).
- Drain slot at the low point, cable gland for USB power, light colour + vent labyrinth: a sealed black box in the sun cooks
  phones, so plan a shade top and (optionally) a vented rear.
- Uses the same Arca/1/4" interface underneath.

## 4. Output
For each part: print-face marked, `.3mf` + `.step` exported to `cad/out/`, and a short print note (PETG/ASA, walls, infill).

---

## 5. Production set (built in phone_rig.sc)

| Body | Role | Volume | Notes |
|---|---|---|---|
| Holder | phone cradle, one piece | 308.9 cm³ | wall 4, flat base, continuous skirt, blended wall/ledge/lip, R22 wing-tip sweep, R16 apex, 1/4"-20 nut trap (2 mm floor) |
| RigAdapter | 1/4" bolt → 2-finger GoPro knuckle | 17.4 cm³ | counterbored 1/4" head, M5 knuckle bolt, tilt axis 20 mm behind / 22 mm below |
| SurfaceMount | 3-finger knuckle + base | 36.2 cm³ | 80×56×10 base, 2 strap slots (25 mm straps/zip ties for nets, fences), Ø32 pole saddle, 4× countersunk Ø4.5 screws (walls, posts) |
| CasingTub | weather housing body | 359 cm³ | V front parallel to the phone walls, flat back, 3 mm walls, floor clamped between Holder and RigAdapter by the same 1/4" bolt, 2 drains Ø5, cable gland Ø14 at the back, 2 M3 lid bosses |
| CasingLid | roof | 170 cm³ | ridge follows the tilt, 15 mm rain eave over the camera windows, 8 mm rear overhang, locating lip on front + ends, 2× M3 |
| WindowPC ×2 | 2 mm clear polycarbonate | | glued/gasketed behind the 78×92 window openings |

Viz-only bodies: PhoneR / PhoneL (2) with camera bumps (right flipped, bump low), BandA/B elastic bands on the mushroom hooks. Fit-check envelopes PhoneMax / PhoneThin are hidden.

Checks: no body intersects any other (holder, phones max/thin, bands, tub, lid, windows, adapter, mount).

Open items:
- The holder (330 mm) and casing (~370 mm) are wider than a 256 mm bed. To print them on one, split at x = 0 with a dovetail/bolted joint, or print diagonally on a 350 mm bed.
- The window top bridge is 62 mm, which needs support or a 45° chamfer roof.
- Lid seal: add a 2 mm EPDM cord in the rim, and a rear lip.
- Heat: the housing is closed, so plan vents behind a baffle, or a white finish.

---

## 6. v4 (replaces the box casing of section 5; that version is saved as phone_rig.v3_boxcasing.sc)

**Why the band was replaced:** v3's band intersected the holder in 6 places (it went through the lip, the ledge and the hooks). The earlier "clear" check merged bodies instead of intersecting them, so it missed this. Geometrically, a band anchored outside the lip never touches a thin phone.

**Retention: StrapA/B (×4), silicone or TPU 60A, pin-and-tuck**
- The T-bar end (Ø3.6 × 16) is captured under the ledge. It cannot pull through the 11 × 9.5 ledge slot, which sits right behind the phone.
- The strap lies flat on the screen at the phone's own thickness, passes through the 2 mm flange notch and wraps it with a concentric R1.5/R3.1 bend, then hooks on a Ø5 pin with a Ø9 × 1.6 head. It has 2 holes, 7 mm apart.
- Every phone from 8 to 18 mm is pressed into the wall and the ledge.
- Verified: strap ∩ holder = empty, strap ∩ phone = empty.

**Cover: slim magnetic V-shell, tool-free**
- It follows the holder's outline. The outer end corner is R28 G2, concentric with the wall tip's R25. Inner radii equal outer radii minus the wall.
- R6 silhouette round all around.
- 2.5 mm walls, 3 mm roof.
- A brow over the camera face (2.5 mm, down to z = 92 local) acts as a rain visor and hides the pins.
- Six Ø6 × 2 N52 magnets in the holder flange and six in the cover roof (pockets Ø6.2 × 2.1).
- Cone-shaped arch over the tripod hub, concentric with the hub (offset 2.5 mm).
- The hem is trimmed level at z = 10.8, leaving a 0.8 mm shadow gap above the base web. It is open at the bottom for drainage and airflow.
- Volume 170 cm³.

**Holder changes**
- Wing-tip sweeps (R25 top, R22 bottom) are curvature-continuous (G2).
- The bottom hooks and the under-ledge tunnel are removed.
- Magnet seats added.

**Known limits**
- The apex R16 stays circular: the G2 solver fails on its tangent chain.
- The flange-notch corner on the camera side stays sharp: the kernel cannot blend into the R2.5 outer round.
- The inner crease of the cover's back V is not blended yet.
- It is rain-shedding, not sealed. Do not claim an IP rating.

---

## 7. v4.1 UX additions

All checks below are pairwise intersection tests; every pair is empty.

- **End-stop shims** (optional loose accessories, hidden in the assembly; StopShim6 and StopShim12, 6 and 12 mm, laid flat in print orientation at y = -170): each has a Ø4 peg that drops into a Ø4.3 hole in the ledge next to the stop. They slide the phone along so the lens is centred in the window. A dry-run install of the 12 mm shim gives zero overlap with the holder.
- **Cable exit:** a U-arch notch (12 wide, R6 top) at the bottom of each cover end cap, for a right-angle USB-C cable from the phone's port at the wing tip.
- **Vents:** 4 louvers per wing in the cover's back panel, 80 × 3 mm, angled 45° down and outward so rain can't enter; heat exits up and back.
- **Pull tab:** 20 × 5 mm lip at the cover's back hem, R3/R1.5, for lifting the cover off its magnets.
- **Tilt scale:** ticks at -10° to +30° in 10° steps (long tick = 0°), 0.4 mm deep on the mount's outer finger. The adapter finger's front edge is the pointer.
- **Bubble level:** Ø10.3 × 3.5 pocket on the mount base for a Ø10 bubble vial (glue in), with a 1.5 mm floor above the pole saddle.

## 8. Printing

The model is not split. If your bed is smaller than about 340 mm, cut the Holder and Cover in the slicer (Bambu Studio / PrusaSlicer Cut tool) on the plane x = 0, the YZ plane through the apex, using dowel or dovetail connectors. With a big enough bed, print each in one piece.

| Part | Material | Orientation | Notes |
|---|---|---|---|
| Holder | PETG / ASA | flat base down | 4 walls, 30% gyroid; supports only under the window top (62 mm bridge) |
| Cover | PETG / ASA | roof down | louvers are 45°, so they print without support |
| RigAdapter, SurfaceMount | PETG | plate down | 100% infill around the knuckles |
| Straps ×4 | TPU 85A (or cast silicone) | flat, as a strip | T-bar printed integrally |
| Shims | PETG | flat (as placed) | |

**Hardware:**
- 12 × N52 6×2 mm magnets (CA glue; check polarity before gluing)
- 1 × 1/4"-20 nut and a 12 mm screw
- 1 × M5 × 20 thumb screw and nut (GoPro knuckle)
- 1 × Ø10 bubble vial
- optional: right-angle USB-C cables

## 9. Final version (v4.2)

- Removed the L/R letters and phone icons from the wing faces. Seen from behind they read backwards, and the straps covered them.
- Cleanup:
  - deleted the old elastic-band features (BandPath/VizBand/Viz_drop_oldbands)
  - deleted the PhoneMax/PhoneThin fit-test envelopes
  - deleted the original imported STEP component (holder_ref)
- Renamed parameter `cs_t` to `adapter_gap` (old casing floor, now 0).
- Body names:
  - Printed parts: Holder, Cover, RigAdapter, SurfaceMount, Strap_R1/R2/L1/L2, Accessory_StopShim_6mm/12mm (hidden in the assembly)
  - Display only, not printed: Display_Phone/Bump/Lens_*
- Checked that the model rebuilds with no errors at yaw 38° / tilt 13° (dry run).
- Print files are in `export/`:
  - `openstadium_holder.3mf`, `openstadium_cover.3mf`, `openstadium_rig_adapter.3mf`, `openstadium_surface_mount.3mf`
  - `openstadium_strap_print4_TPU.3mf` (print it ×4)
  - `openstadium_stop_shims_optional.3mf`
  - `openstadium_v4_printables.step` (all printed parts, for editing elsewhere)
