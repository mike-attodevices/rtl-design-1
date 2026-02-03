# RTL Design Project - Spartan-7 SP701

This project targets the **AMD/Xilinx Spartan-7 SP701 Evaluation Board**.

## Target Device

- **FPGA**: XC7S100-2FGGA676C
- **Board**: SP701 Evaluation Kit
- **Package**: FGGA676
- **Speed Grade**: -2

## Using the atto CLI Tool

Use the `atto` CLI tool for all RTL design tasks in this project.

### Creating a New Design

```bash
atto new <design_name> --target xc7s100-2fgga676c
```

### Building the Design

```bash
atto build
```

### Synthesizing

```bash
atto synth
```

### Running Simulation

```bash
atto sim <testbench_name>
```

### Generating Bitstream

```bash
atto bitstream
```

### Programming the Board

```bash
atto program
```

## SP701 Board Resources

Key peripherals available on the SP701:

- 4 LEDs (directly accessible)
- 4 Push buttons
- 4 DIP switches
- 256 Mb DDR3L SDRAM
- 128 Mb Quad SPI Flash
- USB-UART bridge
- HDMI output
- FMC LPC connector
- Pmod connectors (4x)
- 100 MHz system clock

## Pin Constraints

When assigning pins, refer to the SP701 master XDC constraints file. Common pins:

| Signal | Pin | Description |
|--------|-----|-------------|
| CLK100MHZ | R2 | 100 MHz system clock |
| LED[0] | E13 | LED 0 |
| LED[1] | C13 | LED 1 |
| LED[2] | E16 | LED 2 |
| LED[3] | E17 | LED 3 |
| BTN[0] | J2 | Push button 0 |
| UART_TX | N4 | USB-UART TX |
| UART_RX | L4 | USB-UART RX |

## Workflow

1. Create modules using `atto new module <name>`
2. Write RTL in Verilog or VHDL
3. Create testbenches and simulate with `atto sim`
4. Synthesize and check timing with `atto synth`
5. Generate bitstream with `atto bitstream`
6. Program the SP701 with `atto program`
