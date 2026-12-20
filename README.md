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

## Overview

This is a **4-channel precision ADC data acquisition (DAQ) board** with **input calibration**, laid out on **2 layers** in **Siemens PADS Professional** (192 parts, 105 × 116 mm, all on the top side). It's a **mixed-signal** design: an **analog front end** feeds a precision ADC, and the layout has to keep digital noise out of the measurement. With no inner planes, it relies on **ground planes on both layers stitched with 351 vias**. It's a good reference for **instrumentation, sensor measurement and test equipment** PCBs.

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

## FAQ

<details><summary><b>Can a precision ADC board work on 2 layers?</b></summary>

Yes, if the ground is kept as continuous as possible. Here there are ground areas on both layers tied together with many vias, with analog parts grouped away from the digital ones.

</details>

<details><summary><b>What is input calibration for?</b></summary>

Every analog front end has small offset and gain errors. Calibration measures them so firmware can correct each channel's readings.

</details>

## Related searches

If you were looking for any of these, you are in the right place: **precision ADC PCB** · **data acquisition board layout** · **DAQ PCB design** · **analog front end PCB** · **mixed signal 2 layer PCB** · **PADS Professional layout example**.

**Similar boards:** [16-channel thermocouple logger](https://github.com/Prateek-elec/16ch-thermocouple-logger-pcb) · [Pulse acquisition controller](https://github.com/Prateek-elec/pulse-acquisition-controller-4-layer-pcb) · [RS-485 temp & humidity display](https://github.com/Prateek-elec/rs485-temp-humidity-display-pcb)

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

Designed by Prateek Sarkar, freelance PCB designer · [Need a board like this? Get in touch](mailto:prateeksarkar07@gmail.com?subject=PCB%20design%20enquiry) · [More projects](https://github.com/Prateek-elec)

</div>
