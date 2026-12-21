# Xilinx ISE Build Evidence Search Specification

## Purpose

Find or reconstruct evidence that establishes which XC9536-family package pins the supplied JEDEC actually configures, then compare that assignment to the Atari cartridge PCB. This is a **verification/evidence task**, not authorization to change the CPLD, JEDEC, PCB, or BOM.

The current assembly/programming release remains blocked until the device identity and JEDEC-to-PCB signal assignments are verified. Preserve original artifacts unchanged and record where each item came from.

## What is known so far

- The supplied JEDEC is `notator_dongle_xilinx.jed`. Its header identifies device `XC9536XL-7-VQ44`, with `QP44` (44 pins) and `QF23328` (fuse count). Its current SHA-256 is `e3dc4ab6e0a3a90ea2ce3b883402e8488b965a4a99cd632e70c68d1eda171efc`.
- The README calls it an XC9536XL design, but the Eagle schematic/board's IC1 manufacturer attribute says `XC9536-15VQG44C`. Do not assume those part labels, speed grades, or device families are interchangeable.
- The generated Verilog header says it was made with Xilinx ISE 14.7 `sch2hdl`, family `xc9500xl`, from `dongle.sch`. It records the original Windows project path as `E:/ElektroSoft/Xilinx/PROJECTS/Atari_Notator_Dongle/`.
- `n_dongle.vf` gives the logical interface and internal logic, but does not contain package-pin constraints or establish what physical pads the JEDEC assigns.
- The PCB's signal nets have been cross-checked against the logical interface. The supplied `report for PCB.pdf` compares XC9536 and XC9536XL pin functions with PCB connections and marks all entries as matching. It is a useful comparison, but currently has no cited manufacturer datasheet and is not an ISE fitter report.

## Search plan: perform in this order

### 1. Ask the original designer / find the original project machine

The path in the generated netlist is the most specific lead. Ask the original designer or whoever has access to the Windows development machine/backups to search:

