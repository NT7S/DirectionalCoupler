# Directional coupler enclosure — build spec (v11)

Units: mm. Design file: `directional_coupler_v11.sc` (SolidCraft 0.61.0, design format 88).
Printed bodies: `Base` and `Lid`. Everything else is a reference fit envelope.
v10 → v11 revision (2026-12-06, after Jason test-fit the first print): BNC bore resized to the
measured jack, floor pedestals deleted (flat floor), and the lid's interfering outer skirt replaced
by a lip-and-recess register. v10 preserved as `directional_coupler.sc.bak_v10`.

## Outer / inner box
| Item | Value |
|---|---|
| Internal cavity (L x W x H) | 85 x 60 x 38 |
| Wall thickness `t` | 2.5 |
| Outer footprint | 90 x 65, height to wall top 40.5 |
| Lid plate `lid_t` | 3.0, sits on wall top (40.5 to 43.5) |
| Cavity floor | flat at z = 2.5 (pedestals removed in v11) |

## Lid register — lip and recess (v11)
The v10 outer skirt (four rails hanging at the box outer edge) interfered with the wall tops and
did not register the lid; it was deleted. In its place the lid carries a continuous lip rim that
drops into the cavity, which is the recess:
| Item | Value |
|---|---|
| Lip thickness `lip_t` | 1.0 |
| Lip height `lip_h` | 2.0 (hangs from lid underside z 40.5 down to 38.5) |
| Per-side clearance `lip_clr` | 0.15 — lip outer face to cavity wall |
| Lip outer envelope | 84.7 x 59.7 (cavity 85 x 60 minus 2 x `lip_clr`) |
| Recess | the box cavity opening (85 x 60); lid seats on the wall-top rim, lip centres it in X/Y |
| Lip-to-boss clearance | 0.35 — lip inner face clears the Ø11 corner bosses |

The lip is a slip fit: the lid drops in, is centred in X/Y with ~0.3 mm total lost motion, and is
then clamped by the four screws. `lip_clr` is the lever if the fit is too tight or loose.

## Lid fastening (4 corners)
| Item | Value |
|---|---|
| Boss diameter `boss_d` | 11, from floor to wall top |
| Insert bore `insert_hole` x `insert_len` | 4.5 dia x 6.0 deep from the boss top, for an M3 brass heat-set insert (`insert_od` 4.6) — wall left around the insert 3.25 mm |
| Clearance hole through lid `screw_clr` | 3.4 (ISO 273 normal fit), through the full `lid_t` |
| Countersink | 90° cone, `head: "ISO 10642"` for M3 (dk 6.72, k 1.86); with `head_gap` 0.3 the recess opens Ø7.32 at the lid top and is 1.96 deep, so the head sits 0.3 mm below the surface and 1.04 mm of lid material remains under it |
| Corner inset `inset` | 7 from each inner wall; centres at (±35.5, ±23) |

## Connectors
SO-239 (CNARIO bulkhead, ASIN B0F1Y9FS9G) on the two end walls — **fit confirmed on the first print**:
- Panel bore `bore` = 16 dia through 2.5 wall, centred at height `cz` = 20.
- Flange `flange` = 25.3 sq (measured), `flange_t` = 2.3 outside the wall.
- 4 mounting holes `mh` = 3.5 dia, centres 9.0 from the bore axis (`sp` = 9) → 18.0 mm hole-to-hole, measured on the part.

BNC panel-mount on the two side walls — **resized in v11 to Jason's measured jack**:
- Jack circular bushing measured **Ø9.1** (Jason, 2026-12-06). Panel hole `bnc_hole` = **9.4**
  (Ø9.1 + 0.3 diametral slip clearance), at `bncx` = 22 from centre, height `cz` = 20.
- D-shaped: flat on top, `bnc_flat_w` = 5.5 wide (measured on the jack). Chord 3.811 from the axis,
  flat cuts 0.889 mm into the bore, opening 8.511 mm tall. The 0.15 radial clearance is far tighter
  than the v10 Ø12.8 hole, so the flat now engages positively with little lost motion.
- Hex nut envelope `bnc_nut` = 17.5 across flats, `nut_t` = 4 outside the wall.

## Ferrite cores
| Item | Value |
|---|---|
| FT114 (material 43 NiZn) | OD `core_od` 29.0, ID `core_id` 19.0, height `core_h` 7.5 |
| Core axis | along the coax (X), cores centred at `c1x` = -11 and `c2x` = +11, centre height `cz` = 20 |
| Floor | **flat** — the v10 `ped_d` x `ped_h` pedestals were deleted in v11 at Jason's request; cores/transformers now seat directly on the cavity floor |

No coax run inside the box — the transformer wires straight from each connector's centre terminal
to the cores.

## Printed volumes (v11, fine mesh)
| Body | Volume | Mass at ~1.27 g/cm3 |
|---|---|---|
| Base | 55,652.9 mm3 (55.65 cm3) | ~70.7 g |
| Lid | 17,897.3 mm3 (17.90 cm3) | ~22.7 g |

Both meshes watertight (0 non-manifold edges).

## Open assumptions
- BNC jack bushing Ø9.1 and flat 5.5 are measured on Jason's jack (2026-12-06); the Ø9.4 hole adds
  0.3 diametral clearance. If the jack is a press/slip difference, adjust `bnc_hole`.
- BNC bulkhead assumed isolated (Amphenol 31-10 style); a grounded variant changes whether the shell ties to the panel.
- Heat-set insert size assumed as the common M3 brass insert (OD 4.6 x 6 long, bore `insert_hole` 4.5). Not confirmed against the inserts actually owned.
- `head_gap` 0.3 gives the countersunk head 0.3 mm below the lid surface; set 0 for flush heads.
- `lip_clr` 0.15/side is a slip fit; raise for a looser drop-in, lower for a tighter register.
- Winding count / turns on the FT114 cores not modelled; with the pedestals gone the transformers sit on the flat floor.

## Print settings used for these parts
No brim, 0.2 mm layers, 3 walls, 15% infill, **black PETG (Elegoo PETG PRO, tray 2), 240/70**.

## Deliverables (v11)
- `coupler_base_v11.stl`, `coupler_lid_v11.stl` — per-body, watertight.
- `coupler_plate_v11.stl` — base + lid flipped face-down, for one-plate slicing.
- `directional_coupler_v11.sc` — current design; `directional_coupler.sc.bak_v10` — previous.