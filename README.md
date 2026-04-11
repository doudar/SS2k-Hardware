# SS2k-Hardware

Hardware design assets for SmartSpin2k are maintained in this repository.

## Hardware overview

SmartSpin2k hardware is organized into versioned designs plus shared components:

- [V3 - Integrated PCB](./Hardware/V3%20-%20Integrated%20PCB): newest integrated case + PCB workflow
- [V2 - Through Hole](./Hardware/V2%20-%20Through%20Hole): DIY through-hole option with Direct Mount, Universal Mount, and Ultra Short variants
- [V1 - Archive](./Hardware/V1%20-%20Archive): legacy replacement parts
- [Common Assets](./Hardware/Common%20Assets): shared parts used by V2/V3 (arms, mounts, gears, inserts, knob cups, shifters)

Full folder-level detail is in [Hardware/README.md](./Hardware/README.md).

## Visual guide

<p>
  <img src="./Pictures/Version3_OnBike.jpg" alt="V3 integrated PCB build on bike" width="280" />
  <img src="./Pictures/Version2.0.jpg" alt="V2 through-hole build" width="280" />
  <img src="./Pictures/install_step_3.jpg" alt="V1 archive hardware example" width="280" />
</p>

<p>
  <img src="./Pictures/PCB%20Build.png" alt="PCB build reference" width="280" />
  <img src="./Pictures/bike_mount.jpg" alt="Bike mount reference" width="280" />
  <img src="./Pictures/on_bench_with_shifters.jpg" alt="Shifter reference" width="280" />
</p>

## Build instructions and quick links

- [SS2kR3BuildingInstructions.pdf](./SS2kR3BuildingInstructions.pdf)

Commonly used files/folders while following the R3 build flow:

- **Case (V3)**: [V3 Case folder](./Hardware/V3%20-%20Integrated%20PCB/Case), [Body Left STEP](./Hardware/V3%20-%20Integrated%20PCB/Case/Body_Drawing_Left.STEP), [Body Right STEP](./Hardware/V3%20-%20Integrated%20PCB/Case/Body_Drawing_Right.STEP), [Window STL](./Hardware/V3%20-%20Integrated%20PCB/Case/Window.STL)
- **Gears**: [Gears folder](./Hardware/Common%20Assets/Gears), [11T gear STL](./Hardware/Common%20Assets/Gears/Spur%20gear%201M%2011T.STL), [40T Hex gear STL](./Hardware/Common%20Assets/Gears/Spur%20gear%201M%2040T%20Hex.STL)
- **Knob interface**: [KnobCups](./Hardware/Common%20Assets/KnobCups), [Inserts](./Hardware/Common%20Assets/Inserts)
- **Bike fitment**: [Arm](./Hardware/Common%20Assets/Arm), [Bike Mount](./Hardware/Common%20Assets/Bike%20Mount)

## Shifters

- TPU strap-style shifters in this repo: [Hardware/Common Assets/Shifters](./Hardware/Common%20Assets/Shifters)
- PCB-based shifter project (current popular style): [eMadman/SmartSpin2K-Shifter](https://github.com/eMadman/SmartSpin2K-Shifter)

## Licensing

Hardware designs are licensed under [CERN Open Hardware License v2 - Permissive](./Hardware/LICENSE).
