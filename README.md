# 4-Bit Universal Shift Register Using CMOS Logic

## Project Overview

This project presents the design and simulation of a 4-bit Universal Shift Register (USR) using CMOS logic in Cadence Virtuoso.

The design consists of a multiplexer-based input selection network and master–slave D flip-flops. It supports different data-transfer operations controlled by selection inputs.

## Tools Used

- Cadence Virtuoso
- Analog Design Environment (ADE)
- Spectre Simulator

## Design Architecture

The design includes:

- Four parallel data inputs: P0, P1, P2, P3
- Serial inputs: SL and SR
- Selection inputs: S1 and S0
- Clock input: CLK
- Four outputs: Q0, Q1, Q2, Q3
- Multiplexer-based data selection
- Master–slave D flip-flop stages

## Functional Description

A Universal Shift Register can perform four basic operations:

1. Hold the stored data.
2. Shift data left.
3. Shift data right.
4. Load data in parallel.

The operation is selected using S1 and S0. Refer to the actual circuit connections and simulation to document the precise selection-code mapping.

## Simulation and Delay Analysis

The design was simulated in Cadence Virtuoso.

Clock-to-Q delay was measured between the 50% voltage point of the rising clock edge and the 50% voltage point of the output transition.

Supply voltage: 1 V  
Measurement threshold: 0.5 V

| Output | Rising delay (LH) | Falling delay (HL) | Average |
|---|---:|---:|---:|
| Q3 | ≈54 ps | ≈61 ps | ≈58 ps |
| Q2 | N/M | N/M | N/M |
| Q1 | N/M | N/M | N/M |
| Q0 | ≈54 ps | ≈69 ps | ≈62 ps |

The average of the two measurable output delays (Q3 and Q0) is approximately 60 ps.

**Note:** Q1 and Q2 did not toggle in the reported CMOS simulation because the parallel input was 1111. Therefore, their clock-to-Q delays were not measurable in that run. A further simulation with parallel input 1010 is suggested to measure all four outputs.

## Project Files

- `Schematics/` – Top-level and internal circuit schematics.
- `Simulation/` – Testbench and transient simulation waveforms.
- `Results/` – Clock-to-Q delay calculation and results.
- `Documentation/` – Detailed project report, if available.

## Conclusion

The 4-bit Universal Shift Register was designed and simulated using CMOS logic in Cadence Virtuoso. The design demonstrates multiplexer-based data selection and sequential storage using master–slave D flip-flops. The measured average clock-to-Q delay of the two outputs that toggled in the reported simulation was approximately 60 ps.

## Author

Mansi Arya

## Note

This repository documents the design and simulation work. Simulation values are approximate and correspond to the stated test conditions.
