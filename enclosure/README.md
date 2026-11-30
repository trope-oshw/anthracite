# Enclosure

Sheet-metal enclosure of Anthracite: a top shell and a bottom shell, 1.5 mm
thick.

| File | Content |
|---|---|
| `anthracite-enclosure.step` | Both shells as an assembly. This is the reference for manufacturing. |
| `anthracite-enclosure_assembly.pdf` | Assembly drawing |
| `anthracite-enclosure_hole-layout.pdf` | Hole layout drawing |
| `anthracite-enclosure-top.sc` | Parametric model of the top shell (SolidCraft) |
| `anthracite-enclosure-bottom.sc` | Parametric model of the bottom shell (SolidCraft) |
| `anthracite-enclosure.sc` | Parametric model of both shells in the assembled position (SolidCraft) |
| `panel-artwork.dxf`, `.svg`, `.png` | Artwork for laser marking, with the Anthracite name and the Trope logo removed |

## SolidCraft models

The three `.sc` files open in [SolidCraft](https://solidcraft.io), a parametric
CAD application released under MIT OR Apache-2.0
([source](https://github.com/tangency-labs/solidcraft),
[releases](https://github.com/tangency-labs/solidcraft/releases)). They were
saved with SolidCraft 0.52.0, in file format `solidcraft/75`. SolidCraft
0.51.2 opened them with the warning "Saved by a newer SolidCraft" and rebuilt
them without errors, with the same volumes and surface areas. Older releases
were not tried.

Each model has a feature timeline driven by named parameters. The top shell
has 26 user parameters, for example `enc_width`, `pot_pitch_x` and
`jack_hole_d`, and 18 sketch dimensions (`d1`, `d2` and so on) whose
expressions refer to them. The bottom shell has 36 user parameters, for
example `tab_width` and `boss_height`, and 26 sketch dimensions. Change a
parameter and the shell rebuilds. Some changes to the bottom shell break
fillets on its screw tabs; the notes below say which.

`anthracite-enclosure.sc` holds both shells, each in its own component with
its full timeline. Eight parameters have one definition shared by both
shells: `sheet_t`, `bend_r`, `k_factor`, `enc_width`, `enc_depth`,
`enc_height`, `side_screw_from_end` and `side_screw_from_bottom`. The model
has 54 user parameters and 44 sketch dimensions, 98 in all. It places the
shells where the STEP file has them: the bottom shell 0.5 mm down, and the
top shell turned 180° about Z and raised by `enc_height - sheet_t - 0.5 mm`
(38 mm, with `enc_height` at 40 mm). The end walls of the bottom shell reach
the underside of the top panel, and still did after `enc_height` was changed
to 44 mm. The file holds copies of the two timelines and has no link to the
shell files, so an edit in one file stays in that file.

The models were rebuilt in SolidCraft from the Autodesk Fusion design that
the STEP file was exported from. SolidCraft 0.52.0 measured them against the
STEP file on 2026-11-30:

| | Top, STEP | Top, model | Bottom, STEP | Bottom, model |
|---|---|---|---|---|
| Volume (mm³) | 26170.5226 | 26170.5226 | 19718.9887 | 19718.9887 |
| Surface area (mm²) | 36198.8674 | 36198.8674 | 27350.9225 | 27350.9225 |
| Bounding box (mm) | 66 × 128 × 40 | 66 × 128 × 40 | 63 × 126 × 38.5 | 63 × 126 × 38.5 |
| Cylindrical faces | 27 | 27 | 54 | 54 |
| Cylinders, counted by axis line and radius | 22 | 22 | 40 | 40 |

In `anthracite-enclosure.sc`, each shell matches its body in the STEP
assembly. A surface comparison in SolidCraft 0.52.0 (`inspect.compare`,
tolerance 0.001 mm) found a largest deviation of 0.0002 mm, and the bounding
boxes and centres of mass agree to four decimals:

| | Bounding box, min (mm) | Bounding box, max (mm) | Centre of mass (mm) |
|---|---|---|---|
| Top shell | (−33, −64, −0.5) | (33, 64, 39.5) | (0, 0.2687, 27.8235) |
| Bottom shell | (−31.5, −63, −0.5) | (31.5, 63, 38) | (−0.0012, −0.7930, 7.4336) |

Notes:

- `anthracite-enclosure-top.sc` and `anthracite-enclosure-bottom.sc` each
  hold one shell in its own coordinates. Open `anthracite-enclosure.sc` for
  the assembled position.
- The sketch `panel_artwork` in the top model holds the outlines from
  `panel-artwork.dxf`, placed on the top face. It has no constraints and does
  not follow the parameters. Its outer frame keeps its size from the DXF,
  60.7 × 128.2 mm, and runs 0.1 mm past each end of the top panel.
- SolidCraft 0.52.0 exports the flat pattern, the DXF and the bend table of
  the top shell. The flat pattern measures 141.0004 × 128 mm, with two 90°
  bends of R1.25 mm and the R4 mm flange corners in its outline.
- For the bottom shell, SolidCraft 0.52.0 refuses the flat pattern, the DXF
  and the bend table, and shows one sheet-metal warning on `bosses_px`. The
  four bosses on the screw tabs are solid features added after the
  sheet-metal features, and SolidCraft 0.52.0 refuses a flat pattern for a
  body changed that way. The 3D shape matches the STEP file. With
  `bosses_px`, `bosses_nx`, `boss_root_fillets` and `tab_hole_edge_fillets`
  suppressed, SolidCraft 0.52.0 gives a flat pattern of 90.0004 × 198.0004 mm
  with six 90° bends of R1.25 mm. That flat pattern has no bosses.
- In SolidCraft 0.52.0, some parameter changes leave up to three fillets on
  the screw tabs of the bottom shell (`boss_root_fillets`,
  `tab_hole_edge_fillets`, `tab_top_fillets`) without their edges, and
  SolidCraft asks for the edges to be picked again. This happened after
  changes to `enc_width`, `enc_depth`, `side_screw_from_end`, `tab_width`,
  `tab_slot_w`, `bot_end_inset`, `bot_side_clearance` and `sheet_t`. Not
  every parameter was tried. The top shell rebuilt without errors after every
  change tried, and the bottom shell after changes to `enc_height`,
  `boss_height`, `tab_height` and `bend_r`.
- The flat pattern of the top shell has not been checked against a
  manufactured part. Order from the STEP file and the drawings.
