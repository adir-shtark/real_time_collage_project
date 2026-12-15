# Real-Time Collage Project

FPGA design for the Digilent Basys3 (Artix-7 `xc7a35tcpg236-1`), built with Vivado 2023.1. A stored cosine is read out at a programmable step, then processed in real time by a FIR filter and two 512-point FFTs. A MicroBlaze processor sets the step size over AXI GPIO.

## Hardware

| Item | Value |
| --- | --- |
| Board | Digilent Basys3, board part `digilentinc.com:basys3:part0:1.2` |
| Device | `xc7a35tcpg236-1` |
| Tools | Vivado 2023.1, Vitis for the MicroBlaze application |
| Clock | 100 MHz oscillator on pin W5 |

The block design is `design_1`. External ports are `clk` and `reset`. Pin constraints are in `constraints/basys3.xdc`. Switch, LED, and UART constraints are included there as comments; the waveform step is driven from inside the FPGA, not from the board switches.

## Data path

1. `blk_mem_gen_0` is a 512 x 16-bit read-only memory initialized from `cos_wave.coe` (one period of a cosine).
2. `DataGen` (`rtl/DataGen.v`) walks that memory. Each clock, the address increases by `sw[8:0]`, so the step sets how fast the waveform plays. The BRAM port is read-only.
3. Each sample is sent on two AXI-Stream masters:
   - 16-bit real data into `fir_compiler_0` (100 MHz sample clock, systolic multiply-accumulate).
   - 32-bit complex data into `xfft_0`, with the imaginary half tied to zero. `tlast` marks address 511, the end of each 512-point frame.
4. The FIR output is combined with a 24-bit zero (`xlconstant_0` and `xlconcat_0`) and streamed into `xfft_1`, a second 512-point pipelined FFT with a 24-bit input.
5. `system_ila_0` captures the GPIO step, the raw wave, the FIR output, both FFT outputs, and `xfft_1` `tlast`.

Both FFTs use pipelined streaming I/O, a transform length of 512, and a 100 MHz target clock.

## Processor

MicroBlaze (`microblaze_0`) has 8 KB of local LMB memory, an MDM debug module, and a clock wizard plus processor-system reset. AXI GPIO `axi_gpio_0` sits at `0x40000000` and its output is wired to `DataGen`'s `sw` input.

`sw/vitis/hello_world_1/src/helloworld.c` configures that GPIO as an output and alternates the data register between `1` and `0xFF`, which changes the waveform step. The matching hardware handoff is `sw/design_1_wrapper_2_fft.xsa`.

## Repository layout

```
UdiProj.tcl          Recreates the Vivado project (name: UdiProj)
rtl/DataGen.v        Address generator and AXI-Stream sources
bd/design_1/         Block design and the ILA block diagram
constraints/         Basys3 XDC
cos_wave.coe         512 x 16-bit cosine initialization file
sw/                  Exported XSA and the Vitis application
```

Generated Vivado and Vitis products (the project directory, IP output, bitstreams, and build files) are gitignored. The sources above are what the recreation script uses.

## Recreate the project

From the repository root, in the Vivado 2023.1 Tcl shell:

```tcl
source UdiProj.tcl
```

Optional arguments:

```tcl
source UdiProj.tcl -tclargs --origin_dir <path> --project_name <name>
```

The script creates `./UdiProj` for the Basys3 part, adds `DataGen.v`, `design_1.bd`, `cos_wave.coe`, and `constraints/basys3.xdc`, and sets up the synthesis and implementation runs. It does not launch those runs. Generate the bitstream from Vivado when the runs are ready, then use the exported XSA with the application under `sw/vitis`.
