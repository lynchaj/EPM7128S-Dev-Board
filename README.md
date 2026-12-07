# EPM7128S Development Board (`EPM7128S-Dev-Board`)

![EPM7128S Development Board](EPM7128S-Dev-Board.jpg)

A 5V-compatible Complex Programmable Logic Device (CPLD) development board designed around the **Altera (Intel) MAX 7000S `EPM7128SLC84`** in an **84-pin PLCC** package. Built in **KiCad** with through-hole friendly components, this repository provides complete schematics, PCB layout files, fabrication Gerbers, reference datasheets, and sample test programs.

---

## Table of Contents

1. [Overview & Key Features](#overview--key-features)
2. [Hardware Design & Architecture](#hardware-design--architecture)
3. [Repository Structure](#repository-structure)
4. [Construction & Assembly Guide](#construction--assembly-guide)
5. [Operation & Programming](#operation--programming)
6. [License](#license)

---

## Overview & Key Features

The **EPM7128S** is a classic 5.0V EEPROM-based CPLD from the Altera MAX 7000S family, well-suited for vintage computing, glue-logic replacement, bus interfacing, and digital logic education.

- **Target CPLD:** Altera `EPM7128SLC84` (128 macrocells, ~2,500 usable gates, 5.0V I/O tolerant, IEEE Std. 1149.1 JTAG In-System Programmability).
- **Through-Hole Friendly Construction:** Uses a socketed **PLCC-84** footprint (`EPM7128S-PLCC-84.kicad_sym`), through-hole elements (`PTHelement.pretty`), DIP resistor networks, and a horizontal DC barrel power jack (`BarrelJack_Horizontal`).
- **Complete Open-Hardware Package:** Includes native KiCad source files, FreeRouting autorouter session files, ready-to-fabricate Gerbers, printable PDF schematics/board plots, BOM exports, component datasheets, and `test-programs/`.

---

## Hardware Design & Architecture

### Core CPLD & Package
- **Device:** `EPM7128S` in an **84-pin PLCC** package (mounted in an 84-pin through-hole PLCC socket for easy chip insertion and replacement).
- **5V Native Operation:** Unlike modern 3.3V/1.8V FPGAs and CPLDs, the MAX 7000S series operates directly on a **5.0V DC** supply and interfaces cleanly with 5V TTL/CMOS buses (such as Z80, 6502, 68000, and retro microcomputer peripherals) without level shifters.

### Power & Passive Subsystems
- **Power Input:** Horizontal DC barrel jack (`BarrelJack_Horizontal.step` / `.wrl`). Verify regulated **+5V DC** polarity and input specifications on `EPM7128S-Dev-Board.schematic.pdf` before applying power.
- **DIP Resistor Networks:** The design incorporates standard 14-pin and 16-pin DIP resistor arrays for current limiting and pull-up/pull-down termination, documented by the included reference datasheets:
  - **Beckman 899-3 Series** (e.g., `899-3-470` 470 Ω isolated resistor network)
  - **Bourns 4100R Series** (molded DIP resistor networks)
  - **Vishay/Dale MDP14** (14-pin DIP thick-film resistor network)
  - **TT Electronics 890 Series** (DIP resistor network)

### PCB Routing & CAD Workflow
- **Schematic & Layout:** Authored in **KiCad** (`EPM7128S-Dev-Board.kicad_pro`, `.kicad_sch`, `.kicad_pcb`) using local symbol (`sym-lib-table`) and footprint (`fp-lib-table`, `PTHelement.pretty`) tables so the project opens cleanly without missing library dependencies.
- **Autorouting Artifacts:** Routed with **FreeRouting** using exported Specctra DSN (`EPM7128S-Dev-Board.dsn`), design rules (`EPM7128S-Dev-Board.rules`), and session (`EPM7128S-Dev-Board.ses`) files.

---

## Repository Structure

| File / Directory | Description |
| :--- | :--- |
| `EPM7128S-Dev-Board.kicad_pro` | Main KiCad project file |
| `EPM7128S-Dev-Board.kicad_sch` | KiCad schematic source |
| `EPM7128S-Dev-Board.kicad_pcb` | KiCad PCB layout source |
| `EPM7128S-Dev-Board.schematic.pdf` | Printable PDF version of the circuit schematic |
| `EPM7128S-Dev-Board.PCB.pdf` | Printable PDF plot of the PCB layout |
| `EPM7128S-Dev-Board.jpg` | Visual preview / render of the development board |
| `EPM7128S-PLCC-84.kicad_sym` | Custom KiCad schematic symbol for the PLCC-84 EPM7128S |
| `PTHelement.pretty/` | Custom KiCad through-hole PCB footprint library |
| `sym-lib-table` & `fp-lib-table` | Project-local KiCad symbol and footprint lookup tables |
| `BarrelJack_Horizontal.step` / `.wrl` | 3D CAD models for the horizontal DC power barrel jack |
| `EPM7128S-Dev-Board.dsn` / `.ses` / `.rules` | Specctra / FreeRouting autorouter input, rules, and routed session files |
| `Gerbers/` | Raw Gerber fabrication and drill files |
| `EPM7128S-Dev-Board Gerbers.zip` | Ready-to-upload Gerber archive for PCB manufacturers |
| `bom/` & `EPM7128S-Dev-Board.csv` / `.xml` | Bill of Materials exports for component sourcing |
| `test-programs/` | Example HDL/CPLD test designs for verifying board operation |
| `*.pdf` (Beckman, Bourns, Vishay, TT) | Reference datasheets for the DIP resistor networks used on the board |
| `LICENSE` | BSD 3-Clause License |

---

## Construction & Assembly Guide

### 1. PCB Fabrication
1. Download [`EPM7128S-Dev-Board Gerbers.zip`](EPM7128S-Dev-Board%20Gerbers.zip) directly from the repository root (or inspect the individual layers in `Gerbers/`).
2. Upload the `.zip` archive to your preferred PCB fabrication house (e.g., JLCPCB, PCBWay, OSH Park). Standard 2-layer FR-4 specifications (1.6 mm thickness, 1 oz copper) are suitable.

### 2. Component Sourcing
1. Review **`EPM7128S-Dev-Board.csv`** and the **`bom/`** directory for the complete parts list, reference designators, and quantities.
2. Source an **Altera `EPM7128SLC84`** CPLD (common speed grades `-15`, `-10`, or `-7`) along with an **84-pin through-hole PLCC socket**.
3. Match resistor array pin counts and resistance values against **`EPM7128S-Dev-Board.schematic.pdf`** and the included Beckman, Bourns, Vishay, or TT Electronics datasheets.

### 3. Soldering & Inspection Order
1. **Low-Profile Passives First:** Solder resistors, DIP resistor networks, and ceramic decoupling capacitors.
2. **IC Sockets:** Install the **84-pin PLCC socket** and any DIP IC sockets. Align the beveled corner (Pin 1 indicator) of the PLCC socket with the silkscreen outline on the PCB before soldering.
3. **Connectors & Headers:** Solder the JTAG programming header, pin headers, switches/LEDs (if fitted), and the horizontal DC barrel jack.
4. **Pre-Power Check:** Before inserting the `EPM7128S` into the socket:
   - Inspect all solder joints for bridges or cold joints.
   - Verify continuity and confirm there is no short circuit between `+5V` and `GND`.
   - Apply power to the empty board and confirm `+5.0V` reaches the CPLD `VCC` pins with proper ground continuity.
5. **Install the CPLD:** Power off the board and press the `EPM7128SLC84` firmly into the PLCC-84 socket, aligning the chamfered corner of the chip with the socket's Pin 1 bevel.

---

## Operation & Programming

### Toolchain Requirements
Because the **MAX 7000S** family is a legacy 5V Altera architecture, modern Intel Quartus Prime versions do not support it. Use:
- **Altera Quartus II Web Edition v13.0sp1** (the final release supporting MAX 7000S devices).
- **USB-Blaster** (or compatible 5V-tolerant JTAG programmer) connected to the board's 10-pin JTAG header.

### Programming Workflow
1. **Power the Board:** Connect a regulated **+5V DC** supply to the barrel jack (the USB-Blaster senses target `VCC` and does not power the board).
2. **Connect JTAG:** Attach the 10-pin ribbon cable from the USB-Blaster to the board's JTAG header, observing Pin 1 orientation.
3. **Load a Test Design:** Open a project from the **`test-programs/`** directory in Quartus II 13.0sp1 (or create a new project targeting `EPM7128SLC84-15`).
4. **Compile & Flash:**
   - Assign pin numbers matching the board layout shown in **`EPM7128S-Dev-Board.schematic.pdf`**.
   - Compile the design to generate a Programmer Object File (`.pof`).
   - Open **Tools → Programmer**, select **USB-Blaster** under *Hardware Setup*, click **Auto Detect** to confirm `EPM7128S` appears in the JTAG chain, check **Program/Configure**, and click **Start**.
5. **Verify Operation:** Because the `EPM7128S` stores its configuration in internal non-volatile EEPROM, your programmed logic executes immediately and persists across power cycles.

---

## License

This project is open-source hardware released under the **BSD 3-Clause License**. See the [`LICENSE`](LICENSE) file for full terms.
