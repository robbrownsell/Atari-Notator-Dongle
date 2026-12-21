# Ordering the Atari Notator/Creator Dongle PCB from PCBWay

This folder contains an Eagle PCB design and a Gerber/drill package for an Atari ST cartridge-port dongle. These instructions cover ordering the **bare PCB**. A fabricated PCB is not a complete working dongle: the parts must be fitted and the CPLD must be programmed.

## Files to send

Upload this existing archive to PCBWay's PCB quotation/order page:

- `Notator_dongle_gerber.zip`

It contains the exported fabrication files, including top and bottom copper, solder mask, silkscreen, board outline, and drill data. Do not upload the `.jed` file as a PCB fabrication layer; it is CPLD programming data. Keep the Eagle source files as your reference:

- `n_dongle.brd` — PCB source
- `n_dongle.sch` — schematic source
- `notator_dongle_xilinx.jed` — CPLD configuration data, not PCB manufacturing data

## Bare PCB order steps

1. Open PCBWay's PCB quote/order page and upload `Notator_dongle_gerber.zip`.
2. Wait for the Gerber viewer to render the design. Check that the board outline, connector fingers, drilled holes, copper layers, solder mask, and silkscreen are present and aligned. Compare the preview with the Eagle board or supplied PDF/photo if needed.
3. Request a quote for **bare PCB fabrication only**. Enter the quantity you want.
4. Review the automatically detected layer count and board dimensions. The design is intended as a two-layer board. If PCBWay detects a different layer count, missing outline, or unexpected dimensions, stop and ask them to review the files rather than guessing.
5. In the order options and fabrication notes, specify that the cartridge-edge contacts are functional electrical contacts. Ask PCBWay to confirm the suitable contact finish (typically hard gold / gold fingers) and edge bevel/chamfer before production. Do not accept HASL on the edge contacts.
6. Confirm the board thickness against a known-good Atari ST cartridge or the target cartridge slot before choosing it. The board must fit correctly; do not assume a generic thickness will work.
7. Ask PCBWay to send any engineering questions and the final fabrication preview for approval before manufacturing. Check the connector orientation and edge-contact geometry especially carefully.
8. Confirm the final quote and place the order only after the finish, bevel, and thickness are agreed.

### Message to include with the quote

> Please quote fabrication of the attached Atari ST cartridge-port dongle PCB from the supplied Gerber and drill files. The design is intended as a two-layer FR-4 board. Please preserve the supplied outline and connector-contact geometry. The edge fingers are functional electrical contacts: please confirm whether you can provide a suitable durable gold-finger finish and bevel/chamfer, and do not apply HASL to those contacts. Please also confirm the available board thickness options before production. Send any questions and the final Gerber preview for approval.

Fill in your required quantity and preferred shipping details in PCBWay's form. Do not specify a thickness or edge-finger plating thickness until you have confirmed what the cartridge slot requires and what PCBWay can provide.

## Important: a bare board is not the dongle

The PCB must still be populated with components, including the XC9536 CPLD, regulator, and capacitors. The CPLD also needs to be programmed with the JEDEC file using compatible hardware/software. PCBWay's standard PCB fabrication order will not do either of those tasks.

Before buying parts or requesting assembly/programming, resolve a mismatch in the project files: the README and JEDEC identify an XC9536XL, while the schematic and board list `XC9536-15VQG44C`. The board supplies 3.3 V to the CPLD. Verify the exact supported part/package and electrical compatibility; do not accept a substitute based only on the similar name. The JEDEC target shown in the file is `XC9536XL-7-VQ44`.

## If you want PCBWay to assemble it

Do not submit an assembly order using the draft files as final production data. The folder now includes [BOM_draft.csv](BOM_draft.csv) and [PickPlace_centroid_draft.csv](PickPlace_centroid_draft.csv), extracted from the Eagle board. They are useful for PCBWay review, but are **not production-released**: component manufacturer part numbers and capacitor ratings are incomplete, JP1 population is unconfirmed, bottom-side placement/orientation must be checked, and the CPLD part-number discrepancy must be resolved first. Assembly preparation should include:

- A checked BOM with exact manufacturer part numbers and approved alternatives (especially the CPLD).
- Pick-and-place/centroid data for all SMD components.
- Assembly drawings and clear instructions for any through-hole or edge-connected parts.
- Confirmation of component availability and package footprints.
- A decision on who supplies and programs the CPLD, plus a verified programming procedure.
- A completed design/manufacturing review, including the edge contacts and required board thickness.

