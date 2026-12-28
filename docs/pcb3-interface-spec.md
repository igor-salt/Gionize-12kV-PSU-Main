# Technical Specification: Front Panel Board (`PCB3`)

* **Project:** `Gionize-12kV-PSU-Main` (`-12 kV` laboratory HV power supply)
* **Your folder in Git:** `hw/03-ble-controller-display/`
* **Board outline template:** `hw/03-ble-controller-display/pcb3-front-panel-180x62.kicad_pcb` (KiCad 10.0)
* **Full 3D assembly for reference:** `production/Gionize-12kV-Assembly-Clean.step`

---

## 1. Board Size and Mounting Holes
`PCB3` mounts vertically inside the **Hammond 1598JSGY** enclosure, right behind the removable front panel, using **M3 standoffs**.

* **Board dimensions:** **`180.0 × 62.0 mm`** (corner radius `2.0 mm`, PCB thickness `1.6 mm`).
* **Mounting holes (6× M3):** drill **`3.2 mm`**, copper pad **`Ø 6.2 mm`** (connected to `GND`).
* **Hole coordinates** (from bottom-left corner `(0, 0)` of the PCB):
  1. Bottom-left (`H1`): **`(4.0, 4.0)`**
  2. Bottom-center (`H2`): **`(90.0, 4.0)`**
  3. Bottom-right (`H3`): **`(176.0, 4.0)`**
  4. Top-right (`H4`): **`(176.0, 58.0)`**
  5. Top-center (`H5`): **`(90.0, 58.0)`**
  6. Top-left (`H6`): **`(4.0, 58.0)`**
  *(Center holes `H2` and `H5` are needed so the board does not bend when you press buttons).*

---

## 2. Component Height Limits (Very Important!)
Inside the enclosure, the **high-voltage acrylic box (`-6 kV`)** sits only **`18.4 mm`** behind the back side of `PCB3`.

1. **Back side of `PCB3` (facing inside the enclosure):**
   * **Maximum component height: `12.0 mm`** (this includes headers, connectors, and battery holders).
   * **Important note about the `18650` battery holder (`Keystone 1042`):** With a battery inside, it is **`~21 mm` tall**. On the back side, **it will hit the HV acrylic box**.
   * **How to fix this (choose one):**
     * Put the `18650` holder on the **front side** of the PCB (with a cover on the front panel), OR
     * Use a thinner battery (like a flat Li-Po pouch or `14500` cell under `14 mm` height), OR
     * Power `PCB3` directly from the main grounded board (`PCB1`) via the flat cable.
2. **Front side of `PCB3` (facing the user):**
   * Mount the board on **`8.0–10.0 mm` standoffs** behind the front panel.
   * Choose your display, button caps, and rotary knobs to fit this `8–10 mm` gap.

---

## 3. Grounding, Cables, and BLE Antenna
* **Ground potential:** `PCB3` is at **earth ground (`0 V`)**. There is no direct electrical connection to the `-6 kV` or `-12 kV` parts.
* **Cable to `PCB1`:** The cable from `PCB3` to `PCB1` runs along the side wall of the enclosure (around the acrylic box). Place the connector near the side edge of `PCB3` (max height `10 mm`).
* **BLE (`nRF52`) placement:**
  * High voltage can create RF noise. We use plastic optical fiber (`POF`) for HV control, and BLE only for UI/telemetry.
  * Place the `nRF52` antenna near the top or side edge facing the plastic front panel. Keep copper planes and metal parts away from the antenna keep-out area.

---

## 4. Git and KiCad Rules
1. **Keep files in one folder:** Save `.kicad_pro`, `.kicad_sch`, and `.kicad_pcb` directly inside **`hw/03-ble-controller-display/`** (do not create a subfolder with the same name).
2. **Use local project libraries:** Put all custom symbols, footprints, and 3D models into `hw/03-ble-controller-display/libs/`. Add them as **Project** libraries using `${KIPRJMOD}/libs/...` so they work on every PC.
3. **Export 3D STEP:** When you change part positions, export `PCB3.step` to `mcad/imported-pcbs/PCB3.step` so we can check clearances in FreeCAD.
4. **Close KiCad before `git push`:** This prevents `.lck` lock file conflicts in Git.
