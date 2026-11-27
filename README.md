# RJ45 Breakout

A small two-layer board that breaks a shielded RJ45 (8P8C) jack out to a 2.54 mm pin header: the eight
contacts go to header pins 1–8 and the jack shield goes to pin 9. Use it to put an Ethernet, RS-485,
DMX, CAN or any other RJ45-cabled signal onto a breadboard, a scope probe or jumper wires.

Designed in the [fabPlane desktop app](https://fabplane.com) ([fabdesk](https://github.com/fabPlane/fabdesk)):
the netlist was written as `circuit.netlist.json`, then built, placed, autorouted, DRC-checked and exported
with fabPlane's own tools.

![3D render](renders/iso.png)

> **Prototype status:** routed, KiCad DRC clean (0 errors, 0 warnings, 0 unconnected). It has not been
> manufactured or bench-tested yet.

## Pinout

| Header pin | Jack contact | T568B wire colour | 10/100BASE-T |
| ---: | ---: | --- | --- |
| 1 | 1 | white/orange | TX+ |
| 2 | 2 | orange | TX− |
| 3 | 3 | white/green | RX+ |
| 4 | 4 | blue | — |
| 5 | 5 | white/blue | — |
| 6 | 6 | green | RX− |
| 7 | 7 | white/brown | — |
| 8 | 8 | brown | — |
| 9 (SH) | shield | drain / shield | — |

The header pins are labelled `1`–`8` and `SH` on the silkscreen. The board is a straight pass-through:
there are no magnetics, termination or ESD parts, so add those yourself if you connect it to a live
Ethernet PHY.

## Board

| | |
| --- | --- |
| Size | 30 × 32 mm |
| Layers | 2, 1.6 mm |
| Tracks | 0.2 mm minimum width, 0.89 mm minimum clearance |
| Smallest drill | 0.89 mm |
| Parts | all through-hole |

![Jack opening at the board edge](renders/jack-front.png)

## Bill of materials

| Ref | Part | Footprint |
| --- | --- | --- |
| J1 | Amphenol RJHSE-5380, shielded RJ45 8P8C jack, no LEDs, through-hole | `Connector_RJ:RJ45_Amphenol_RJHSE5380` |
| J2 | 1×9 2.54 mm male pin header | `Connector_PinHeader_2.54mm:PinHeader_1x09_P2.54mm_Vertical` |

KiCad's stock library has no 3D model for the RJHSE-5380, so the board uses the pad-compatible
RJHSE-538X model (the same housing with LED windows) for renders. The footprint and BOM are the 5380.

## Files

- `circuit.netlist.json`: fabPlane netlist source (parts, footprints and nets)
- `board.kicad_pcb`, `board.kicad_sch`, `board.kicad_pro`: KiCad project (KiCad 10)
- `fabdesk.json`: fabPlane project settings
- `exports/gerbers/`: Gerbers and Excellon drill files
- `exports/fabrication.zip`: Gerbers and drills, ready to upload to a board house
- `exports/bom.csv`, `exports/positions.csv`: BOM and placement data
- `exports/schematic.pdf`: schematic
- `renders/`: top, bottom and 3D renders, a PCB SVG and a GLB model
- `reports/drc.json`, `reports/erc.json`: KiCad DRC and ERC results

## Rebuilding it in fabPlane

Open this folder as a fabPlane project, or replay the same tool calls an agent makes over fabPlane's MCP
server (`fabplane mcp --desktop`):

1. `circuit_build` to build the KiCad project from `circuit.netlist.json`
2. `circuit_place` with J1 at (11.44, 8.5) mm and J2 at (4.84, 27) mm rotated 90°
3. `route_run` to autoroute (10/10 connections routed)
4. `verify_drc` and `verify_erc`
5. `export_gerbers`, `export_drill`, `export_bom`, `export_pos` and `export_zip`

ERC reports one warning, `lib_symbol_mismatch` on J1, which only means the embedded symbol differs from
the copy in the installed library.

## License

Hardware design files are licensed under the [CERN Open Hardware Licence v2 – Permissive](LICENSE)
(CERN-OHL-P-2.0).
