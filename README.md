# Directional Coupler Enclosure

A 3D-printable enclosure for an HF directional coupler (through-line power / SWR monitor). The box houses two FT114 ferrite-core transformers; the main line passes through on two **SO-239** bulkhead connectors, and two panel-mount **BNC** connectors bring the coupled (directional sample) ports out to instrumentation.

This repo is the **enclosure** — the printed base and lid, the panel cutouts, and the lid register. The coupler windings and wiring are not part of this design; see *Assembly* below.

![Printed directional coupler enclosure](renders/printed_part.jpg)

## How it works

A directional coupler samples a little of the forward and reflected RF on a transmission line so power and SWR can be measured. This enclosure is the mechanical half:

- **Main line** — passes through the box on two **SO-239** (UHF) bulkhead connectors, one in each end wall.
- **Coupled ports** — two **BNC** panel-mount connectors (D-hole) in the side walls bring the directional samples out.
- **Cores** — two **FT114** ferrite toroids (Fair-Rite material 43, NiZn) sit on the cavity floor. The transformer wires run straight from each connector's centre terminal to the cores — **no coax inside the box**.

## Key dimensions

| Parameter | Value |
|---|---|
| Internal cavity (L × W × H) | 85 × 60 × 38 mm |
| Wall thickness | 2.5 mm |
| Outer footprint | 90 × 65 mm |
| Overall height (with lid) | 43.5 mm |
| SO-239 panel bore | Ø16 mm; mounting holes Ø3.5 mm on 18.0 mm centres |
| BNC panel hole | Ø9.4 mm D-hole, flat 5.5 mm |
| Ferrite cores | 2 × FT114 (OD 29 / ID 19 / H 7.5 mm) |

The full build spec — tolerances, lid register, and fastener details — is in [SPEC.md](SPEC.md).

## Lid register & fastening

- The lid carries a continuous **lip-and-recess register**: a rim drops into the cavity and centres the lid in X/Y before the screws are tightened. It is a slip fit (~0.3 mm total lost motion); adjust the `lip_clr` parameter for a tighter or looser register.
- Four corner bosses accept **M3 brass heat-set inserts**; the lid is clamped with four **M3 countersunk screws** (ISO 10642) so the heads sit just below the surface.

## Printing

Tested on an **Elegoo Centauri Carbon 2** in **black PETG** (Elegoo PETG PRO, 240 °C / 70 °C):

- 0.2 mm layers, 3 walls, 15% infill, no brim.
- `stl/coupler_base_v11.stl` and `stl/coupler_lid_v11.stl` are per-body and watertight.
- `stl/coupler_plate_v11.stl` is base + lid flipped face-down on a single plate, for one-plate slicing.

## Assembly

1. Heat-set four M3 brass inserts into the corner bosses.
2. Wind the two FT114 cores for your band and power level — the turn count is not specified here, since it depends on your coupler design.
3. Wire each connector's centre terminal straight to the cores; no coax runs inside the box.
4. Drop the lid onto its lip and tighten the four M3 screws.

## Repository contents

| Path | Description |
|---|---|
| `directional_coupler_v11.sc` | Parametric SolidCraft design source |
| `SPEC.md` | Full build specification (dimensions, connectors, tolerances) |
| `stl/` | Print-ready STLs — base, lid, and one-plate layout |
| `renders/` | Renders and a photo of the printed part |

> **SolidCraft version:** the `.sc` source uses SolidCraft design **format 88** and requires **SolidCraft 0.61.0 or newer**. The STL files print on any slicer and printer — no SolidCraft needed.

## License

MIT — see [LICENSE](LICENSE).

## Author

Jason Milldrum (NT7S) — [github.com/NT7S](https://github.com/NT7S)