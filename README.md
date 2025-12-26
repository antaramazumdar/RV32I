## Overview
This project is a final for the Computer Architecture course at Olin Colllege of Engineering. The goal of the project was to design an unpipelined, multicycle 32-bit RISC-V integer microprocessor with a Harvard architecture, run it on the iceBlinkPico board and demonstrate its functionality by blinking the onboard LEDs in an interesting pattern.

## RV32I Core Design Process
My design is based on architecture and naming conventions used in Harris and Harris. The top module contains the datapath of the entire processor, the multiplexers and the sequential logic for the states. It also instantiates the following modules (which are separate files) -

- control_unit.sv - the main brain of the RV32I. The control unit outputs control signals that tell every other part when to perform which operation. It also houses the FSM that drives which state of the instruction execution cycle the system is in.
- alu.sv - Arithmetic Logic Unit. This takes two sources (A and B) and performs arithmetic operations based on the value of its control signal. It also returns a zero signal and unsigned and signed comparison signals.
- instr_decoder.sv - Instruction Decoder. This decodes instructions based on opcodes and breaks up the instruction into rs1, rs2, rd, funct3, funct7 for all other operations.
- regfile.sv - Register File. This contains the 32 32-bit integer registers with x0 hard-coded to 0.
- extend.sv - Immediate extender. This computes and loads immediate values for instructions like branches, lui, auipc.

## LED blinking
To show human-visible LED blinking, I chose to slow down the CPU to preserve correct mapping of LEDs with the instructions. This was done by creating a clock divider and a cpu_en (CPU enable) signal that was used instead of the clock signal to progress to the next state in the FSM.

The following patterns are used -

- Red - Fetch State
- Green - Decode State
- Blue - Execute State
- Yellow - Memory State
- Cyan - Writeback State

In addition, I also had the onboard orange LED blink for every new instruction.

## Testing and Reproduction
This repo also includes an iverilog testbench and a sample instruction set. These can be used to simulate the results using a simulator like gtkwave from the OSS CAD suite.