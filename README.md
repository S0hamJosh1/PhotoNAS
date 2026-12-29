# PhotoNAS

PhotoNAS is a network storage carrier board for the Raspberry Pi Compute Module 5 Lite. Two M.2 NVMe sockets share the module’s PCIe link through a switch. A USB 3.0 to SATA bridge connects a 5 V, 2.5-inch drive through a single 22-pin SATA receptacle.

**Work in progress.** Component placement and routing are incomplete. The board has outstanding design-rule checks and has not been validated for fabrication.

## Open the design

Open [PhotoNAS.kicad_pro](PhotoNAS.kicad_pro) in KiCad 10 with the standard KiCad libraries installed. Start from [the root schematic](PhotoNAS.kicad_sch) to navigate the six connected sheets. Keep the project library tables, `Library/` and `CM5IO.3dshapes/` together so KiCad can resolve project-relative paths.

The microSD socket’s optional 3D model (`5033981892.stp`) is missing. The footprint and electrical connections are included.

## Layout review

The [PCB](PhotoNAS.kicad_pcb) is configured for six copper layers and 1.6 mm thickness. Confirm the fabrication stackup and reference planes before routing high-speed signals.

- Review the PCIe switch placement, both M.2 sockets and the reference clock coupling and termination.
- Check USB 3.0 and SATA pair routing around the TUSB9261 bridge. J10 is parked outside the board outline pending placement and drive clearance checks.
- Verify the power distribution and drive startup load before fabrication.
