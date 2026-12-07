# FPGA Labs

Digital design and embedded firmware labs for the Digilent Nexys A7-100T. The projects cover VHDL design for display control, UART reception, and VGA graphics, along with firmware for PicoBlaze and MicroBlaze and Gray-code counter simulation in SystemC.

## Featured

- [08b · MicroBlaze VGA framebuffer](08b-microblaze-rtl-extension/) connects C firmware to a VHDL VGA controller through AXI and dual-port block RAM. The demo switches between Mandelbrot and Julia sets over UART.
- [08a · Epitrochoid generator](08a-epitrochoid-generator/) draws parametric curves in hardware using direct digital synthesis (DDS). The testbench checks VGA timing, pixel output, and clipping.
- [06 · PicoBlaze counter](06-picoblaze-processor/) implements a four-digit editor in assembly. A Python script assembles the firmware into a VHDL ROM, and the testbench checks button debouncing, edit mode, and display timing.

## Projects

- [01 · Parity generator](01-parity-generator/) displays even or odd parity for eight switch inputs.
- [02 · Gray-code counter](02-gray-counter/) drives three LEDs with a Gray-code sequence.
- [03 · Seven-segment controller](03-led-display-controller/) encodes hexadecimal digits and multiplexes their display.
- [04 · UART monitor](04-rs232-monitor/) displays received bytes in hexadecimal. Its testbench checks baud-rate tolerance and reset during reception.
- [05a · IP core integration](05a-core-generator/) uses a FIFO for UART input and a character ROM for VGA text.
- [05b · Lissajous generator](05b-lissajous-generator/) draws Lissajous curves using DDS and a VGA framebuffer.
- [06 · PicoBlaze counter](06-picoblaze-processor/) implements a four-digit counter and editor in PicoBlaze assembly. Its VHDL testbench checks the buttons, edit mode, and display scan.
- [07 · MicroBlaze calculator](07-microblaze-processor/) runs an integer RPN calculator in C over UART.
- [08a · Epitrochoid generator](08a-epitrochoid-generator/) plots parametric curves in hardware using DDS and displays them over VGA. The testbench checks frame timing and rendered pixels.
- [08b · MicroBlaze VGA framebuffer](08b-microblaze-rtl-extension/) adds memory-mapped video to the MicroBlaze system from lab 07. C firmware writes an RGB332 framebuffer through AXI, while custom VHDL reads it and generates 640×480 VGA timing. The fractal demo switches between Mandelbrot and Julia sets over UART.
- [09 · SystemC Gray-code counter](09-systemC/) checks the counter sequence and reset behavior and writes a VCD trace.

## Run locally

- **Vivado.** Labs 04, 05a, 05b, and 08a were created in Vivado 2019.1. The other FPGA labs use 2019.2. Open the lab's `.xpr` and run behavioral simulation where a testbench is included. In labs 05a and 05b, source `setup_ip.tcl` in the Vivado Tcl Console. In lab 08a, upgrade any locked IP, then run `generate_target all [get_ips {singen video_mem}]`. For a Nexys A7-100T hardware build of lab 04, set the project part to `xc7a100tcsg324-1`.
- **MicroBlaze.** From lab 07 or 08b, run `vivado -mode batch -source create_project.tcl -tclargs build`. Import the exported `mb_system.xsa` into Vitis 2019.2, then build the selected application for a standalone MicroBlaze target. Lab 08b provides separate `demo` and `color_tiles` applications. Include `firmware/` in the application's header search path. The UART is configured for 9600 baud, 8N1.
- **SystemC.** Install SystemC 3.0.0 built with C++17 for the Visual Studio v143 toolset and x64 Debug configuration. Set `SYSTEMC_ROOT` to the installation directory containing `include/` and `lib/`, then build and run `09-systemC/SystemC-example.sln` in `Debug | x64`. Open `gray_counter.vcd` with a separate GTKWave installation.
