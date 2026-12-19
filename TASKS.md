# OffThisRock — Open Work Packages (Mr. Bugout)

Core vehicle layout, staging logic, and baseline envelopes for **Bugout Bubba** (4-crew lunar emergency evacuation vehicle) are locked for v1. Contributors are invited to claim discrete CAD, thermal, structural, visualization, or graphics packages below.

**How to claim a package**
1. Comment on the matching **GitHub Issue** to claim a package (and coordinate if you want to split it up).
2. Follow the CAD export standards in this repo's Assets README when submitting STEP / FreeCAD files.
3. Use the pinned Welcome Discussion for general questions, ideas, or alternative approaches.
4. All working submissions earn their personal **OffThisRock Space Architect License**, issued by call sign

| ID | Package | Track | Status |
| :--- | :--- | :--- | :--- |
| **PKG-01** | Crew Cabin Interior & Couches | CAD | Open |
| **PKG-02** | Landing Leg Crush-Core Kinematics | CAD | Open |
| **PKG-03** | Umbilical & Surface Ladder Rigging | CAD | Open |
| **PKG-04** | Sunshade Skirt & Toroid Ceiling | Thermal | Open |
| **PKG-05** | 31+19+12 Interstage & PAF Details | Structural | Open |
| **PKG-06** | Photorealistic Lunar & Orbit Renders | Visual | Open |
| **PKG-07** | Video Still Callout Annotations (Starter) | Graphics | Open |

---

## PKG-01 — Crew Cabin Interior & Couches (`CAD`)
* **Locked Envelope:** 4.0 m diameter SS304L crew capsule, 6.7 m tall, sized for 1–4 crew emergency ascent and direct ballistic Earth re-entry.
* **Scope:**
  * 4-seat shock-attenuating couch layout inside the pressure hull
  * ECLSS scrubber rack, suit stowage, and ingress hatch clearance
* **Deliverable:** Parametric FreeCAD / STEP sub-assembly matching the capsule envelope.

## PKG-02 — Landing Leg Crush-Core Kinematics (`CAD`)
* **Locked Envelope:** 8.2 m landed stance, 1.5 m contact whiskers, legs folded vertically inside an 8.0 m Starship V4 payload bay envelope.
* **Scope:**
  * 4-leg deployment hinge geometry and honeycomb crush-core cartridge sizing
  * Slope tip-over stability and footpad bearing-area check
  * Local clearance check if the 4 × Ø600 mm main-engine nozzles later grow from 900 mm (65–70% contoured bell) to ~1,051 mm (80% Rao bell)
* **Deliverable:** Articulated STEP assembly (stowed & deployed) plus stroke/clearance notes.

## PKG-03 — Umbilical & Surface Ladder Rigging (`CAD`)
* **Locked Envelope:** Propulsion core 1,900 mm tall (1,150 mm radius), sphere ring radius 2,230 mm; 4 × cardinal jettisonable battery pods (440 × 340 × 300 mm, 800 kg total).
* **Scope:**
  * Quick-disconnect methalox and surface-power umbilical interface (compatible with keeping the ZBO cryocooler pallet separate on the lunar pad)
  * Crew ingress ladder layout and dust-mitigation clearances
* **Deliverable:** STEP geometry integrated with the octagonal propulsion stage.

## PKG-04 — Sunshade Skirt & Toroid Ceiling (`THERMAL`)
* **Locked Architecture:** Separated reflective sunshade skirt (attached to the conical adapter ring) plus surface-mounted MLI; active ZBO cryocooler and radiator remain on a separate surface pallet during standby.
* **Scope:**
  * MLI deployment rigging and standby thermal geometry around the 8-sphere methalox tank ring
  * Standby heat-leak audit (14-day lunar day/night cycle) and passive boil-off check across a ~3–4 day emergency return dash
* **Deliverable:** Thermal node summary sheet + rigged STEP geometry.

## PKG-05 — 31+19+12 Interstage & PAF Details (`STRUCT`)
* **Locked Envelope:** 12-strut conical payload attach fitting (PAF) truss above the 31+19+12 modular Standard Candle transfer stack (19-pack hex bundles, 1.15 m across), sized for an 8.0 m Starship V4 payload bay.
* **Scope:**
  * Separation-bolt and conical PAF joint detailing
  * Primary thrust-load paths through the interstage tiers and adapter rings
  * Optional secondary trade: compare local mass savings from hollowing or substituting SS304L rings (without changing the locked 12.99 t liftoff / 12.19 t post-MLO dry-mass baseline)
* **Deliverable:** Structural STEP detail + component mass breakdown.

## PKG-06 — Photorealistic Lunar & Orbit Renders (`VISUAL`) — *good first issue*
* **Scope:**
  * Blender or FreeCAD lighting passes with lunar regolith, Earthshine, and deep-space contrast
  * Hero scenes: lunar descent/landing, battery-pod drop in MLO, pre-entry bus separation, and ballistic re-entry
* **Deliverable:** 1920×1080 (or 4K) PNG stills and/or short animation loops.

## PKG-07 — Video Still Callout Annotations (`GRAPHICS`) — *good first issue*
* **Scope:**
  * Add clean engineering leader lines and part labels onto the 13 raw Mr. Bugout FreeCAD stills (1920×1080, `#0f1217` background)
  * Match video palette: cyan `#38bdf8` for primary structure, amber `#f59e0b` for staged/jettisoned hardware, off-white `#f1f5f9` for labels
* **Deliverable:** Editable source file (draw.io / SVG) + flat 1920×1080 PNGs.
