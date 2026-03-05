# Smart Traffic Light Controller (Basys 3 FPGA, VHDL)

A VHDL project that implements an **intelligent traffic light controller** on the **Digilent Basys 3** FPGA board.  
The design is built around a **Finite State Machine (FSM)** with **priority for Road A**, using switch inputs as traffic sensors and LEDs to display the current light states.

## Features
- **FSM-based controller** with the following states:
  - `A_GREEN`, `A_YELLOW`, `B_GREEN`, `B_YELLOW`, `B_EXTENDED`
- **Road A priority logic** (Road B gets green only when requested and timing constraints allow)
- **Adaptive timing** for Road B via an **extension state** (`B_EXTENDED`) when traffic on Road B persists
- **1 Hz tick generator** from the Basys 3 **100 MHz clock** for second-based phase timing
- Simple hardware I/O:
  - **Switches** emulate traffic sensors and reset
  - **LEDs** display the active light (R/Y/G) for each road

## Hardware / Tools
- Board: **Digilent Basys 3 (Artix-7)**
- Language: **VHDL**
- Toolchain: **Xilinx Vivado**
- Constraints: **XDC** pin mapping for clock, switches, LEDs

## I/O Mapping (Basys 3)
### Inputs
- `clk` : 100 MHz onboard clock
- `sw[0]` : `Sa` (traffic sensor for Road A)
- `sw[1]` : `Sb` (traffic sensor for Road B)
- `sw[15]` : `rst` (reset)

### Outputs (LEDs)
- `led[0]` : Road A **Red**
- `led[1]` : Road A **Yellow**
- `led[2]` : Road A **Green**
- `led[3]` : Road B **Red**
- `led[4]` : Road B **Yellow**
- `led[5]` : Road B **Green**

## Timing / Behavior
The controller advances once per second (via the 1 Hz tick). Default phase durations:
- Road A Green: **60 s** (can switch to yellow only if `Sb=1`)
- Yellow phases: **5 s**
- Road B Green: **50 s**, then:
  - If `Sa=1` → transition toward Road A (via `B_YELLOW`)
  - If `Sb=1` and `Sa=0` → enter `B_EXTENDED`
- Road B Extended: **10 s** increments while `Sb=1` and `Sa=0`

> Note: The 1 Hz divider constant assumes a **100 MHz** clock. If your board clock differs, update `CLOCK_FREQ`.

## How to Build / Run (Vivado)
1. Create a new Vivado RTL project (select **Basys 3** board / Artix-7 part).
2. Add VHDL sources:
   - `Traficfsm.vhd`
   - `traffic_light_top.vhd`
3. Add the constraints file (`.xdc`) for Basys 3 pins.
4. Set `traffic_light_top` as the **Top Module**.
5. Run **Synthesis → Implementation → Generate Bitstream**.
6. Program the FPGA (Hardware Manager).
7. Use switches `sw[0]`, `sw[1]` to emulate traffic and observe LEDs.

## Quick Demo
- Set `sw[15]=1` then `0` to reset.
- Toggle `sw[1]` to request Road B green after Road A timing allows.
- Toggle `sw[0]` to request Road A priority return.
- Watch LEDs 0–2 (Road A) and 3–5 (Road B).

## Notes / Possible Improvements
- Make timings configurable via generics
- Add pedestrian crossing input and state
- Add a proper debouncer for switch inputs
- Add a testbench for automated simulation
