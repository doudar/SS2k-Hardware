# SS2k-Hardware Copilot Instructions

## Build, test, and lint commands

This repository currently has no committed build, test, or lint tooling.

- **Build:** Not configured
- **Test (full suite):** Not configured
- **Test (single test):** Not configured
- **Lint/format:** Not configured

If tooling is added later, prefer commands defined in committed project files (for example `platformio.ini`, `Makefile`, `CMakeLists.txt`, or CI workflows) and update this file with exact commands.

## High-level architecture

Hardware assets being split from `SmartSpin2k` are organized by hardware generation plus shared reusable parts:

1. **`Hardware\Common Assets`**: reusable cross-version parts (Arm, Bike Mount, Gears, Inserts, KnobCups, Shifters).  
2. **`Hardware\V3 - Integrated PCB`**: current integrated design (Case + PCB), with KiCad source files and manufacturing outputs.  
3. **`Hardware\V2 - Through Hole`**: DIY through-hole generation with multiple case variants (Direct Mount, Universal Mount, Ultra Short Mod), PCB files, and soldering jig.  
4. **`Hardware\V1 - Archive`**: legacy archived generation kept for replacement/legacy compatibility.

`Common Assets` are referenced by both V2 and V3 documentation and should remain first-class, not copied into each version folder.

## Key conventions

1. **Preserve link assumptions from existing markdown.** Hardware docs currently link using repo-root absolute paths like `/Hardware/...` and `/Pictures/...`; if content is moved, keep those paths valid or rewrite links in the same change.
2. **Move required images with docs.** Hardware READMEs reference at least these files from `Pictures`: `Version3_OnBike.jpg`, `Version3.jpg`, `Version2.0.jpg`, `solder_jig_assembly.jpg`, and `install_step_3.jpg`.
3. **Keep source vs generated outputs explicit.** KiCad/SolidWorks/Fusion/OpenSCAD source assets and print-ready/manufacturing exports coexist; do not delete manufacturing outputs unless replacing them with regenerated artifacts in the same change.
4. **Treat backups as historical artifacts.** KiCad `*-backups` ZIP sets are present under V3 PCB folders; retain unless there is an explicit archival/pruning decision.
5. **Respect licensing split.** Hardware content uses `Hardware\LICENSE` (CERN-OHL-P), distinct from firmware/software licensing in the upstream repository.
6. **Migration scope for this repo.** Primary import source is `C:\Users\Anthony\Documents\GitHub\SmartSpin2k\Hardware` plus the referenced `Pictures` assets needed by hardware markdown.
