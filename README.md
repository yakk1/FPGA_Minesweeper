<a id="readme-top"></a>

<br />
<div align="center">
  <h1 align="center">FPGA Minesweeper</h1>

  <p align="center">
    A hardware recreation of the Windows XP Minesweeper game written in SystemVerilog for the Digilent Arty Z7-20 FPGA SoC.
    <br />
    <br />
    <a href="#about-the-project">About The Project</a>
    ·
    <a href="#target-architecture">Target Architecture</a>
    ·
    <a href="#how-to-play">How to Play</a>
    ·
    <a href="#hardware-architecture">Hardware Architecture</a>
    ·
    <a href="#getting-started">Getting Started</a>
    ·
    <a href="#acknowledgements">Acknowledgements</a>
  </p>
</div>

<details>
  <summary>Table of Contents</summary>
  <ol>
    <li>
      <a href="#about-the-project">About The Project</a>
      <ul>
        <li><a href="#key-features">Key Features</a></li>
        <li><a href="#built-with">Built With</a></li>
      </ul>
    </li>
    <li><a href="#target-architecture">Target Architecture</a></li>
    <li>
      <a href="#how-to-play">How to Play</a>
      <ul>
        <li><a href="#rules-and-mechanics">Rules and Mechanics</a></li>
        <li><a href="#controls">Controls</a></li>
        <li><a href="#heads-up-display-hud">Heads-Up Display (HUD)</a></li>
      </ul>
    </li>
    <li>
      <a href="#hardware-architecture">Hardware Architecture</a>
      <ul>
        <li><a href="#block-diagram">Block Diagram</a></li>
        <li><a href="#module-overview">Module Overview</a></li>
        <li><a href="#memory-and-display-pipeline">Memory and Display Pipeline</a></li>
      </ul>
    </li>
    <li>
      <a href="#getting-started">Getting Started</a>
      <ul>
        <li><a href="#prerequisites">Prerequisites</a></li>
        <li><a href="#building-the-bitstream">Building the Bitstream</a></li>
        <li><a href="#asset-pipeline">Asset Pipeline</a></li>
        <li><a href="#simulation-and-testing">Simulation and Testing</a></li>
      </ul>
    </li>
    <li><a href="#acknowledgements">Acknowledgements</a></li>
  </ol>
</details>

## About The Project

This project implements a hardware version of the Windows XP Minesweeper game running on the PL of a Arty Z7-20 FPGA SoC. The game runs with a $640 \times 480$ VGA output and is controlled by an analog arduino style joystick (KY-023) and push buttons on the FPGA dev board.

### Key Features

* **Guaranteed Safe First Click:** Mine generation occurs after the first click, so that the first tile is always safe.
* **Flood Open** Connected zero-value cells automatically open.
* **Cursor Control:** A KY-023 joystick is sampled with the Xilinx XADC core to control the mouse position. A PS2 mouse is preferrable but I did not have one on hand.
* **Dual-Clock Domain Architecture:** Safe Clock Domain Crossing (CDC) bridges the $125\text{ MHz}$ game logic domain and the $25.2\text{ MHz}$ VGA pixel domain with a 4-phase toggle handshake synchronized to vertical blanking intervals to prevent visual screen tearing.
* **Dual-Port Memory Board State:** The $8 \times 8$ board is stored in a true dual-port Block RAM, providing the game controller with full read/write access on Port A while the video rasterizer reads out scanline tile data on Port B with zero pipeline stalls.
* **Windows XP Visuals:** 4-bit indexed sprites for tiles ($16 \times 16$), interactive faces ($24 \times 24$), LCD counter digits ($13 \times 23$), and cursor ($32 \times 32$) are mapped through a 16-color Color Look-Up Table (CLUT) to recreate the original game colour pallete.

### Built With

* **HDL:** SystemVerilog
* **EDA Toolchain:** AMD/Xilinx Vivado (2020.1+)
* **IP Cores:** Xilinx Clock Wizard (`clk_wiz_0`), Xilinx XADC Wizard (`xadc_wiz_0`)
* **Verification:** Cocotb, Icarus Verilog, Verilator (lint)
* **Asset Tooling:** Python Pillow (PIL)

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## Target Architecture

This project targets the Digilent Arty Z7-20 dev board.

