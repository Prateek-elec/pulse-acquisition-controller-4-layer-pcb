<div align="center">

<img src="docs/banner.png" alt="Pulse Acquisition Controller (4L)" width="100%"/>

**High-voltage pulse-acquisition controller with a 4–20 mA output, 4-layer version. A 4-layer, 245 × 185 mm PCB layout with 323 parts and 243 nets, placed and routed in Siemens PADS Professional.**

![layers](https://img.shields.io/badge/layers-4-a855f7?style=for-the-badge)
![parts](https://img.shields.io/badge/parts-323-3b82f6?style=for-the-badge)
![nets routed](https://img.shields.io/badge/nets%20routed-243%2F243-22c55e?style=for-the-badge)
![vias](https://img.shields.io/badge/vias-336-f97316?style=for-the-badge)
![PADS](https://img.shields.io/badge/PADS-Professional-0F4C81?style=for-the-badge)

</div>

---

<img src="docs/screenshots/all.png" alt="PADS Professional screenshot, all layers" width="100%"/>
<sub>Screenshot from PADS Professional with all layers shown.</sub>

## Highlights

- A large 323-part board routed on **4 layers**, with plane layers for ground and supply.
- Wide pours and traces up to 118 mil for the high-current paths.
- Its twin, the [2-layer version](https://github.com/Prateek-elec/pads-professional-pcb-layouts/tree/main/boards/pulse-acquisition-controller-2-layer) is the same circuit re-routed on 2 layers.
- 13.6 m of traces in 4,022 segments, from 3.9 mil at fine-pitch pins up to 118.1 mil for power.

> **About this repo.** This is a layout portfolio piece, placed and routed by me in PADS Professional. The design belongs to its owner and is shared with their permission: screenshots from PADS, images drawn from the board geometry, the numbers behind them, and the full PADS project under [Design files](#design-files). The other boards are collected in [pads-professional-pcb-layouts](https://github.com/Prateek-elec/pads-professional-pcb-layouts).

## Design files

The full PADS Professional project for this board: **[`pulse-acquisition-controller-4-layer-pads-project.zip`](design-files/pulse-acquisition-controller-4-layer-pads-project.zip)** (5.9 MB).

Unzip it and open `PCB/T200.pcb` in PADS Professional Layout (VX.2.12 or newer).

| Folder | What it holds |
|---|---|
| `PCB/Layout/` | Layout database: placement, traces, vias, planes, padstacks, cells |
| `PCB/Logic/` | Netlist and logic database |
| `PCB/Config/` | Design rules, DRC and plane settings |
| `CES/` | Constraint Editor data: net classes and clearances |
| `PCB/Work/` | PADS working copy, needed for the project to open |
| `*.prj` | Project file |

Log files were removed, and machine-specific user and computer names were replaced with neutral ones. The project was test-opened in PADS after cleaning.

Shared with the permission of the design's owner, who keeps all rights to it. You may open and study it, but do not manufacture or sell this board without the owner's permission.

## Screenshots from PADS Professional

These are screenshots of the finished layout, taken in PADS Professional. The image at the top shows all layers together.

<table>
<tr><td align="center" width="50%"><img src="docs/screenshots/L1.png" alt="Top layer"/><br/><sub>Top layer</sub></td><td align="center" width="50%"><img src="docs/screenshots/L2.png" alt="Layer 2"/><br/><sub>Layer 2</sub></td></tr>
<tr><td align="center" width="50%"><img src="docs/screenshots/L3.png" alt="Layer 3"/><br/><sub>Layer 3</sub></td><td align="center" width="50%"><img src="docs/screenshots/bottom.png" alt="Bottom layer"/><br/><sub>Bottom layer</sub></td></tr>
</table>

## At a glance

| | |
|---|---|
| Layers | 4 |
| Size | 245 × 185 mm |
| Area | 453.2 cm² |
| Parts | 323 (323 top, 0 bottom) |
| Pins | 880 SMD, 251 through-hole |
| Nets | 243 (243 fully routed) |
| Trace length | 13.63 m in 4,022 segments |
| Vias | 336 |
| Density | 0.71 parts/cm², 2.5 pins/cm², 0.74 vias/cm² |

## Layer stackup

| Layer | Role | Traces | Main direction | Widths | Copper areas |
|---|---|---|---|---|---|
| L1 (top) | Signal | 5.35 m, 2,868 segments | horizontal (35% H / 34% V / 30% 45°) | 3.9–118.1 mil | 1 ground plane, 5 power pours |
| L2 (inner) | Signal | 3.17 m, 397 segments | vertical (22% H / 39% V / 39% 45°) | 19.7–79 mil | 1 ground plane |
| L3 (inner) | Signal | 0.71 m, 82 segments | 45° (34% H / 31% V / 36% 45°) | 12–78.7 mil | 1 power plane |
| L4 (bottom) | Signal | 4.40 m, 675 segments | horizontal (40% H / 21% V / 39% 45°) | 19.7–47.2 mil | 1 ground plane |

## Routing analysis

<img src="docs/charts.png" alt="Trace width and per-layer direction charts" width="100%"/>

| Width class | Share of trace length |
|---|---|
| Fine (under 8 mil), for fine-pitch pins and escapes | 0% |
| Signal (8–20 mil) | 89% |
| Power (20 mil and up) | 11% |

The most-used width is **19.7 mil**. Both outer layers run mostly horizontal. Of the 2,741 trace corners, **82% are 45° bends**, 455 are 90° and 17 are sharper than 90°.

## Vias

| | |
|---|---|
| Total | 336 |
| Padstacks | `06-03` × 336 |
| Spans | L1–L4 × 336 |
| Density | 0.74 per cm² |

## Design rules

| Rule | Value |
|---|---|
| Minimum trace width | 3.9 mil |
| Typical trace width (net class) | 19.7 mil |
| Maximum trace width | 118.1 mil |
| Board keep-outs | 26 |

## Placement

<img src="docs/placement.png" alt="Placement by side" width="100%"/>

323 parts on the top side and 0 on the bottom, 0.71 parts per cm².

## Every layer (rendered from exported data)

<table>
<tr>
<td width="50%"><img src="docs/layer_L1.png" alt="Layer L1"/><br/><sub><b>L1</b> (top)</sub></td>
<td width="50%"><img src="docs/layer_L2.png" alt="Layer L2"/><br/><sub><b>L2</b> (inner)</sub></td>
</tr>
<tr>
<td width="50%"><img src="docs/layer_L3.png" alt="Layer L3"/><br/><sub><b>L3</b> (inner)</sub></td>
<td width="50%"><img src="docs/layer_L4.png" alt="Layer L4"/><br/><sub><b>L4</b> (bottom)</sub></td>
</tr>
</table>

## How the images were made

The board was opened read-only in PADS Professional through its automation interface. Traces, vias, pads, plane outlines and part outlines were exported, then drawn and measured with Python and matplotlib. Nothing was changed or saved in the board. The screenshots in this README come straight from PADS Professional; any silkscreen text that names the client's product was blacked out.

## Applications

- Industrial pulse measurement with a 4-20 mA output to a PLC
- Comparing 4-layer and 2-layer routing of the same circuit
- Mixed-signal grounding reference

## FAQ

<details><summary><b>What changes from 4 to 2 layers?</b></summary>

Without inner planes the via count went from 336 to 657 and routing got longer; ground return paths are harder to control.

</details>

## Related searches

If you were looking for any of these, you are in the right place: **4-20mA PCB design** · **pulse acquisition board** · **industrial DAQ PCB** · **4 layer vs 2 layer PCB** · **ATmega128 PCB layout** · **high voltage pulse counter**.


## More layouts

<table>
<tr>
<td width="33%" align="center"><a href="https://github.com/Prateek-elec/pads-professional-pcb-layouts"><img src="https://raw.githubusercontent.com/Prateek-elec/pads-professional-pcb-layouts/main/docs/banner.png" alt="All PADS layouts"/></a><br/><sub><b><a href="https://github.com/Prateek-elec/pads-professional-pcb-layouts">All 17 PADS layouts</a></b></sub></td>
<td width="33%" align="center"><a href="https://github.com/Prateek-elec/fpga-ddr2-sodimm-board"><img src="https://raw.githubusercontent.com/Prateek-elec/fpga-ddr2-sodimm-board/main/docs/banner.png" alt="FPGA + dual DDR2 board"/></a><br/><sub><b><a href="https://github.com/Prateek-elec/fpga-ddr2-sodimm-board">14-layer FPGA + DDR2 board</a></b></sub></td>
<td width="33%" align="center"><a href="https://github.com/Prateek-elec/pcbly-toolkit"><img src="https://raw.githubusercontent.com/Prateek-elec/pcbly-toolkit/main/docs/banner.png" alt="PCBly PCB calculator"/></a><br/><sub><b><a href="https://github.com/Prateek-elec/pcbly-toolkit">PCBly PCB calculator</a></b></sub></td>
</tr>
</table>

---

<div align="center">

**If this layout helped you, drop a ⭐.**

[![Follow](https://img.shields.io/badge/follow-@Prateek--elec-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Prateek-elec)

</div>
