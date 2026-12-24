# sample-ldo — 5 V → 3.3 V power indicator

Small 2-layer board (32 × 20 mm): a 2-pin 5 V input header feeds an AMS1117-3.3 LDO with
10 µF input and output capacitors, and a green LED with a 330 Ω resistor lights when 3.3 V is present.

![3D view](renders/board-3d-perspective.png)

| Top copper | Bottom (GND pour) |
|---|---|
| ![Top copper](renders/top-copper.png) | ![Bottom GND pour](renders/bottom-gnd-pour.png) |

## Parts

| Ref | Value | Footprint | Qty |
|---|---|---|---|
| J1 | 5V_IN header (pin 1 = +5V, square pad; pin 2 = GND) | Connector_PinHeader_2.54mm:PinHeader_1x02_P2.54mm_Vertical | 1 |
| U1 | AMS1117-3.3 | Package_TO_SOT_SMD:SOT-223-3_TabPin2 | 1 |
| C1, C2 | 10 µF | Capacitor_SMD:C_0805_2012Metric | 2 |
| R1 | 330 Ω | Resistor_SMD:R_0603_1608Metric | 1 |
| D1 | Green LED | LED_SMD:LED_0805_2012Metric | 1 |

## Design notes

- Nets: +5V, +3V3, GND, LED_A. LED current ≈ 3–4 mA.
- Rules: 0.5 mm tracks, 0.2 mm clearance, 0.8/0.4 mm vias.
- All signal copper on F.Cu; B.Cu is a full GND pour stitched with two vias.
- KiCad DRC: 0 errors, 0 warnings, 0 unconnected. ERC clean. Schematic ↔ PCB parity matched.

## Files

- `board.kicad_pro` / `board.kicad_sch` / `board.kicad_pcb` — open in KiCad or fabPlane Desktop.
- `circuit.netlist.json` — the declarative netlist used by fabPlane `circuit_build`.

Made with fabPlane v0.4.76 (bundled KiCad 10.99).
