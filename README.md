# Two-layer PCB: 3-input / 4-output NAND logic with a 4:1 MUX

Course project for Digital Circuit Design (Sakarya University, Electrical and Electronics Engineering, spring 2026). I designed a combinational logic circuit and built it on a home-made **two-layer (top + bottom copper) PCB**:
- 3 inputs (A, B, C) and 4 outputs (F1–F4) built from NAND gates
- a 74HC153 multiplexer that selects which output is shown

## Logic

Assigned functions:

| m | A | B | C | F1 | F2 | F3 | F4 |
|---|---|---|---|---|---|---|---|
| 0 | 0 | 0 | 0 | 0 | 1 | 1 | 1 |
| 1 | 0 | 0 | 1 | 0 | 0 | 1 | 1 |
| 2 | 0 | 1 | 0 | 1 | 0 | 0 | 1 |
| 3 | 0 | 1 | 1 | 1 | 1 | 0 | 0 |
| 4 | 1 | 0 | 0 | 1 | 1 | 1 | 0 |
| 5 | 1 | 0 | 1 | 0 | 0 | 0 | 1 |
| 6 | 1 | 1 | 0 | 1 | 1 | 1 | 0 |
| 7 | 1 | 1 | 1 | 0 | 0 | 0 | 0 |

Simplified with Karnaugh maps (minimal sum of products):

- F1 = Σm(2,3,4,6) = A′B + AC′
- F2 = Σm(0,3,4,6) = B′C′ + AC′ + A′BC
- F3 = Σm(0,1,4,6) = A′B′ + AC′
- F4 = Σm(0,1,2,5) = A′C′ + B′C

All four functions are built from NAND gates only (74HC00 quad 2-input and 74HC10 triple 3-input). A 74HC153 selects one output with two select switches X and Y:

| X | Y | Output |
|---|---|---|
| 0 | 0 | F1 |
| 0 | 1 | F2 |
| 1 | 0 | F3 |
| 1 | 1 | F4 |

## Hardware

| Part | Qty |
|---|---|
| 74HC00 (quad 2-input NAND) | 3 |
| 74HC10 (triple 3-input NAND) | 1 |
| 74HC153 (dual 4:1 MUX) | 1 |
| DIP switches (inputs A–C, selects X–Y) | 2 |
| LEDs for the outputs | 5 |
| Resistors (pull-up/down, LED) | 10 |
| IC sockets, 10 × 10 cm copper-clad board | |

Total material cost was about 155 TL.

## PCB and fabrication

The layout was done in Proteus 8 ARES with top and bottom copper layers and through-hole parts in sockets. It was made with these steps:
1. Toner transfer with an iron.
2. Drilling with a 0.8 mm bit.
3. Ferric chloride etching outdoors, with a mask.
4. Assembly and testing.

Copper artwork, top and bottom (one layer is mirrored for transfer):

![](images/copper_top_bottom.png)

| Drilling | Etching | Assembled |
|---|---|---|
| ![](images/drilling.jpg) | ![](images/etching.jpg) | ![](images/assembled_board.jpg) |

`images/copper_panel.pdf` is the printable panel used for toner transfer.

## Lessons

- Toner transfer needs a precise print. Laser printer quality and iron temperature matter most.
- Socketed ICs make debugging and replacement much easier.
- Reducing the logic with K-maps directly reduced the IC count. Using NAND only kept the board to one gate family.
