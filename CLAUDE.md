# CLAUDE.md — STM32F407 DEVKIT R6 (intern-261-pcb-course)

## Mode: READ-ONLY AUDIT (default, locked)
- This repo is a KiCad 10.0.8 hardware review package. Default task = inspect, report, never modify design data.
- DO NOT edit, regenerate, reformat, or "fix" any of:
  `STM32F407_DEVKIT.kicad_pcb`, `STM32F407_DEVKIT.kicad_sch`, `STM32F407_DEVKIT.kicad_pro`,
  `STM32F407_DEVKIT_BOM.xlsx`, `fp-lib-table`, `sym-lib-table`, anything under `Review/Gerber_Silk/`.
- No `sed -i`, no Python write-back, no `kicad-cli` command that writes into the repo tree.
- Write scripts/outputs only to the session scratchpad or `/tmp`, never to the repo.
- Editing is allowed only after the user explicitly says "unlock edit" for a named file, and must be shown as a diff first.
- Never commit or push unless asked. Dev branch: `claude/optimistic-allen-z0l7y2`. No PRs unless asked.

## Read blacklist (never open with Read/cat/head)
- `models/` (STEP/WRL 3D), `footprints/` (*.kicad_mod), `symbols/` (*.kicad_sym)
- Full `STM32F407_DEVKIT.kicad_pcb` (~1.9 MB) and `STM32F407_DEVKIT.kicad_sch` (~730 KB)
- `STM32F407_DEVKIT_BOM.xlsx` (binary), `Review/*.png`, `Review/*.pdf`, Gerber binaries
- Need a library fact? Ask the user or grep a single symbol/footprint name (`grep -n -m3`), never dump files.

## Allowed to read directly
`README.md`, `Review/README.md`, `.gitignore`, `fp-lib-table`, `sym-lib-table`,
`STM32F407_DEVKIT.kicad_pro` (JSON), `STM32F407_DEVKIT.csv` (BOM),
`Review/*.rpt`, `Review/*.json`, `Review/*.csv`.

## How to analyze S-expression files
- Use `grep -n -m<N>` with a tight pattern, or a short Python script (run `python3 -I`) that streams the file and prints only extracted fields.
- Prefer parsing with a paren-depth tokenizer; do not rely on regex across nested `(…)` blocks.
- Always cap output (`head -50`, counts, summaries). Report counts and exceptions, not dumps.
- Typical extractions: `(footprint "lib:name" … (property "Reference" …))`, `(net N "name")`, `(segment …)`, `(via …)`, `(zone …)`, `(setup …)`, `(stackup …)`.
- Cross-check PCB vs schematic by reference designator and net name, not by line position.

## Board facts (verified from files)
- MCU STM32F407VET6 (U1, LQFP-100); board 50×50 mm; 4 layers F.Cu / In1.Cu / In2.Cu / B.Cu; 1.6 mm FR4.
- Edge.Cuts (0,0)→(50,50) mm; origin top-left, X right, Y down. 4× NPTH Ø2.2 mm (M2) at 2.6/47.4 mm.
- 117 footprints (113 BOM parts + 4 holes), 132 vias, 64 BOM lines.
- Rules: clearance 0.2, track 0.15 min, via 0.6/0.3, copper-edge 0.3, hole-hole 0.25 mm.
- Netclasses: `Default`, `POWER` — POWER has no assignments yet (audit finding, do not fix silently).
- Blocks: ST-LINK V3MODS (U10) + SWD, BMP280/TMP102 (I2C), DS3231 RTC + CR2032 (back side), W25Q32 SPI flash,
  OLED SPI (DS1) with +3V8 LDO (U8), CAN: STM32 bxCAN via U4/U12 SN65HVD230 and MCP2515 (U11) for Raspberry Pi via J4.
- Power: USB-C power-only (J5) -> +5VP -> +3.3V (U5), PI_3V3 is a separate net from J4 pin 1; common GND.

## Review/ layout
- `ERC.rpt|json`, `DRC_Parity.rpt|json`: KiCad 10.0.8 reports dated 2026-11-25.
- `Open_connections.csv`: 4 open items (`/EN_U9` x2, `/OLED_DC`, `/DC_O`).
- `LED_status.csv`: PWR/RUN/DBG/RTC/CAN/LOG/SENS drivers, resistors, GPIOs.
- `Schematic_A2.pdf`, `Assembly_R6.pdf`, `3D_*.png`, `Gerber_Back.png`, `Gerber_Silk/` (mask/silk/edge only).
- Status per `Review/README.md`: placement/routing review, NOT ready to order PCB.

## Reporting rules
- Separate Fact / Inference / Assumption. Cite file + line or ref designator. Never invent pin numbers, register values, or datasheet limits.
- Ignored DRC/ERC checks in `.kicad_pro` mean "0 violations" is not "fully checked"; mention this when summarizing.