| Parameter | Specification | Details |
| :--- | :--- | :--- |
| **FPGA Device** | Xilinx Zynq-7000 SoC | `xc7z020clg400-1` |
| **Development Board** | Digilent Arty Z7-20 Rev. B | Dual-core ARM Cortex-A9 + 28nm Artix-7 programmable logic |
| **System Clock** | $125\text{ MHz}$ | On-board oscillator connected to pin `H16` |
| **Pixel Clock** | $25.2\text{ MHz}$ | Synthesized via MMCM (`clk_wiz_0`) for standard $640 \times 480$ @ $60\text{ Hz}$ |
| **Display Output** | 12-bit RGB444 VGA | Digilent Pmod VGA module across Pmod headers JA and JB |
| **Analog Joystick** | 2-Axis Potentiometer | ChipKit analog pins A0 (`Vaux1`, pin `D18`/`E17`) and A1 (`Vaux9`, pin `E19`/`E18`) |
| **Buttons** | Pushbuttons | BTN0 (Reset: `D19`), BTN2 (Right Click: `L20`), BTN3 (Left Click: `L19`) |

### Pin Mapping Overview

The Arty Z7-20 dev board pinout for external peripherals is outlined below.

* **Pmod JA (VGA Red and Blue):**
  * `vga_r[3:0]` on pins `Y17`, `Y16`, `Y19`, `Y18` (JA pins 4, 3, 2, 1)
  * `vga_b[3:0]` on pins `W19`, `W18`, `U19`, `U18` (JA pins 10, 9, 8, 7)
* **Pmod JB (VGA Green and Synchronization):**
  * `vga_g[3:0]` on pins `T10`, `T11`, `Y14`, `W14` (JB pins 4, 3, 2, 1)
  * `vga_hsync` on pin `V16` (JB pin 7)
  * `vga_vsync` on pin `W16` (JB pin 8)
* **Joystick**
  * Horizontal Axis $X$: ChipKit A0 differential pair `Vaux1_0_v_p` / `Vaux1_0_v_n`
  * Vertical Axis $Y$: ChipKit A1 differential pair `Vaux9_0_v_p` / `Vaux9_0_v_n`

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## How to Play

The game follows the classic Windows XP minesweeper rules. By default, the game starts with an $8 \times 8$ board, as controlling the mouse with the joystick can be difficult. The board size can be adjusted in `minesweeper_pkg.sv` in powers of 2.
See https://minesweepergame.com/strategy/how-to-play-minesweeper.php to learn how to play.

### Controls

* **Analog Joystick:** Move the joystick to move the cursor. Note that the joystick is hard to use, but is what I had on hand when building the project.
* **BTN3 (Left Click):**
  * Position cursor over a tile and press BTN3 to uncover the tile.
  * Position cursor over the menu smiley face and press BTN3 to restart the game at any time.
* **BTN2 (Right Click):**
  * Position cursor over an unopened tile and press BTN2 to place or clear a flag. Flagged tiles cannot be accidentally opened with a left click.
* **BTN0 (Reset):**
  * Global system reset. Clears the board memory, resets counters, and returns all state machines to their initial state.

### Heads-Up Display (HUD)

* **Left 3-Digit Display:** Mine remaining counter. Starts at $016$ and decrements each time a flag is placed. Supports negative numbers (down to $-99$) if more flags are placed than total mines.
* **Center Face Button:**
  * Smiling: Game in progress / ready.
  * Surprised (O-mouth): Displayed momentarily while holding a click.
  * Sunglasses: Game won.
  * Defeated / Dead (X-eyes): Game lost.
* **Right 3-Digit Display:** Elapsed game timer in seconds, counts up to a maximum $999\text{ s}$.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## Hardware Architecture

### Block Diagram

TODO: Add DrawIO Diagram

### Module Overview

