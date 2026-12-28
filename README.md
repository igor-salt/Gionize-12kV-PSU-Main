# Gionize-12kV-PSU-Main

Modular monorepo for a **12 kV negative-polarity high-voltage laboratory power supply** (`-12 kV` output).  
Designed for seamless multi-workstation collaboration across **KiCad 10.0** (ECAD), **FreeCAD 26.3** (MCAD), and embedded firmware, with isolated workspaces for contractors and built-in scalability for future pulsed high-voltage switches and DAQ modules.

---

## High-Voltage Architecture Overview

To achieve a `-12 kV` output using an off-the-shelf dual-polarity HV module (**Emco F121CT**, `±6 kV` with center tap, max `500 V` primary-to-CT isolation), the primary power and control stage operates as a **floating island at `-6 kV` relative to earth ground**:

* **Floating `-6 kV` Island (inside the Acrylic Dielectric Box):**
  * **Battery:** 18 V, 5.2 Ah Li-Ion pack (Husqvarna Automower `589 58 52-01` / `CS-HAT320VX`, `146.3 × 67.7 × 38.8 mm`).
  * **PCB2 (`75 × 142 mm`):** Adjustable voltage regulator (`15 V / 1.5 A`), plastic optical fiber (POF) receiver (**Avago HFBR-2521Z**), cover interlock switch input, and directly soldered **Emco F121CT** module.
  * **Potential Reference:** The `+HV` output of the Emco module is tied to chassis/earth ground (`0 V`), shifting the center tap (`CT`) to `-6 kV` and the `-HV` output to **`-12 kV`**.
* **Earth-Grounded `0 V` Zone:**
  * **PCB1 (`55 × 90 mm`):** Main grounded control board with POF transmitter (**Avago HFBR-1521Z**) and sense input from the `300 MΩ + 47 kΩ` HV feedback divider.
  * **PCB3 (`180 × 62 mm`):** Front-panel UI board (display, pushbuttons, rotary controls, nRF52) mounted behind the removable front panel of the **Hammond 1598JSGY** desktop enclosure (`280.1 × 199.5 × 75.8 mm`).

---

## Repository Structure

```text
Gionize-12kV-PSU-Main/
├── docs/                                # System architecture, specs, and visual assembly guides
│   └── acrylic-box-assembly.gif         # Animated assembly guide for the 4 mm cast acrylic HV box
├── fw/                                  # Microcontroller firmware (nRF52 and future controllers)
├── hw/                                  # Electronics (each directory is a self-contained KiCad 10 project)
│   ├── 01-meter-transmitter/            # PCB1: Grounded main control & POF TX board (0 V, 55 × 90 mm)
│   ├── 02-receiver-hv-regulator/        # PCB2: Floating HV regulator & POF RX board (-6 kV, 75 × 142 mm)
│   ├── 03-ble-controller-display/       # PCB3: Front-panel UI & BLE controller (0 V, 180 × 62 mm)
│   ├── 04-pulse-switch/                 # Reserved: Future high-voltage pulsed switch module
│   ├── 05-daq-control/                  # Reserved: Future measurement & DAQ expansion board
│   └── 99-system-3d-preview/            # Master KiCad 3D preview assembly combining all PCBs
├── mcad/                                # Mechanical design & 3D master assembly (FreeCAD 26.3)
│   ├── enclosures/                      # Vendor STEP model of Hammond 1598JSGY (1598J ASSEMBLY.stp)
│   ├── custom-parts/                    # Laser-cut acrylic box DXF/SVG, custom panels, and standoffs
│   ├── off-the-shelf/                   # Parametric 3D models (Emco F121CT, battery, HV divider, coax)
│   ├── imported-pcbs/                   # KiCad -> FreeCAD bridge (.step exports of all PCBs)
│   └── assembly/                        # Master FreeCAD 3D assembly (.FCStd)
├── production/                          # Manufacturing releases & clean 3D exchange assemblies
│   └── Gionize-12kV-Assembly-Clean.step # Clean full-system STEP assembly for external CAD viewers
├── .gitignore                           # Ignores KiCad/FreeCAD lock, backup, and cache files
└── .gitattributes                       # Enforces binary/LF handling for CAD & STEP files across OSes
```

---

## Directory Details

### `hw/` — Electronics (KiCad 10.0)
Every PCB subproject uses relative `${KIPRJMOD}` paths in local `sym-lib-table` and `fp-lib-table` files, ensuring zero broken links on any machine right after `git clone`:

| Board | Dimensions | Potential | Key Features & Mechanical Constraints |
| :--- | :--- | :--- | :--- |
| **`01-meter-transmitter` (PCB1)** | `55 × 90 mm` | `0 V` (GND) | Ground-referenced control, `300 MΩ / 47 kΩ` divider sense input, **Avago HFBR-1521Z** rotated `+90°` (`+Y` port) for smooth POF routing. |
| **`02-receiver-hv-regulator` (PCB2)** | `75 × 142 mm` | `-6 kV` (Floating) | Mounted on `12 mm` nylon standoffs (`NPTH` holes). Hosts **Emco F121CT** + **Avago HFBR-2521Z**. Includes two **`18 × 12 mm` air-gap cutouts** (`Edge.Cuts`) for side-exit HV leads. |
| **`03-ble-controller-display` (PCB3)** | `180 × 62 mm` | `0 V` (GND) | Contractor workspace. Spans the full removable front panel of `Hammond 1598JSGY` with 6× M3 mounting holes (`pcb3-front-panel-180x62.kicad_pcb`). |
| **`04-pulse-switch` / `05-daq-control`** | TBD | TBD | Pre-initialized KiCad 10 project templates reserved for future pulsed switching and DAQ expansion. |

---

### `mcad/` — Mechanical Design & Dielectric Enclosure (FreeCAD 26.3)
* **`mcad/enclosures/`:** Contains the official **Hammond 1598JSGY** STEP assembly (`1598J ASSEMBLY.stp`, `280.1 × 199.5 × 75.8 mm`).
* **`mcad/custom-parts/`:** Contains laser-cutting files (`acrylic-box-168x156x54-4mm.dxf` and `.svg`) for the **`168 × 156 × 54 mm`** floating island enclosure made from **4 mm cast acrylic (PMMA)** with finger-jointed walls, a removable top lid with an inner centering rim, and side pass-through holes (`2× Ø 6.6 mm` for HV cables, `1× Ø 3.0 mm` for POF).

### Full System Assembly Overview
![Full System Assembly Animation](docs/full-system-assembly.gif)

#### Dielectric Acrylic Box Assembly Guide
![Acrylic Box Assembly Animation](docs/acrylic-box-assembly.gif)

---

### `production/` & `docs/` — Releases & Viewer Files
* **`production/Gionize-12kV-Assembly-Clean.step`:** Clean top-level STEP export with all colors, labels, and clearances intact (compatible with OpenCascade CAD Assistant, eDrawings, or [3DViewer.net](https://3dviewer.net) for interactive browser inspection).
