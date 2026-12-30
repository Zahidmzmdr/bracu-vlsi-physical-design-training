# CMOS Inverter

## Overview

A CMOS inverter was drawn in Cadence Virtuoso and simulated. The schematic shows a PMOS pull-up and an NMOS pull-down connected to form the inverter, with `vin` as the input and `vout` as the output. The supply and input high level shown are 1.2 V.

## Technology and devices

- Technology: GPDK045 (45 nm)
- PMOS: `gp45pmos1vt`
- NMOS: `gp45nmos1vt`
- Supply voltage: 1.2 V

## Schematic

![CMOS inverter schematic](images/schematic.png)

## Simulation results

The transient plot shows the output switching opposite to the input over a 0–500 ns displayed time range. The plotted input and output levels are approximately 0 V and 1.2 V. The DC response shows the output transition as the input is swept.

![Transient and DC simulation plots](images/simulation-results.png)

## Reproducibility notes

These screenshots document the design and observed behavior, but do not include the Virtuoso cellview, testbench, model files, or exact simulation settings. Add those files and record the process/model corner, transistor dimensions, transient source parameters, and DC sweep settings if they can be shared. Do not include proprietary PDK or library files.