* **`top.sv`:** Top-level hardware module. Instantiates the clock generation wizard, input processing, game logic controller, dual-port BRAM, clock domain synchronizer, and VGA renderer.
* **`minesweeper_pkg.sv`:** Central package containing data types, confiuration, screen and sprite coordinate definitions, packed `tile_t` and `databus_t` struct definitions, BCD arithmetic routines, and sprite address decoders.
* **`board.sv`:** Dual-port RAM storing the $8 \times 8$ tile matrix. Port A operates at $125\text{ MHz}$ for game logic; Port B operates at $25.2\text{ MHz}$ for video output.
* **`game_controller.sv`:** Primary game FSM (`IDLE`, `SETUP`, `OPEN_TILES`, `AWAIT_FLAG`, `FLAG`, `AWAIT_CLICK`, `LOSE`, `WIN`, `RESET`). Manages BRAM Port A bus multiplexing between submodules.
* **`setup_game.sv`:** Handles post-click board initialisation. Places mines and sets up board for play.
* **`open_tile.sv`:** Implements the BFS search to uncover open spaces. Inspects clicked cells and enqueues neighboring zero-cells into `bfs_fifo`.
* **`bfs_fifo.sv`:** FIFO for BFS flood fill.
* **`lfsr.sv`:** 32-bit Galois linear-feedback shift register providing pseudo-random coordinate generation.
* **`mouse_controller.sv`:** Sums 12-bit raw joystick readings from `DRP_read_joystick.sv`, applies deadband and sensitivity adjustments, bounds cursor coordinates to $640 \times 480$, and runs button debouncer.
* **`DRP_read_joystick.sv`:** State machine reading the XADC core to sequentially sample analog channels `Vaux1` (X-axis) and `Vaux9` (Y-axis).
* **`button_decoder.sv`:** Converts cursor screen coordinates into grid coordinates or detects clicks on the face button.
* **`game_timer.sv`:** BCD-encoded seconds timer updated at $1\text{ Hz}$ based on the $125\text{ MHz}$ clock.
* **`game_state_cdc.sv`:** Handshake module with double-flip-flop synchronisers transferring game state variables to the pixel clock domain at the start of each frame.
* **`renderer.sv`:** Composites the background, board tiles, LCD numbers, face button, and mouse cursor, applying pipeline latency matching before passing color indices to the CLUT.
* **`display_timer.sv`:** VGA timing generator generating horizontal and vertical sync pulses, data enable (`de`), and raster coordinates (`sx`, `sy`).
* **`counter_renderer.sv`:** Renders the 3-digit flag and time counters.
* **`sprite_rom.sv`:** Generic ROM inferring Block RAM / distributed ROM initialised with sprite `.mem` files.
* **`clut.sv`:** 16-word Colour Look-Up Table mapping 4-bit palette indices to 12-bit colour values.
* **`debounce.sv`:** Counter-based input debouncer producing single-clock-cycle pulses on button edges.

## Getting Started

### Prerequisites

* **Hardware:**
  * Digilent Arty Z7-20 FPGA Board
  * Digilent Pmod VGA module (connected to headers JA and JB)
  * Analog joystick module (connected to ChipKit A0 and A1)
  * VGA monitor and standard VGA cable
  * Micro-USB programming cable
* **Software:**
  * Xilinx Vivado ML Standard / WebPACK
  * Python 3.8+ with Pillow installed (for modifying sprites):

### Building the Bitstream

The project includes a Vivado build script located in `scripts/build.tcl`.

1. Clone the repository:
   ```bash
   git clone https://github.com/yakk1/FPGA_Minesweeper.git
   cd FPGA_Minesweeper
   ```
2. Open Vivado in batch mode to regenerate the project and IP cores:
   ```bash
   cd scripts
   vivado -mode batch -source build.tcl
   ```
3. Open the newly generated project located in `build/Minesweeper.xpr`:
   ```bash
   vivado ../build/Minesweeper.xpr &
   ```
4. Run Synthesis, Implementation, and Generate Bitstream.
5. Connect your Arty Z7-20 board via USB, power it on, open the Vivado Hardware Manager, and program the device with `top.bit`.

### Asset Pipeline

All assets are stored as PNG sprite sheets in the `python_scripts/` directory:
* `Tiles_Sprite.png` (Tile icons: $16 \times 16$)
* `Face_Sprite.png` (Smiley expressions: $24 \times 24$)
* `Numbers_Sprite.png` (7-segment LCD digits: $13 \times 23$)
* `Cursor.png` (Arrow pointer: $32 \times 32$)

If you edit any of the source images, regenerate the memory initialization files (`.mem`):

```bash
cd python_scripts
python sprite_process.py
python process_cursor.py
```

### Simulation and Testing

Hardware verification testbenches are located in the `tb/` directory:
* **`tb/debounce_tb.py`:** Cocotb testbench verifying button debounce filtering and edge detection.
* **`tb/top_tb.sv`:** Top-level clock and reset stimulus generator for Vivado behavioral simulation.

To execute the Cocotb simulation suite:
```bash
cd tb
pytest debounce_tb.py
```

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## Acknowledgements

* **[Project F - FPGA Graphics](https://projectf.io/):** For the display timings, colour lookup, and graphics theory used for the renderer.

<p align="right">(<a href="#readme-top">back to top</a>)</p>
