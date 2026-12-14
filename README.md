# Two-layer PCB: NAND-only logic block with a 4:1 output MUX

A 3-input, 4-output combinational function, taken from Karnaugh-map minimisation to a gate-level NAND design and an in-house, double-sided PCB.
- Course project, Digital Circuit Design, Sakarya University EEE (May 2026)
- **Full technical report: [docs/report.pdf](docs/report.pdf)**

## Key results

| | |
|---|---|
| Functions | F1 = Σm(2,3,4,6), F2 = Σm(0,3,4,6), F3 = Σm(0,1,4,6), F4 = Σm(0,1,2,5) |
| Minimal SOP | F1 = A′B + AC′ · F2 = B′C′ + AC′ + A′BC · F3 = A′B′ + AC′ · F4 = A′C′ + B′C |
| Gate budget | 12 × NAND2 + 2 × NAND3, which fits exactly into **3 × 74HC00 + 1 × 74HC10** (the shared AC′ term is generated once) |
| Output select | 74HC153 4:1 MUX: XY = 00/01/10/11 → F1/F2/F3/F4 |
| Board | Two copper layers (top + bottom), through-hole, ICs in sockets, laid out in Proteus ARES |
| Fabrication | Toner transfer, FeCl<sub>3</sub> etch, 0.8 mm drilling, hand assembly. Material cost ≈ 155 TL |

![NAND network for F2](images/nand_F2.svg)

## What the report covers

- Truth table, K-maps in Gray order, choice of prime implicants. Shows why A′BC stays a 3-literal term and why A′B′ is redundant in F4.
- NAND–NAND conversion and a gate-by-gate budget that maps onto the four packages.
- Rough timing: three gate levels plus the MUX, well under 100 ns at 5 V. Also covers tying off unused CMOS inputs.
- A 32-vector functional test table covering every input and select combination.
- Practical points for home-made two-layer boards: no plated through-holes, so top-side joints are soldered directly.
- Next revision: decoupling capacitors, ground pour, test points, and moving to a commercial plated-through-hole board.

## Copper artwork and build

![Top and bottom copper](images/copper_top_bottom.png)

| Drilling | Etching | Assembled |
|---|---|---|
| ![](images/drilling.jpg) | ![](images/etching.jpg) | ![](images/assembled_board.jpg) |

## Repository

| Path | Content |
|---|---|
| `docs/report.pdf` | Technical report |
| `images/copper_panel.pdf` | Printable toner-transfer panel (both layers) |
| `images/` | Copper artwork, NAND diagrams, fabrication photos |