Ask PCBWay whether it can source and assemble the exact CPLD and whether it offers CPLD programming. Do not assume it can program the device or that a substitute part will accept this JEDEC file.

## Final pre-order checklist

- [ ] Correct Gerber ZIP uploaded: `Notator_dongle_gerber.zip`.
- [ ] Gerber preview shows the complete intended board and connector edge.
- [ ] Two copper layers and the outline/drill data are recognized.
- [ ] Cartridge contact finish and bevel/chamfer confirmed with PCBWay.
- [ ] Board thickness verified for the target cartridge slot.
- [ ] No unapproved design changes or component substitutions.
- [ ] For assembly: verified CPLD identity, BOM, placement data, and programming plan are ready.

## Open items for the next reviewer/agent

Work through these items before treating the assembly files as production-ready. Record conclusions, supporting evidence, and any design changes in the project documentation. Do not silently guess or substitute parts.

### 1. Resolve the CPLD identity — blocking

- [ ] Compare the CPLD specified by the schematic/board, the JEDEC target, and the logic/build files. Determine the exact orderable device and package intended by the design.
- [ ] Verify from authoritative manufacturer documentation that the selected device is compatible with the 3.3 V rail, VQ44 footprint/pinout, speed requirements, and the supplied JEDEC programming data.
- [ ] If the source files disagree, identify which artifact is authoritative and document a verified correction path. Do not edit the JEDEC or select a substitute without validating the design and programming compatibility.
- [ ] Update the BOM with the exact manufacturer part number and attach or cite the evidence used to resolve the mismatch.

### 2. Complete and verify the BOM

- [ ] Identify exact manufacturer part numbers for IC3, C3, C4, C10, and C11, including regulator variant and capacitor voltage ratings; confirm all package sizes and pinouts match the PCB footprints.
- [ ] Check the capacitor polarity and values against the schematic and the intended regulator circuit.
- [ ] Decide whether JP1 (the five-pin JTAG header) is populated, and specify its exact type, pitch, orientation, and whether it is through-hole or supplied separately.
- [ ] Mark U$1 as the PCB's Atari cartridge edge-contact feature, not a separately sourced BOM part.
- [ ] Revise [BOM_draft.csv](BOM_draft.csv) into a production BOM with manufacturer, exact MPN, quantity, reference designators, approved alternates (if any), and sourcing/population notes. Flag unavailable or unverified parts instead of inventing details.

### 3. Verify placement and assembly data

- [ ] Confirm the Eagle board origin, units, rotation convention, top/bottom coordinate convention, and whether PCBWay expects mirrored bottom-side coordinates.
- [ ] Cross-check every placement against the board view, package pad numbering, and polarity markers. Pay special attention to bottom-side C10 and C11 and polarized C3/C4/C10.
- [ ] Decide whether JP1 belongs in the assembly placement file; separate SMT and through-hole placements if required by PCBWay.
- [ ] Export or revise [PickPlace_centroid_draft.csv](PickPlace_centroid_draft.csv) to the exact PCBWay format and verify its coordinates/rotations in an assembly preview. Do not treat the current draft conventions as confirmed.
- [ ] Provide assembly drawings or annotated board images showing component polarity, connector orientation, and any parts intentionally not populated.

### 4. Confirm fabrication requirements for the cartridge edge

- [ ] Verify the required finished board thickness and edge profile against a known-good cartridge PCB or reliable connector specification.
- [ ] Confirm with PCBWay the edge-finger plating/finish, bevel, and solder-mask clearance that they can manufacture from the supplied data. Obtain approval of their final fabrication preview before ordering.
- [ ] Check that the supplied Gerber/drill archive imports correctly and that its outline, contact fingers, and drill data match [n_dongle.brd](n_dongle.brd).

### 5. Confirm CPLD programming and final release

- [ ] Establish a reproducible way to program the resolved CPLD with the supplied JEDEC file, including programmer/tool compatibility and any required device settings.
- [ ] Determine whether PCBWay will program the device, or whether programming and functional testing will be done after assembly. Do not assume programming is included in PCB assembly.
- [ ] Validate the completed hardware and programming on appropriate Atari ST hardware/software, and document the test result before releasing an assembled production order.
- [ ] When the above checks pass, save final approved BOM, centroid/placement data, assembly notes, and programming/test instructions; label the draft files as superseded or replace them with clearly versioned released files.
