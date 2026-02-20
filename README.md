# CPU Pipeline & Memory Subsystem Simulator (C++)

A cycle-accurate 5-stage pipelined processor simulator implemented in C++.

## Features

- IF, ID, EX, MEM, WB pipeline stages
- RAW hazard detection
- Forwarding logic
- Stall insertion
- Control hazard handling
- Custom assembler
- Performance benchmarking

## Example Result

10 instructions executed in 19 cycles
CPI ≈ 1.9

## How to Run

```bash
g++ src/*.cpp -o cpu_sim
./cpu_sim