`E:\ElektroSoft\Xilinx\PROJECTS\Atari_Notator_Dongle\`

Also search the parent folders `E:\ElektroSoft\Xilinx\PROJECTS\` and `E:\ElektroSoft\Xilinx\` in case the project was renamed or moved. Look in the user's Documents/Desktop, Xilinx project working directories, Recycle Bin, external drives, old PC images, cloud backups, email attachments, and any archive supplied with the board files.

Ask specifically for the **whole project directory and its implementation output folders**, not just the schematic or JEDEC. Request the original project before any rebuild.

### 2. Search by filenames and content

Search recursively (including hidden and archived project/back-up locations) for these exact names and patterns:

**Project/source/configuration**

- `Atari_Notator_Dongle`, `dongle.xise`, `*.xise`
- `dongle.sch`, `dongle.v`, `dongle.vf`, `*.v`, `*.vf`
- `*.ucf`, `*.xcf`, `*.gcf` (constraints/settings if used)
- `*.xst`, `*.prj`, `*.cmd`, `*.tcl`, `*.ise`

**Implementation and programming outputs**

- `notator_dongle_xilinx.jed`, `*.jed`, `*.JED`
- `*.rpt`, especially fitter/implementation reports
- `*.pad` (package/pin report), `*.pin`, `*.mrp` (mapping report), `*.bld`, `*.ngd`, `*.ngc`, `*.ncd`, `*.vm6`, `*.jed`
- ISE-generated folders such as `iseconfig`, `xst`, `fit`, `im`, `netgen`, `reports`, `projnav.tmp`, or `xst/projnav.tmp`

Search file contents for `Atari_Notator_Dongle`, `XC9536XL-7-VQ44`, `XC9536XL`, `XC9536`, `xc9500xl`, `dongle`, `ROM3`, `ROM4`, `UDS`, and `D8_OUT` / `D15_OUT`.

If searching on Windows, search `E:\ElektroSoft\Xilinx\PROJECTS` first, then all accessible backup volumes. Include `.zip`, `.7z`, `.rar`, disk images, and source-control history; inspect archives for the filenames above. Do not rely only on a search of the current repository.

### 3. Identify the correct matching build

For each candidate project/output set, record:

- Original folder/archive and full path; who supplied it and when.
- ISE version and device/family/package/speed grade shown in project settings and report headers.
- Project filename, top-level module/design, constraint filenames, and report filenames.
- JEDEC filename, header device, file date/size, and SHA-256.
- Whether that JEDEC hash matches the repository file hash listed above.

Prefer an original fitter/package-pin report from the same implementation run that created the JEDEC. A report that merely targets the same device, or comes from a similarly named project, is not a match.

### 4. Extract and check the package-pin assignment

From the matched fitter/package-pin report, obtain the final logical-signal-to-package-pad table. Verify these PCB assignments one by one (decimal VQ44 pad numbers):

| Logical signal | PCB pad | Logical signal | PCB pad |
|---|---:|---|---:|
| A1 | 39 | D8 | 28 |
| A2 | 40 | D9 | 12 |
| A3 | 41 | D10 | 19 |
| A4 | 42 | D11 | 13 |
| A5 | 5 | D12 | 20 |
| A6 | 6 | D13 | 21 |
| A7 | 7 | D14 | 30 |
| A8 | 8 | D15 | 32 |
| ROM3 | 3 | UDS | 38 |
| ROM4 | 2 |  |  |

Also check JTAG and power/ground entries, unused pins, any reserved/global-control pins, and whether the report shows any pin reassignment or fitting warnings. Make sure the report's package is VQ44 and the device matches the JEDEC target. The PCB net-to-pad table in `PCBWay_order_instructions.md` is a board inspection only; the ISE report must independently agree.

### 5. Tie the PDF's function comparison to manufacturer sources

For `report for PCB.pdf`:

- Identify the exact manufacturer datasheet/document numbers and revisions for both device variants compared in the PDF, if both are genuinely different devices.
- Obtain the manufacturer pinout/function tables for the exact packages and compare every numbered pin, especially dedicated JTAG, VCCINT/VCCIO, GND, global control/clock functions, and user I/O functions.
- Record document title, document number, revision/date, official URL or archive location, and the page/table for each assertion. Save the datasheets or stable links in the evidence folder where licensing permits.
- Replace unsupported checkmarks with citations or add a source column/notes. If a function differs, mark it as a difference and explain whether that affects this design; do not silently call it “Same.”

A datasheet pinout comparison verifies device/package functions; it does **not** substitute for the fitter report that establishes JEDEC signal assignments.

### 6. If the original ISE project is missing

Do not label a fresh build's reports as evidence for the existing JEDEC unless the generated JEDEC is byte-for-byte identical (matching SHA-256) and the project/device/constraints are verified.

If authorized source and constraints are recovered but outputs are missing, build using the documented ISE version/device settings, save the full project and reports, and compare the newly generated JEDEC hash with the repository JEDEC. If it differs, treat it as a new candidate build requiring review and hardware validation—not as confirmation of the old file. If source/constraints cannot be recovered, state that the exact build evidence is unavailable; do not infer assignments from the `.vf`, PDF, or JEDEC header.

## Expected handoff package

Create a folder such as `evidence/ise/` and preserve originals. Include, where available:

1. Original ISE project (`.xise`) and all source files.
2. Constraint files (`.ucf` / applicable constraint formats) and project settings.
3. Matching fitter report (`.rpt`) and package-pin report (`.pad`, `.mrp`, or ISE equivalent).
4. Exact JEDEC from that build, plus a recorded SHA-256.
5. Manufacturer datasheet citations and the reviewed pin-function comparison.
6. A short verification note with a pass/fail/unknown result for every row in the signal-to-pad table above, report/device identity, evidence paths, and reviewer/date.
7. Any mismatch or warning as an explicit issue; no source or generated artifact should be overwritten during evidence collection.

## Completion criteria

- [ ] Original project, constraints, and output reports found, or a documented exhaustive search concludes they are unavailable.
- [ ] The chosen device/package/speed grade is consistent across the project settings, fitter report, and JEDEC, or the discrepancy is documented and remains blocking.
- [ ] The report is demonstrably associated with the exact JEDEC (matching hash where build reproduction is used).
- [ ] Every used logical signal's final package pad matches the PCB table; unused and power/JTAG pins are reviewed too.
- [ ] PDF pin-function statements are supported by the relevant manufacturer datasheet pages.
- [ ] Evidence and verification note are saved without changing the original PCB, JEDEC, or source artifacts.

**Until these criteria pass, CPLD pin assignment and production release remain unverified/blocked.**
