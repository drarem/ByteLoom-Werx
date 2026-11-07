# ByteLoom Werx

**Create, weave, and build games for the Atari 8-bit.**

ByteLoom Werx is an integrated game-development environment for the **Atari 8-bit computer family**. It combines the **LoomBASIC** programming language with visual tools for character graphics, tilemaps, sprites, animation, music, and low-level hardware effects—then compiles projects into native **6502 machine code** using **MADS**, producing Atari **`.xex`** executables.

Built for retro developers who want to work close to the Atari hardware without building every editor and runtime from scratch.

> **Development status:** Active development / public-alpha preparation. This repository contains proprietary source code and is intended to remain **private**. Some advanced rendering features are experimental.

## Features

### LoomBASIC and the IDE

- Native **6502 compilation** via MADS—no tokenized BASIC interpreter required at runtime.
- Source editor with project management, code navigation, build/run workflow, and integrated help.
- Debugging tools for 6502 registers, breakpoints, memory inspection, and runtime investigation.
- `.lbas` source files and `.mill` project files, keeping code and visual assets together.

### Visual creation tools

- **Font editor:** Atari character sets, including support for up to eight font banks.
- **Tilemap editor:** Design 40×24 character-based scenes and tile properties.
- **FontBlitter:** Animated character-based objects, particles, and sprite-like effects in GRAPHICS 0.
- **FontAnim64:** 64×64 animated artwork with a GR.0 character renderer and experimental bitmap-mode rendering.
- **Graphics and vector tools:** Create bitmap artwork, lines, circles, and other shapes using native drawing routines.
- **PMG tools:** Design and use Atari player/missile graphics.
- **DLI tools:** Configure display-list-driven visual effects and color changes.
- **Music editor:** Create and arrange music for playback on the Atari's POKEY sound chip.

### Atari hardware integration

- GRAPHICS 0 character-mode rendering and supported Atari bitmap graphics modes.
- Hardware-aware font banks, ANTIC display handling, POKEY audio, and player/missile graphics.
- Build-time asset selection so only the resources needed by a game are included where supported.
- Runtime diagnostics and benchmarks for memory use, sprite preparation, rendering, and pacing.

## Getting started

**Development environment:** Windows with Python 3 and Tkinter; MADS is required to assemble generated Atari source, and an Atari emulator or real machine is needed to run the resulting XEX.

1. Obtain the ByteLoom Werx source distribution and launch its main Python IDE script.
2. Configure the MADS assembler and your preferred Atari emulator, as appropriate for your local setup.
3. Open or create a **`.mill`** project and edit its LoomBASIC **`.lbas`** program.
4. Create fonts, maps, sprites, and optional music using the integrated editors.
5. In the **Skeleton/Export** settings, select the assets and engines the game uses.
6. Choose **Build + Run** to generate and assemble the native XEX and run it in the configured environment.

**Tip:** Having an asset in a `.mill` project does not automatically mean it is linked into the XEX. Select required maps, font banks, songs, and engine components in the Skeleton/Export settings before building.

## Example projects

Development and regression examples include:

| Example | Demonstrates |
| --- | --- |
| **Loom Invaders** | GR.0 gameplay, FontBlitter objects, and formation rendering |
| **Eight-Font Fireworks** | Animated font banks, particle bursts, and POKEY sound effects |
| **Matrix Rain** | Custom-font GRAPHICS 0 effects with smooth character-phase scrolling |
| **FontAnim64 + Vectors** | Shared GR.0 animation/vector rendering and compatibility testing |
| **Bitmap FontAnim64** | Experimental 64×64 animation in GRAPHICS 7+16 and 8+16 |

Example availability and project compatibility can vary by development version.

## Current status and limitations

ByteLoom Werx is usable for exploratory game development, but **not every engine combination is production-ready**.

- **GR.0 FontAnim64 + vectors:** Both can render together without visible animation flicker in recent tests, but **overlapping vector/grid cells can still show artifacts**, including broken lines and repeated glyph patterns. This is an open issue.
- **Bitmap FontAnim64:** GRAPHICS 7+16 and 8+16 demonstrations have run successfully in user testing. Multi-pixel vertical movement has received flicker-reduction work; other movement patterns and heavier scenes still need validation.
- **FontBlitter and memory:** The number of requested objects is not the same as the number of simultaneously renderable objects. Glyph-pool capacity, memory headroom, and composition cost depend on the scene.
- **Combined engines:** Music, sprites, vectors, bitmap graphics, DLI, PMG, and FontAnim64 can have memory or runtime restrictions when combined. Follow each test's supported configuration.

Please reproduce issues using the supplied minimal projects and include the ByteLoom version, graphics mode, build configuration, MADS output, and emulator/hardware details.

## Project file types

| Extension | Purpose |
| --- | --- |
| `.mill` | ByteLoom Werx project and embedded assets |
| `.lbas` | LoomBASIC source code |
| `.asm` | Generated or authored 6502 assembly |
| `.xex` | Compiled Atari executable |
| `.fnt` | Atari font/character-set data |

## Roadmap

Development priorities include improving GR.0 vector/FontAnim64 compositing, expanding bitmap animation support, optimizing rendering performance, strengthening editor workflows, and producing more complete sample games and documentation.

## Licensing and source availability

**Copyright © 2026 Skulltip Studios. All rights reserved.**

**ByteLoom Werx itself is proprietary software.** This GitHub repository is private and is **not an open-source distribution**. Do not redistribute, publish, or license the IDE source or protected internal components without authorization. The full ByteLoom Werx EULA governs use and distribution.

**Games you create are yours.** The ByteLoom Werx EULA permits creators to publish, distribute, and sell their own games and compiled XEX products royalty-free, including generated runtime code linked into those products, subject to the EULA's terms.

---

**ByteLoom Werx** · **LoomBASIC** · **Atari 8-bit** · **6502** · **MADS** · **POKEY** · **ANTIC** · **PMG**

*Weave your imagination into code.*
