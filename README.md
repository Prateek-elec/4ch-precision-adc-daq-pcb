<div align="center">

<img src="docs/banner.png" alt="4-Channel Precision ADC" width="100%"/>

**4-channel precision ADC data-acquisition board with input calibration. A 2-layer, 105 × 116 mm PCB layout with 192 parts and 141 nets, placed and routed in Siemens PADS Professional.**

![layers](https://img.shields.io/badge/layers-2-a855f7?style=for-the-badge)
![parts](https://img.shields.io/badge/parts-192-3b82f6?style=for-the-badge)
![nets routed](https://img.shields.io/badge/nets%20routed-141%2F141-22c55e?style=for-the-badge)
![vias](https://img.shields.io/badge/vias-351-f97316?style=for-the-badge)
![PADS](https://img.shields.io/badge/PADS-Professional-0F4C81?style=for-the-badge)

</div>

---

<img src="docs/screenshots/all.png" alt="PADS Professional screenshot, all layers" width="100%"/>
<sub>Screenshot from PADS Professional with all layers shown.</sub>

## Highlights

- 2-layer board with five copper-pour regions.
- Power traces up to 78.7 mil.
- 4.2 m of traces in 1,463 segments, from 7.9 mil at fine-pitch pins up to 78.7 mil for power.

> **About this repo.** This is a layout portfolio piece. The circuit belongs to its owner, so the repo shows **the layout only**: screenshots from PADS, images drawn from the board geometry, and the numbers behind them. No schematic, netlist, part numbers or project files are included. The other boards are collected in [pads-professional-pcb-layouts](https://github.com/Prateek-elec/pads-professional-pcb-layouts).

## Screenshots from PADS Professional

These are screenshots of the finished layout, taken in PADS Professional. The image at the top shows all layers together.

<table>
<tr><td align="center" width="50%"><img src="docs/screenshots/L1.png" alt="Top layer"/><br/><sub>Top layer</sub></td><td align="center" width="50%"><img src="docs/screenshots/bottom.png" alt="Bottom layer"/><br/><sub>Bottom layer</sub></td></tr>
</table>

## At a glance

| | |
|---|---|
| Layers | 2 |
| Size | 105 × 116 mm |
| Area | 122.1 cm² |
| Parts | 192 (192 top, 0 bottom) |
| Pins | 485 SMD, 114 through-hole |
| Nets | 141 (141 fully routed) |
| Trace length | 4.18 m in 1,463 segments |
| Vias | 351 |
| Density | 1.57 parts/cm², 4.91 pins/cm², 2.87 vias/cm² |

## Layer stackup

| Layer | Role | Traces | Main direction | Widths | Copper areas |
|---|---|---|---|---|---|
| L1 (top) | Signal | 2.06 m, 1,085 segments | vertical (33% H / 46% V / 21% 45°) | 7.9–78.7 mil | 4 ground planes, 4 power pours |
| L2 (bottom) | Signal | 2.12 m, 378 segments | vertical (30% H / 45% V / 25% 45°) | 10–39.4 mil | 5 ground planes, 2 power pours |

## Routing analysis

<img src="docs/charts.png" alt="Trace width and per-layer direction charts" width="100%"/>

| Width class | Share of trace length |
|---|---|
| Fine (under 8 mil), for fine-pitch pins and escapes | 0% |
| Signal (8–20 mil) | 76% |
| Power (20 mil and up) | 23% |

The most-used width is **10 mil**. Both outer layers run mostly vertical. Of the 1,027 trace corners, **87% are 45° bends**, 120 are 90° and 9 are sharper than 90°.

## Vias

| | |
|---|---|
| Total | 351 |
| Padstacks | `STANDARDVIA` × 176, `0.3-0.6` × 175 |
| Spans | L1–L2 × 351 |
| Density | 2.87 per cm² |

## Design rules

| Rule | Value |
|---|---|
| Minimum trace width | 7.9 mil |
| Typical trace width (net class) | 19.7 mil |
| Maximum trace width | 196.9 mil |
| Board keep-outs | 12 |

## Placement

<img src="docs/placement.png" alt="Placement by side" width="100%"/>

192 parts on the top side and 0 on the bottom, 1.57 parts per cm².

## Every layer (rendered from exported data)

<table>
<tr>
<td width="50%"><img src="docs/layer_L1.png" alt="Layer L1"/><br/><sub><b>L1</b> (top)</sub></td>
<td width="50%"><img src="docs/layer_L2.png" alt="Layer L2"/><br/><sub><b>L2</b> (bottom)</sub></td>
</tr>
</table>

## How the images were made

The board was opened read-only in PADS Professional through its automation interface. Traces, vias, pads, plane outlines and part outlines were exported, then drawn and measured with Python and matplotlib. Nothing was changed or saved in the board. The screenshots in this README come straight from PADS Professional; any silkscreen text that names the client's product was blacked out.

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
