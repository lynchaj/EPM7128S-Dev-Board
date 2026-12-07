# EPM7128S Development Board (`EPM7128S-Dev-Board`)

![EPM7128S Development Board](EPM7128S-Dev-Board.jpg)

An open-hardware development board for the **Altera/Intel MAX 7000S `EPM7128SLC84`** CPLD. The board provides an 84-pin PLCC socket, through-hole support circuitry, 5 V power input, exposed I/O, JTAG programming access, and complete KiCad, Gerber, BOM, schematic, and PCB design files.

The repository also includes several archived Quartus test designs under [`test-programs/`](test-programs/) for basic CPLD and board verification.

---

## Table of Contents

1. [Design](#design)
2. [Construction](#construction)
3. [Operation](#operation)
4. [Test Programs](#test-programs)
5. [Repository Contents](#repository-contents)
6. [License](#license)

---

## Design

### CPLD

- **Device:** Altera/Intel `EPM7128SLC84`, 84-pin PLCC
- **Family:** MAX 7000S
- **Logic capacity:** 128 macrocells / approximately 2,500 usable gates
- **Operating voltage:** 5 V
- **Programming interface:** IEEE 1149.1 JTAG
- **Mounting:** 84-pin through-hole PLCC socket for easy replacement

The original `EPM7128S` stores programmed logic in internal non-volatile EEPROM. A programmed design remains installed when power is removed, unless deliberately erased or reprogrammed.

### Board Architecture

The board combines the CPLD with provision for:

- a regulated 5 V DC power input;
- local power filtering and decoupling;
- pull-up, pull-down, termination, or limiting networks using DIP resistor arrays;
- I/O headers or test points for connecting switches, LEDs, logic probes, or external circuitry;
- a JTAG programming interface; and
- a horizontal DC barrel jack for external power.

### Power

Use a regulated **+5 V DC supply** that matches the barrel connector and polarity shown in [`EPM7128S-Dev-Board.schematic.pdf`](EPM7128S-Dev-Board.schematic.pdf). Before first operation, verify:

- the supply voltage with a meter;
- barrel jack polarity;
- 5 V and ground continuity; and
- that no short exists between the 5 V rail and ground.

Do not assume that a USB-Blaster or JTAG cable supplies the board unless it is specifically configured and confirmed to do so. The board should normally be powered separately.

### Schematic and PCB Sources

The original design sources are KiCad project files:

- [`EPM7128S-Dev-Board.kicad_sch`](EPM7128S-Dev-Board.kicad_sch) — schematic
- [`EPM7128S-Dev-Board.kicad_pcb`](EPM7128S-Dev-Board.kicad_pcb) — PCB layout
- [`EPM7128S-Dev-Board.kicad_pro`](EPM7128S-Dev-Board.kicad_pro) — KiCad project
- [`EPM7128S-Dev-Board.schematic.pdf`](EPM7128S-Dev-Board.schematic.pdf) — printable schematic
- [`EPM7128S-Dev-Board.PCB.pdf`](EPM7128S-Dev-Board.PCB.pdf) — printable board layout

Additional routing and CAD artifacts include Specctra/FreeRouting files (`.dsn`, `.ses`, `.rules`) and 3D models for the horizontal barrel jack.

---

## Construction

### 1. Fabricate the PCB

The [`EPM7128S-Dev-Board Gerbers.zip`](EPM7128S-Dev-Board%20Gerbers.zip) archive contains the fabrication package. The uncompressed files are in [`Gerbers/`](Gerbers/). Standard two-layer 1.6 mm FR-4 construction is appropriate; confirm the exact copper weight and finish with the PCB vendor.

### 2. Source Components

Use the following references when selecting parts:

- [`EPM7128S-Dev-Board.csv`](EPM7128S-Dev-Board.csv)
- [`EPM7128S-Dev-Board.xml`](EPM7128S-Dev-Board.xml)
- [`bom/ibom.html`](bom/ibom.html) — interactive BOM and placement view
- [`bom/`](bom/) — additional BOM output

Obtain an `EPM7128SLC84` CPLD and an 84-pin through-hole PLCC socket. Verify speed grade, package, and markings against the schematic and the CPLD supplier's datasheet before ordering.

The board uses DIP resistor networks. Confirm resistance and pin configuration in the schematic and the matching supplier datasheets:

- [`Beckman 899-3-470 2322575.pdf`](Beckman%20899-3-470%202322575.pdf)
- [`Bourns 4100R.pdf`](Bourns%204100R.pdf)
- [`MDP14_VishaySiliconix.pdf`](MDP14_VishaySiliconix.pdf)
- [`tt electronics_890-1210339.pdf`](tt%20electronics_890-1210339.pdf)

### 3. Assemble in Stages

1. Inspect the PCB and clean residue or sharp plating edges.
2. Solder low-profile passives and DIP resistor networks first.
3. Install the 84-pin PLCC socket. Align the socket bevel or corner marking with the silkscreen Pin 1 marking.
4. Solder connectors, headers, switches, LEDs, and the barrel jack.
5. Inspect every solder joint, especially under the socket and around power pins.
6. Use a meter to confirm no short exists between `VCC` and `GND`.
7. With the CPLD removed, apply power and verify 5 V at the CPLD VCC pins.
8. Remove power before inserting the CPLD. Align the chamfered CPLD corner with the socket Pin 1 indicator and seat the chip gently.

### 4. Initial Inspection

Before connecting external loads:

- confirm supply polarity;
- verify 5 V and ground at multiple points;
- check JTAG header orientation;
- ensure the socket and CPLD are aligned;
- inspect all I/O connections for accidental shorts; and
- confirm that connected peripherals are 5 V-compatible or include suitable logic-level protection.

---

## Operation

### Programming Toolchain

The MAX 7000S family is legacy hardware. Modern Quartus Prime releases generally do not include support for these devices. A suitable toolchain is:

- **Quartus II 13.0sp1** for MAX 7000S design entry, synthesis, fitting, and programming;
- a compatible JTAG adapter such as an **Altera USB-Blaster**; and
- a **separate regulated 5 V supply** for the board when required.

### JTAG Connection

1. Power off the board and programming adapter.
2. Identify Pin 1 on the board JTAG header and on the ribbon cable or adapter.
3. Connect JTAG while the board is off.
4. Apply 5 V to the board.
5. Start Quartus II and open the Programmer.
6. In **Hardware Setup**, select the USB-Blaster.
7. Use **Auto Detect** to confirm the `EPM7128S` appears in the JTAG chain.

Do not connect or disconnect JTAG wiring while power is applied.

### Compile and Program

1. Open or create a Quartus II project for `EPM7128SLC84`.
2. Add the VHDL or Verilog source and select the desired speed grade.
3. Assign project pins to the schematic and board physical I/O.
4. Compile the design and inspect fitter warnings.
5. In the Programmer, select the generated `.pof` file.
6. Enable **Program/Configure** and start the programming operation.
7. Confirm the Programmer reports success before removing power or disconnecting JTAG.

Quartus and individual adapter revisions vary. Follow the **Quartus II 13.0sp1** interface and USB-Blaster documentation for the exact menu names and driver setup.

### Functional Check

After programming:

- remove no test wiring before power is stable;
- observe LEDs or logic outputs as described by the test design;
- verify assigned pins with a logic probe or oscilloscope; and
- retest after a power cycle to confirm that the EEPROM-based configuration was retained.

---

## Test Programs

The [`test-programs/`](test-programs/) directory contains Quartus project archives and a board photograph. Treat these as board-level regression or bring-up examples rather than as a polished library.

| Archive | Intended use |
| :--- | :--- |
| [`CPLD_1.zip`](test-programs/CPLD_1.zip) | Saved CPLD test project archive |
| [`CPLD_Test.zip`](test-programs/CPLD_Test.zip) | General CPLD test project archive |
| [`First.zip`](test-programs/First.zip) | Initial CPLD bring-up project, useful as the earliest board exercise |
| [`NAND1_dir.zip`](test-programs/NAND1_dir.zip) | NAND-oriented logic test project |
| [`Andrew's EPM7128S dev board.jpg`](test-programs/Andrew's%20EPM7128S%20dev%20board.jpg) | Photograph associated with board test work |

### Using a Test Archive

1. Install and configure Quartus II 13.0sp1.
2. Extract one archive into a working directory outside the repository if project paths should not be modified.
3. Open the extracted `.qpf` Quartus project file if present.
4. Select `EPM7128SLC84` and the appropriate speed grade.
5. Review device and pin assignments against [`EPM7128S-Dev-Board.schematic.pdf`](EPM7128S-Dev-Board.schematic.pdf). Test archives may contain an earlier pin assignment or a specific prototype wiring arrangement.
6. Compile the project and resolve any warnings or missing source files.
7. Program the board using JTAG and verify the behavior described by the source or board wiring.

### Recommended Bring-Up Sequence

1. **Power and continuity:** inspect and power the empty board before installing the CPLD.
2. **First test:** use `First.zip` as an initial Quartus design or as a reference for project setup.
3. **Logic test:** use `CPLD_1.zip` or `CPLD_Test.zip` to exercise programmed logic and physical I/O.
4. **Gate test:** use `NAND1_dir.zip` to exercise a minimal logic function, if the project assignment matches available board I/O.
5. **Retention test:** cycle power and confirm the configuration remains programmed.
6. **Repeatability test:** recompile or reprogram to confirm JTAG, pin assignments, and the board chain are stable.

Before using an external LED or switch, check the test project's pin assignment and resistor network configuration. Connect only approved logic levels and add current limiting where the design does not already provide it.

---

## Repository Contents

| File or directory | Purpose |
| :--- | :--- |
| `EPM7128S-Dev-Board.kicad_pro`, `.kicad_sch`, `.kicad_pcb` | Native KiCad design files |
| `EPM7128S-Dev-Board.schematic.pdf` | Printable schematic |
| `EPM7128S-Dev-Board.PCB.pdf` | Printable PCB plot |
| `EPM7128S-Dev-Board.jpg` | Board preview image |
| `EPM7128S-PLCC-84.kicad_sym` | Custom PLCC-84 symbol |
| `PTHelement.pretty/` | Custom through-hole footprint library |
| `sym-lib-table`, `fp-lib-table` | KiCad library lookup tables |
| `EPM7128S-Dev-Board.dsn`, `.ses`, `.rules` | FreeRouting/Specctra routing artifacts |
| `BarrelJack_Horizontal.step`, `.wrl` | Horizontal barrel jack 3D models |
| `Gerbers/`, `EPM7128S-Dev-Board Gerbers.zip` | PCB fabrication outputs |
| `bom/`, `EPM7128S-Dev-Board.csv`, `.xml` | Bill of Materials |
| `test-programs/` | Quartus test project archives and photo |
| `*.pdf` | Resistor network datasheets |
| `LICENSE` | BSD 3-Clause License |

---

## License

This project is open-source hardware under the **BSD 3-Clause License**. See [`LICENSE`](LICENSE) for the full terms.
