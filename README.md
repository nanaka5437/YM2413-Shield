# YM2413 Shield

This is a KiCad 10 project for an Arduino Uno FM sound shield based on the YM2413.

## Repository Layout

```text
.
├─ YM2413 Shield.kicad_pro    # KiCad 10 project
├─ YM2413 Shield.kicad_sch    # Schematic
├─ YM2413 Shield.kicad_pcb    # PCB layout
├─ MyLibParts.pretty/         # Project-specific footprints
├─ MyLibParts.lib             # Project-specific symbols
├─ YM2413 Shield-rescue.lib   # Rescue symbols referenced by the schematic
├─ firmware/                  # Arduino sketch
├─ manufacturing/gerber/      # Manufacturing Gerber archive
└─ docs/reference/            # Documentation, datasheets, and reference links
```

## Opening the Project

Open `YM2413 Shield.kicad_pro` with KiCad 10. The project-specific libraries are
referenced with relative paths in `fp-lib-table` and `sym-lib-table`, so clone or
download the complete repository while preserving this directory structure.

## Verification

Both ERC and DRC have been run successfully in KiCad 10 with zero violations.
