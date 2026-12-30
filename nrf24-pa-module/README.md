# nRF24L01+ PA/LNA modules

nRF24L01+ and RFX2401C PA/LNA modules, 19 × 34 mm, 4 layers, with the standard nRF24L01 2×4 pinout. Two smaller variants are listed below.
Chip antenna (Johanson 2450AT18A100E) or U.FL, selected at assembly with a 0 Ω resistor.

![3D renders of the four boards: NRF24PA, NRF24PL, NRF24DN and NRF24DP](docs/boards.png)

| Board | Folder | Harmonic filter |
|---|---|---|
| **NRF24PA** rev A | this folder (`docs/`, `kicad/`, `tools/`, `uretim/`) | Discrete LC pi filter (C15–C19, L4, L5) |
| **NRF24PL** rev A | [`NRF24PL/`](NRF24PL) | Ready-made ceramic low-pass filter, Johanson 2450LP14A100E (FL1) |
| **NRF24DN** rev A | [`NRF24DN/`](NRF24DN) | Minimal module without PA, ready-made balun filter + AMS1117-3.3, 19 × 26 mm |
| **NRF24DP** rev A | [`NRF24DP/`](NRF24DP) | Ready-made balun filter + low-pass filter + AMS1117-3.3, 19 × 31.75 mm |

Design notes (in Turkish): [NRF24PA](docs/Tasarim%20notlari.md) · [NRF24PL](NRF24PL/docs/Tasarim%20notlari.md) ·
[NRF24DN](NRF24DN/docs/Tasarim%20notlari.md) · [NRF24DP](NRF24DP/docs/Tasarim%20notlari.md)

The production files (gerbers, BOM, placement, schematic PDF, STEP) are in the `uretim/` folder of each board.

## Status

ERC / DRC clean, production files ready. **Not tested on a board yet**: antenna matching, harmonic
spectrum and crystal frequency still have to be measured (see "Kartta doğrulanması gerekenler", things to verify on the board, in the design notes).

## Regenerating the files

The schematic and the PCB are generated from the tables `tools/parts.py` (parts / nets / positions) and `tools/routes.py` (tracks).
KiCad 9 is required; set its paths in the `tools/build.py` of the board.

```
python tools/build.py            # NRF24PA
python NRF24PL/tools/build.py    # NRF24PL
python NRF24DN/tools/build.py    # NRF24DN
python NRF24DP/tools/build.py    # NRF24DP
```
