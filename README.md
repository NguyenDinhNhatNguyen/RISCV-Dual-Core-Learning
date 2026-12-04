# Learning and Designing a Multi-core RISC-V System

*Tìm hiểu và thiết kế hệ thống xử lý đa lõi RISC-V*

Project 1 / Đồ án 1 (CE201), Faculty of Computer Engineering, University of Information Technology (UIT), VNU-HCM. Advisor: M.Sc. Ta Tri Duc. Nguyen Dinh Nhat Nguyen (23521043) and Le Hung Phat (23521139), June 2026.

This was our first project on multi-core hardware. We built it to learn how two processor cores share memory and how they agree on who may touch shared data. The system is small, simple and has known mistakes (listed below). It is a study project, not a reusable SoC.

![System block diagram](image/H2.png)

## What we built

- Two single-cycle RISC-V cores. The core started from [govardhnn/RISCV_Single_Cycle_Processor](https://github.com/govardhnn/RISCV_Single_Cycle_Processor); we changed the decoders so that `jalr`, `bne` and `lui` work with GCC output, added a stall input and a simple interrupt.
- A separate instruction ROM for each core, so instruction fetch never waits for the other core.
- A 2x3 crossbar (`crossbar_2x3.v`) between the two cores and three slaves. Each slave has its own round-robin arbiter. When both cores ask for the same slave in the same cycle, one gets it and the other stalls; requests to different slaves go through in parallel.
- An Inter-Core Controller (`InterCore_Ctrl.v`) with a hardware mutex (test-and-set on read) and two mailbox registers that raise an interrupt on the other core.
- Bare-metal C++ firmware that takes the mutex, increments a shared counter in RAM, then releases the mutex.

### Supported instructions

The cores run a subset of RV32I: `lui`, `auipc`, `jal`, `jalr`, `beq`, `bne`, `lw`, `sw`, the register and immediate ALU instructions (add, sub, and, or, xor, slt, sltu, sll, srl, sra) and `mret`. There are no byte or halfword loads and stores, no `blt`/`bge`, and no CSR instructions or `ecall`.

### Memory map

The crossbar decodes address bits [31:16].

| Slave | Address | Contents |
|-------|---------|----------|
| 0 | `0x0000_xxxx` | RAM bank 0, 256 x 32-bit words (1 KB) |
| 1 | `0x1000_xxxx` | RAM bank 1, 256 x 32-bit words (1 KB) |
| 2 | `0x0C00_0000` | ICC: mutex |
|   | `0x0C00_0004` | ICC: mailbox core 0 to core 1 (write raises `irq_core1`, read clears it) |
|   | `0x0C00_0008` | ICC: mailbox core 1 to core 0 |

Instructions come from each core's own ROM (256 words), so code address 0 and data address 0 are different memories. An interrupt makes the core jump to `0x100`; `mret` returns.

## Results

Synthesized with Quartus II 13.0 SP1 for a Cyclone IV E (EP4CE40F23C6):

| | |
|---|---|
| Logic elements | 29,746 / 39,600 (75%) |
| Registers | 18,572 |
| Fmax, slow 1200 mV 85 C model | 32.32 MHz |
| Pins | 34 / 329 |

![Flow summary](image/Flow%20Summary.png)

The memories read asynchronously, so Quartus builds them from flip-flops instead of block RAM (0 memory bits used). That is where most of the 18,572 registers come from. `dummy_out` is an output that ORs the two cores' data addresses, so synthesis does not remove the cores.

From the stall counter in the testbench we estimated an average CPI of about 1.005 for the mutex test. At 32.32 MHz that gives about 155 µs for 5,000 instructions. Both numbers are calculations from simulation and the timing report, not measurements on a board.

## Known limitations

These are things we either did not finish or got wrong:

1. Both cores run the same program: `software/asm/core0.txt` and `core1.txt` hold the same code. `startup.S` sets the stack pointer to `0x1F0` on both cores, so their stacks overlap in RAM bank 0.
2. `Data_Memory` indexes its 256-word array with `A[31:2]` and receives the full address from the crossbar. That works for bank 0, but bank 1 addresses (`0x1000_xxxx`) fall outside the array in simulation. The firmware never uses bank 1.
3. `Data_Memory` still sets a few words at power-up (for example `0xFACEFACE` at address 0), left over from early tests.
4. `DualCore_Top.v` loads the ROM files from absolute paths (`D:/RISCV-Multicore-Project/...`), and `build.bat` points to a toolchain folder on our machine. Both need editing on another computer.
5. The interrupt handler only saves `ra`, so it is only safe for the short test handler in `main.cpp`.
6. The testbench does not check results. It counts stall cycles and measures run time, and we checked correctness by reading waveforms.
7. `software/inc/crossbar.h` is empty.

## Repository layout

```
rtl/core/          RISC-V single-cycle core
rtl/interconnect/  crossbar_2x3.v
rtl/ip/            InterCore_Ctrl.v (mutex, mailboxes)
rtl/memory/        instruction ROM and data RAM
rtl/DualCore_Top.v top level
sim/               DualCore_Top_tb.v
software/          firmware (main.cpp, startup.S, icc.h), linker script, build.bat
quartus/           Quartus project and timing.sdc
archive/           earlier designs: shared bus with a fixed-priority arbiter, 2x2 crossbar, assembly tests
doc/               reports and slides for each project milestone (Vietnamese)
image/             diagrams, waveforms and Quartus screenshots
```

`archive/` keeps the first two attempts. The shared bus let only one core use memory at a time, and the fixed-priority arbiter could starve core 1. Those two problems are why we moved to the crossbar with round-robin arbitration.

## Running it

You need ModelSim (or another Verilog simulator) and the [xPack RISC-V GCC toolchain](https://github.com/xpack-dev-tools/riscv-none-elf-gcc-xpack/releases) (`riscv-none-elf-gcc`).

1. Build the firmware. Edit `TOOLCHAIN_PATH` in `software/build.bat`, then run it. It compiles `main.cpp` and `startup.S` with `-march=rv32i_zicsr` and writes `core0.txt` next to the script. Copy it to `software/asm/core0.txt` and `software/asm/core1.txt`.
2. Fix the two ROM paths in `rtl/DualCore_Top.v` to point to your copy of `software/asm/`.
3. Compile everything in `rtl/` and `sim/`, then run:

   ```tcl
   vsim work.DualCore_Top_tb
   run -all
   ```

   The testbench releases reset (active low) after 30 ns, runs 5,000 ns and prints the stall counts of both cores.
4. For synthesis, open `quartus/RISCV-Multicore-Project.qpf` in Quartus II 13.0 SP1 and compile. `timing.sdc` defines a 50 MHz clock.

## Who did what

Nguyen worked on the system and hardware side: the core wrapper and stall path (`RISCV_Core.v`, `Core_Datapath.v`, `PC.v`), the crossbar and round-robin arbiter, the top level and memory map, the ROM, the build script, `startup.S` and the linker script, and later the Quartus synthesis, timing constraints and performance estimates. He also analysed the fixed-priority 2x2 crossbar in `archive/`.

Phat worked on verification and firmware: checking the modules taken from the base core (`ALU.v`, `Control_Unit.v`, `Main_Decoder.v`, `Register_File.v`), the Inter-Core Controller with its mutex and mailboxes, the shared RAM, the testbench (including the stall counter and timing), `main.cpp` and `icc.h`. He also evaluated the shared-bus design and kept the early assembly tests in `archive/`.

## References

- David Money Harris and Sarah L. Harris, *Digital Design and Computer Architecture: RISC-V Edition*.
- *The RISC-V Instruction Set Manual, Volume I: Unprivileged ISA*.
- Base core: [govardhnn/RISCV_Single_Cycle_Processor](https://github.com/govardhnn/RISCV_Single_Cycle_Processor).
