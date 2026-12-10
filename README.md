# OpenStadium

**OpenStadium** is an open-source project for filming sports with the phones you already own: two phones mounted side by side give a wide view of the whole pitch, like the dedicated sports cameras do, without the price tag.

It is planned as a full project: hardware, capture app, stitching and match video. **Right now, only the first piece exists: the CAD for the phone mount.** Everything else is on the roadmap below.

![OpenStadium Phone-Mount, camera side](images/assembly-front.png)

▶ **[Watch the 15-second demo](demo.mp4)**: the mount, its features, and how it covers a pitch from one touchline.

---

## Status

| Piece | Status |
|---|---|
| **Phone-Mount (hardware, CAD)** | ✅ Done (rev A): printable parts, STEP/STL/3MF, engineering drawings |
| Capture app (synchronised recording on both phones) | 🔲 Planned |
| Stitching (two views into one panorama) | 🔲 Planned |
| Match video / analysis | 🔲 Planned |

---

## OpenStadium Phone-Mount

A 3D-printed cradle that holds two phones back-to-back in a **V**, so their main cameras point **83° apart** (41.5° to each side) and **tilted 10° down**. The views overlap in the middle, which is what you need to stitch them into one wide shot of the field.

| | |
|---|---|
| ![Cradle with the cover off](images/assembly-open.png) | ![Rear, with the weather cover](images/assembly-rear.png) |
| Cover off: the phones held by the straps | Rear: magnetic weather cover with vent louvers |

**Highlights**
- **No tools needed to load a phone:** TPU straps hold each phone against the wall and the ledge. Fits phones up to 178 × 84 mm and 8–18 mm thick (case included).
- **Magnetic weather cover:** six magnet pairs hold it on, louvers let heat out, and cable notches let you charge during the match. It sheds rain but is **not waterproof**.
- **Mount it anywhere:** a standard ¼"-20 tripod thread, a GoPro-style tilt hinge (−10° to +30°, with a scale), and a base that screws, straps or zip-ties onto fences, posts (Ø20–32) or net frames. It has a bubble level so you can set it straight.
- **Optional stop shims:** a 6 or 12 mm spacer pegs into a small hole next to each wing's end stop and moves the phone further out along the wing. Use one if your lens sits too close to the window edge, or to line up the lenses of two different phones. [How and where they go →](cad/parts/05_stop-shims)

  <img src="cad/parts/05_stop-shims/shim-in-use_closeup.png" width="60%" alt="12 mm stop shim (orange) installed between the end stop and the phone">

### Parts

Every part folder has a **STEP** file (for editing in any CAD program), an **STL** and a **3MF** (ready to print, already laid in print orientation), the **drawing (PDF)** and a **render**.

| # | Part | Qty | Material | Folder | Drawing |
|---|---|---|---|---|---|
| 01 | Phone Cradle | 1 | PETG / ASA | [`cad/parts/01_phone-cradle`](cad/parts/01_phone-cradle) | OSPM-01 |
| 02 | Weather Cover | 1 | PETG / ASA | [`cad/parts/02_weather-cover`](cad/parts/02_weather-cover) | OSPM-02 |
| 03 | Tripod & Surface Mount (rig adapter + surface base) | 1 + 1 | PETG | [`cad/parts/03_tripod-surface-mount`](cad/parts/03_tripod-surface-mount) | OSPM-03 |
| 04 | Retention Strap | 4 | TPU 85A | [`cad/parts/04_retention-strap`](cad/parts/04_retention-strap) | OSPM-04 |
| 05 | Stop Shims 6 / 12 mm (optional) | as needed | PETG | [`cad/parts/05_stop-shims`](cad/parts/05_stop-shims) | n/a |

<p>
  <img src="cad/parts/01_phone-cradle/phone-cradle.png" width="32%" alt="Phone cradle">
  <img src="cad/parts/02_weather-cover/weather-cover.png" width="32%" alt="Weather cover">
  <img src="cad/parts/03_tripod-surface-mount/tripod-surface-mount.png" width="32%" alt="Tripod and surface mount">
</p>

The full drawing set (4 sheets, ISO first-angle, ISO 2768-m general tolerances) is in [`cad/drawings/OpenStadium_Phone-Mount_drawings.pdf`](cad/drawings/OpenStadium_Phone-Mount_drawings.pdf).

### Hardware you need

- 12 × N52 neodymium disc magnets, Ø6 × 2 mm (CA glue; **check polarity before gluing**)
- 1 × ¼"-20 screw, 12 mm, plus a ¼"-20 nut (rig adapter to cradle)
- 1 × M5 × 20 thumb screw + nut (tilt hinge)
- 1 × Ø10 mm bubble vial (optional)
- Optional: right-angle USB-C cables, 25 mm hook-and-loop straps or zip-ties for the surface base

### Printing

| Part | Orientation | Notes |
|---|---|---|
| Cradle | flat base down | 4 walls, ~30 % gyroid; support only under the window top (62 mm bridge) |
| Cover | roof down | the louvers are 45°, so no support needed |
| Rig adapter, surface base | flat face down | solid (100 %) around the hinge fingers |
| Straps ×4 | flat | TPU 85A, 100 % infill |
| Shims | flat | |

The cradle and cover are about **337 mm wide**. If your bed is smaller, cut them in the slicer on the plane **X = 0** (the centre line of the V) with dowel or dovetail connectors.

---

## Repository layout

```
openstadium/
├── README.md
├── images/                      # renders of the full assembly (phones shown for reference only)
└── cad/
    ├── parts/                   # ready-to-use files, one folder per part
    │   └── 0X_<part>/           #   <part>.step / .stl / .3mf, OSPM-0X drawing (PDF), render (PNG)
    ├── drawings/                # the full 4-sheet drawing set (PDF)
    ├── openstadium_phone-mount_all-parts.step   # the assembled mount in one STEP (cradle, cover, mount, 4 straps)
    └── workspace/               # the SolidCraft source
        ├── openstadium_phone-mount.sc           # parametric design + drawings (open in SolidCraft)
        └── DESIGN_NOTES.md                      # design history, decisions and checks
```

The phone models in the workspace and the assembly renders are display-only stand-ins. They are not part of the product and are not exported.

To change the design (yaw angle, tilt, phone size and so on), open `cad/workspace/openstadium_phone-mount.sc` in SolidCraft and edit the parameters. The drawings live in the same file.

---

## Contributing

Ideas, print reports and photos of your setup are very welcome. Please open an issue. When you report a print, include your printer, material and settings.

**Author:** Arsh ([@iamdyeus](https://github.com/iamdyeus))

---

## License

The OpenStadium hardware (CAD, print files, drawings and images) is licensed under the **[CERN Open Hardware Licence v2, Strongly Reciprocal](LICENSE)** (`CERN-OHL-S-2.0`), an OSI-approved open-source licence.

You may use, study, modify, make and sell the mount. If you distribute the design or products made from it, modified or not, you must share your design source under the same licence.
