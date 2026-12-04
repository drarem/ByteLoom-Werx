# ByteLoom Werx v6.02.00 Reed — LoomBASIC User Manual

*An informal guide to native Atari 8-bit programming, art, music, maps, and the Reed compiler.*

**Edition:** Revised December 2026 (v6.02.00 workflow) · **Language:** LoomBASIC (`.lbas`) · **Project:** ByteLoom Werx (`.mill`) · **Target:** Atari 8-bit XEX assembled by MADS.

> **About this manual.** This guide is based on the command/help tables and compiler implementation in **ByteLoom Werx v6.01.98 Reed** and checked against the **v6.02.00 Reed** IDE updates. The appendix is a reference catalog, not a promise that every experimental feature can coexist in a 48K game. Features marked experimental should be tested in Altirra. Where the built-in Help describes old or specialized engines, those notes are preserved rather than silently replaced with guessed APIs. Consult the build's Help/F1 and generated `_usage.txt` for asset-specific constraints.

## Contents

1. [Definitions and essential terms](#1-definitions-and-essential-terms)
2. [Build your first program](#2-build-your-first-program)
3. [Types, variables, constants, and arrays](#3-types-variables-constants-and-arrays)
4. [Expressions, conditions, and loops](#4-expressions-conditions-and-loops)
5. [Procedures vs. functions](#5-procedures-vs-functions)
6. [The `@` prefix and native commands](#6-the--prefix-and-native-commands)
7. [Graphics, fonts, maps, and screen control](#7-graphics-fonts-maps-and-screen-control)
8. [Sprites, FontBlitter, PMG, and animation](#8-sprites-fontblitter-pmg-and-animation)
9. [Music, POKEY sound, and VBI](#9-music-pokey-sound-and-vbi)
10. [Memory: `MSET`, `MMOVE`, `FILL`, `COPY`](#10-memory-mset-mmove-fill-copy)
11. [Inline assembly and source includes](#11-inline-assembly-and-source-includes)
12. [Input, files, strings, and diagnostics](#12-input-files-strings-and-diagnostics)
13. [The IDE workflow and build settings](#13-the-ide-workflow-and-build-settings)
14. [Recipes and practical tips](#14-recipes-and-practical-tips)
15. [Alphabetical and grouped command reference](#15-alphabetical-and-grouped-command-reference)

---

## 1. Definitions and essential terms

| Term | Meaning |
|---|---|
| **LoomBASIC** | The `.lbas` source language. Reed compiles to native 6502/MADS assembly; the XEX doesn't need a BASIC interpreter. |
| **ByteLoom Werx** | The editor/IDE for source, fonts, graphics, tilemaps, PMG, FontBlitter, and LoomMusic assets. |
| **`.mill`** | Editable project containing artwork, maps, music, and IDE state; it is **not** the executable. |
| **`.lbas`** | LoomBASIC text source code; readable/editable outside the IDE. |
| **`.asm`** | Generated or hand-written MADS assembly source. |
| **`.xex`** | Atari executable created by MADS. |
| **BYTE** | Unsigned 8-bit variable, 0–255. |
| **WORD** | Unsigned 16-bit variable, 0–65535. |
| **INT** | Experimental **signed** 16-bit variable, −32768…32767, added in 6.01.98. |
| **DWORD** | Unsigned 32-bit integer storage. |
| **FIXED** | Signed 16.16 fixed-point number for fractional calculations. |
| **CONST / ENUM** | Compile-time names with no independent runtime storage. |
| **DIM** | Defines an array; the bound is the **last valid index**, not number of elements. |
| **PROC** | User-defined subroutine, ending in `ENDPROC`, called with `@Name` in the documented form. |
| **Function / intrinsic** | An expression returning a value, e.g. `PEEK(20)`, `RANDOM()`, `ADR(BUF)`. This is different from a `PROC` call that performs a task. |
| **`@` native call** | A LoomBASIC convention for calling native engine helpers or a user-defined `PROC`. Some supported engine commands also accept a spelling without `@`. |
| **SB_RESULT** | Shared 16-bit result/status set by many native calls; read it immediately after the call. |
| **VBI** | Vertical Blank Interrupt, usually 60 Hz NTSC / 50 Hz PAL; music and display synchronization can use it. |
| **DLI** | Display List Interrupt for changing colors/visual settings partway down the screen. |
| **PMG** | Atari hardware Player/Missile Graphics: hardware sprite planes, independent of FontBlitter glyphs. |
| **FontBlitter** | Graphics 0 software sprite compositor using character/font glyphs and protected drawing buffers. |
| **Font bank** | 1 KB of 8×8 character definitions. Multiple banks may provide animation frames. |
| **Tilemap** | A 40×24 Graphics 0 map (960 character cells) or a supported larger world/map. |
| **Screen code** | Character value displayed on screen; distinguish from ATASCII when writing raw screen memory. |
| **MADS** | External 6502 assembler used to build the final native XEX. |

### Names and numeric literals

```basic
BYTE LIVES=3
WORD SCORE=0
INT BLIMP_X=-20
CONST SPEED=2
ENUM 5,FOREST,GRAVEYARD

SCORE=SCORE+100
PRINT "SCORE ";SCORE
```

Typical literals: decimal `100`, hexadecimal `$D20A`, and decimal fixed-point `1.5` with a `FIXED` variable. Many native commands accept expressions as their parameters.

## 2. Build your first program

```basic
' Hello, Atari — Reed LoomBASIC
GRAPHICS 0
POKE 752,1     ' hide OS text cursor
PRINT "HELLO FROM LOOMBASIC"
PRINT "PRESS ANY KEY"
WaitKey()
END
```

Open/create a `.lbas` source in ByteLoom Werx, choose **Build** (Debug for diagnostics or Release for a smaller build), and let MADS assemble the generated source. Configure the MADS path and optional Altirra path in Build Settings. The IDE builds a `.xex` and usually a `_usage.txt` file describing linked assets and memory headroom.

**Tip:** `ScreenHide` / `ScreenShow` conceal level transitions without switching ANTIC DMA off:

```basic
ScreenHide
DrawMapIndex 0
SetFont 0
DrawPMG
ScreenShow
```

Call `ScreenShow` only after the scene has been prepared. `GRAPHICS 0` clears the current screen; redraw afterward if needed.

## 3. Types, variables, constants, and arrays

| Declaration | Bytes per element | Range / notes |
|---|---:|---|
| `BYTE A=1` | 1 | 0–255, wraps on overflow |
| `WORD X=320` | 2 | 0–65535 (unsigned) |
| `INT X=-15` | 2 | −32768…32767; signed printing/comparisons; experimental |
| `DWORD D=100000` | 4 | Unsigned 32-bit |
| `FIXED F=1.25` | 4 | Signed 16.16 fractional representation |
| `STRING Name(20)` | Capacity + headers | Writable text with declared capacity |

```basic
BYTE A=1,B=2
WORD X,Y,I
INT AX=-15
INT BX=-100
PRINT AX+BX       ' -115 on supported Reed builds

CONST ROCKETS=4
ENUM 10,IDLE,FLYING,EXPLODING

DIM SPARKX(31) WORD      ' 32 WORD entries: 0..31
DIM SPARKFRAME(31) BYTE  ' 32 BYTE entries
DATA SPEEDS() BYTE = 1,2,3,4
PRINT SIZEOF(SPARKX)
```

**`INT` is new in Reed 6.01.98.** Its signed addition, subtraction, comparisons and printing have targeted compiler coverage. Signed division, modulo, mixed-type casts, and all overflow edge cases are not fully proven; test them before relying on them in a release game. `WORD` remains unsigned. Avoid changing legacy `WORD` declarations blindly.

`ADR(variable)` gets its storage address; `SIZEOF(variable)` returns its declared byte size. `DIM BUF(127) BYTE` creates **128 bytes**.

## 4. Expressions, conditions, and loops

```basic
WORD I=0
BYTE ALIVE=1
FOR I=0 TO 9
  IF I=5
    PRINT "HALFWAY"
  ELSE
    PRINT I
  ENDIF
NEXT I

WHILE ALIVE=1
  ' Move objects, test input, update state
  ALIVE=0
WEND

DO
  PAUSE
  EXIT
LOOP
```

`FOR/NEXT` supports constant and dynamic bounds; Reed has specialized compact paths for constant-bound loops. `MOD` computes a remainder. `AND`, `OR`, `NOT` are supported in conditions; bitwise syntax includes `&`, `|`, `^`, `~` on integer values. `INC X` and `DEC X` provide compact increment/decrement for supported scalar integers.

### Joystick example

```basic
BYTE JOY=15
WORD PLAYERX=160
JOY=STICK(0)
IF (JOY & 4)=0 THEN PLAYERX=PLAYERX-1   ' left (active low)
IF (JOY & 8)=0 THEN PLAYERX=PLAYERX+1   ' right
IF STRIG(0)=0 THEN PRINT "FIRE"
```

## 5. Procedures vs. functions

A **procedure** is an action/subroutine. A **function** supplies a value to an expression. Do not confuse a `PROC` with a regular expression function.

```basic
WORD X=0
PROC MoveRight
  X=X+1
ENDPROC

@MoveRight
PRINT X
```

`PROC … ENDPROC` emits a reusable subroutine, ordinarily only **one copy** in the binary. The call has a small JSR/RTS overhead. The documented LoomBASIC `PROC` syntax does **not** declare named argument parameters; use shared variables or the native argument convention. The optional-`@` change is only guaranteed for known native engine commands, **not arbitrary user procedure names**.

A **built-in function** looks like this:

```basic
WORD T=0
BYTE D=0
T=PEEK(20)       ' current low VBI clock byte
D=RANDOM() MOD 6 ' 0..5
PRINT LEN("ATARI")
```

Some native calls are procedure-like but return a value via `SB_RESULT`:

```basic
WORD MAPADDR=0
@MapDataAddress 0
MAPADDR=SB_RESULT
```

**User-defined expression-returning `FUNC`/`ENDFUNC`:** these words are recognized in portions of IDE editing support, but this manual does **not** claim a documented implementation of parameterized user functions in the native compiler. Use `PROC` plus an output variable until that feature is confirmed.

Legacy `GOSUB` / `RETURN` and labels also exist, but `PROC` is easier to organize for larger games.

## 6. The `@` prefix and native commands

The established form is `@NativeCommand parameters`. As of Reed v6.02.00, a **known subset** of built-in commands also accepts the unprefixed form. For example, both are documented:

```basic
@DrawPMG
@MovePMG 0,100,50
@PMGTick

DrawPMG
MovePMG 0,100,50
PMGTick
```

This compatibility includes main PMG commands, many FontBlitter calls, map/font/DLI calls, and common LoomMusic calls. **It is not a blanket promise that every `@` helper can omit the prefix.** Keep `@` for niche APIs unless Help or a compiler test confirms the alias. A native helper can place a return code or value in `SB_RESULT`; this is **not** the same as a BASIC function call.

| Aliased built-in | Example |
|---|---|
| `DrawPMG` / `@DrawPMG` | `DrawPMG` |
| `MovePMG` / `@MovePMG` | `MovePMG 0,120,60` |
| `PMGTick` / `@PMGTick` | `PMGTick` |
| `FontBlitUpdateAll` / `@FontBlitUpdateAll` | `FontBlitUpdateAll ADR(BO),ADR(BX),ADR(BY),ADR(BF),COUNT` |
| `FontBlitSetBackgroundBank` / `@…` | `FontBlitSetBackgroundBank FRAME` |
| `StartMusic` / `@StartMusic` | `StartMusic` |
| `DrawMapIndex` / `@DrawMapIndex` | `DrawMapIndex 0` |
| `EnableDLI` / `@EnableDLI` | `EnableDLI` |
| `SetFont` / `@SetFont` | `SetFont 0` |

## 7. Graphics, fonts, maps, and screen control

```basic
GRAPHICS 0
LoadFonts
DrawMapIndex 0
SetFont 0
HideCursor
```

`GRAPHICS 0` uses a 40×24 text/map screen (960 bytes). `DrawMapIndex N` displays an exported map from the `.mill`. `SetFont N` selects an exported font bank. `EnableDLI` activates an authored DLI scene when configured. Animated backgrounds with active FontBlitter should prefer `FontBlitSetBackgroundBank FRAME` instead of indiscriminately poking CHBASE.

### Plotting and vector shapes

```basic
GRAPHICS 8+16
PLOT 20,20
DRAWTO 100,80

' Or use vector helpers:
VLine 10,10,80,40,1
VCircle 90,60,12,1
VBoxF 5,5,20,20,1
```

Bitmap `PLOT`/`DRAWTO` support differs from text-mode vector composition. For Graphics 0, use the documented native vector Begin/End mechanisms and the FontBlitter compatibility rules. The editor can export authored vector layers.

### Text on animated Graphics 0 scenes

`PRINT` writes through the text environment; `POS@`, `Text`, `TextNum` and the retained HUD commands have different integration details. In scenes with animated font banks and FontBlitter, raw screen writes can conflict with its journal. For a moving score/HUD, prefer documented HUD operations and test for glyph restoration; don't assume changing CHBASE will fix text compositing.

## 8. Sprites, FontBlitter, PMG, and animation

### Friendly sprite API

```basic
GRAPHICS 0
DrawMapIndex 0
SpriteInit 8
Sprite 0,1,100,50,0

DO
  MoveSprite 0,100,50
  UpdateSprites
  PAUSE
LOOP
```

Graphics 0 uses the FontBlitter-backed sprite path. In supported bitmap modes, the same game-friendly calls use the bitmap sprite renderer, with different limits. Sprite slots are **instances**; the artwork ID refers to an authored object.

### Native FontBlitter array update

```basic
CONST COUNT=4
DIM BO(3) BYTE
DIM BX(3),BY(3) WORD
DIM BF(3) BYTE

BO(0)=1
BX(0)=100
BY(0)=60
BF(0)=0
BO(1)=255      ' hidden instance

FontBlitUpdateAll ADR(BO),ADR(BX),ADR(BY),ADR(BF),COUNT
```

`BO` is the object ID array, `BX` and `BY` positions in pixels, `BF` animation-frame IDs, `COUNT` instance count. Object 255 means hidden. Normal safe configuration defaults are available in the later Reed compiler; explicit `FontBlitInit`, `FontBlitSetGlyphSharing`, `FontBlitSetOverflowPolicy`, and `FontBlitSetSpriteContrast` remain for advanced control. **Do not** disable glyph protections/double buffering simply to reclaim a few bytes.

### Hardware PMG blimp with animated tail

```basic
INT BLIMP_X=320
WORD BLIMP_Y=40

DrawPMG
MovePMG 0,BLIMP_X,BLIMP_Y
MovePMG 1,BLIMP_X+12,BLIMP_Y
MovePMG 2,BLIMP_X+24,BLIMP_Y
MovePMG 3,BLIMP_X+36,BLIMP_Y

DO
  BLIMP_X=BLIMP_X-1
  IF BLIMP_X<-52 THEN BLIMP_X=320
  MovePMGX 0,BLIMP_X
  MovePMGX 1,BLIMP_X+12
  MovePMGX 2,BLIMP_X+24
  MovePMGX 3,BLIMP_X+36
  PMGTick
  PAUSE
LOOP
```

PMG0–2 can have single-frame body parts; PMG3 can have two propeller frames. Normal-width Atari PMG horizontal pixels and LoomBASIC's logical coordinates need not have the same spacing. Reed's experimental offscreen PMG movement should clip the players rather than clamp them together. In v6.01.89 and later, same-height animation frame replacement avoids the earlier full erase/flicker.

### Font Tile Editor and Bake to Font

The Font Tile Editor can edit a chosen group of 1×1 through 4×4 8×8 characters as a continuous bitmap, with **Linear** and **Palette-grid** glyph mapping. Palette Ctrl+C/Ctrl+V preserves the selected table shape; tile editing can interpret a horizontal group as a 2×2 bitmap separately. **Bake to Font** transfers artwork from a FontBlitter object into chosen font characters. Check reserved glyphs and whether changing a shared glyph affects other map cells.

## 9. Music, POKEY sound, and VBI

```basic
StartMusic      ' exported LoomMusic song, VBI-driven
Sound 4,48,8,13 ' channel 4, divider 48, distortion 8, volume 13
SoundOff 4
StopMusic
```

The direct `Sound CHANNEL,FREQUENCY,DISTORTION,VOLUME` call uses channels **1…4** as defined by LoomBASIC. The sound command doesn't reserve channels for music: make sure LoomMusic is arranged to leave channel 4 free if you use it for effects. `SFX`/`SFXTick`/`SFXStop` offer another one-shot path. `SFXTick` is **game-loop-driven**; it is not an automatic interrupt timer.

`StartMusic` automatically brings in the selected song on supported newer Reed builds even if the asset profile was previously disabled. The Atari OS clock at `PEEK(20)` advances with VBI and is useful for animation pacing, but wraparound must be handled. Font bank copying should remain outside an interrupt; use the VBI for cadence/safe publish, not heavy glyph work.

## 10. Memory: `MSET`, `MMOVE`, `FILL`, `COPY`

These are LoomBASIC native memory operations. Use the exact command names and parameter order shown below:

| Command | Signature | Purpose |
|---|---|---|
| **`MSET`** | `MSET address,count,value` | Fill `count` bytes at `address` with a byte value. |
| **`MMOVE`** | `MMOVE source,destination,count` | Copy `count` bytes; supports overlapping ranges like `memmove`. |
| **`FILL`** | `FILL array,value[,start,count]` | Fill a declared BYTE array or constant subrange. |
| **`COPY`** | `COPY sourceArray,destArray[,ranges...]` | Copy declared numeric arrays with same element type. |
| **`PEEK` / `POKE`** | `PEEK(address)` / `POKE address,value` | Read/write a byte. |
| **`DPEEK` / `DPOKE`** | `DPEEK(address)` / `DPOKE address,value` | Read/write 16 bits. |

**The documented native routine names are `MSET` and `MMOVE`; don't assume `MOVESET` or `MOVEMEM` are supported LoomBASIC statements.** `@MSET` and `@MMOVE` are also accepted.

### Fill memory, no BASIC loop

```basic
DIM SCREENBUF(127) BYTE
MSET ADR(SCREENBUF),SIZEOF(SCREENBUF),0
IF SB_RESULT<>0 THEN PRINT "MSET FAILED ";SB_RESULT

' Or use the declared-array helper:
FILL SCREENBUF,0
```

### Copy one buffer to another

```basic
DIM SOURCE(127) BYTE
DIM DEST(127) BYTE
FILL SOURCE,42
MMOVE ADR(SOURCE),ADR(DEST),SIZEOF(SOURCE)
IF SB_RESULT<>0 THEN PRINT "COPY FAILED ";SB_RESULT

' Or use array-aware syntax:
COPY SOURCE,DEST
```

### Copy overlapping memory safely

```basic
DIM BUFFER(255) BYTE
' Shift the first 100 bytes right by one byte:
MMOVE ADR(BUFFER),ADR(BUFFER)+1,100
```

`MSET` and `MMOVE` report `SB_RESULT=0` on success; `1` indicates a DWORD/address-range problem, and `2` indicates crossing `$FFFF`. Parameters are checked against the 64 KB address space, **not** against every forbidden OS/ROM/I/O address; use only allocated RAM you own. They are deliberately low-level operations—don't copy over live screen/font DMA memory without coordinating with the renderer.

`FILL ARRAY,VALUE,START,COUNT` and `COPY A,B,SOURCESTART,DESTSTART,COUNT` are often safer because the compiler knows the array declarations and element widths. Use `SIZEOF()` to avoid hard-coded lengths.

## 11. Inline assembly and source includes

### One instruction inline

```basic
GRAPHICS 0
ASM lda #$00
ASM sta $D01A
```

### Multiple native instructions

```basic
BYTE VALUE=0

ASM
  ; Example only: read POKEY hardware random register.
  lda $D20A
  sta $D01A  ; update hardware background color
ENDASM
```

An `ASM` single line passes one MADS instruction through at its location. `ASM`…`ENDASM` passes a whole **MADS assembly block**, including labels/directives and semicolon comments. Native code must preserve registers/zero-page state as required by the calling context; avoid unsafely changing interrupt registers or memory reserved by another engine.

### Include LoomBASIC source (`#include`)

**main.lbas**

```basic
#include "globals.lbas"
GRAPHICS 0
@ResetPlayer
PRINT X
END
#include "helpers.lbas"
```

**globals.lbas**

```basic
WORD X=0
```

**helpers.lbas**

```basic
PROC ResetPlayer
  X=160
ENDPROC
```

`#include "file.lbas"` is textual LoomBASIC inclusion; it shares symbols and doesn't add per-call runtime overhead. Relative paths, nested includes, and source tabs with unsaved edits are supported by the documented preprocessor. Include declarations only once to avoid duplicate identifiers.

### Include a MADS assembly module (`INCLUDE`)

```basic
ORIGIN $2000
INCLUDE "my_native_module.asm"
```

`INCLUDE "module.asm"` is **not** the same as `#include "helper.lbas"`: it emits a MADS assembler inclusion. `ORIGIN` adjusts native assembly placement and can affect the final memory map. Avoid `SB_` and `__SB_` names for user symbols; those prefixes are reserved.

### Native arguments and results

For a native `@Name` call, up to 16 evaluated 16-bit arguments use `SB_ARG0`…`SB_ARG15`; documented native returns/status use `SB_RESULT`. This is low-level ABI behavior, not named-parameter `PROC` syntax. Prefer high-level documented commands in normal game code.

## 12. Input, files, strings, and diagnostics

### Strings and file I/O

```basic
STRING NAME(20)="PLAYER"
PRINT UCASE(NAME)
PRINT LEN(NAME)

OPEN #1,8,0,"D:SCORE.TXT"
PRINT #1,"SCORE=";123
CLOSE #1
IF SB_IO_STATUS>=128 THEN PRINT "DISK ERROR";SB_IO_STATUS
```

`OPEN`/`CLOSE`, `GET`/`PUT`, `BGET`/`BPUT`, `INPUT`, `SAVE`/`LOAD` use Atari CIO and, for disk devices, an installed DOS and a suitable writable image. CIO status 1 is success; values ≥128 represent errors. Use `SB_IO_COUNT` for binary transfer byte counts. `SPLIT` breaks a string into tokens; `LEN`, `ASC`, `MID`, `LEFT`, `RIGHT`, `UCASE`, `LCASE`, `INSTR` are provided for common text processing.

### FontBlitter diagnostics

```basic
DIM FBSTATS(7) WORD
FontBlitGetStats ADR(FBSTATS)
PRINT "DIRTY CELLS ";FBSTATS(1)
PRINT "FRAME DELTA ";FBSTATS(3)
PRINT "RENDER ERROR ";FBSTATS(5)
```

The corresponding getter may need the `@` prefix in a build where that alias isn't documented. For memory, read the generated `_usage.txt` to see the linked end and safe allocation ceiling. Reed deliberately blocks Build+Run when the required memory reserve is violated; don't disable the protection to force a game to run.

## 13. The IDE workflow and build settings

- **Code editor:** `.lbas` sources, keyword help/F1, compile/build/debug output, optional external toolchains.
- **Fonts:** 8×8 glyphs in banks, per-bank animation selection, font timing, Tile Editor, palette copy/paste, and Bake to Font.
- **MapMaker:** Graphics 0 tilemaps, collision properties, placements, and larger worlds where supported.
- **FontBlitter and PMG editors:** Artwork frames, frame counts, placement and animation setup. PMG missiles ordinarily share corresponding player colors on standard Atari hardware.
- **Music editor (LoomMusic):** Authored songs; use `StartMusic`/`StopMusic` from source.
- **Setup → Toolchain settings:** Configure MADS, the project build folder, and the emulator for LoomBASIC `.lbas` programs. Expand **Optional external toolchain: FastBasic (.bas)** to configure FastBasic compatibility for `.bas` source files. These settings do not change the native `.lbas` compiler.

### Setup and source-file compatibility

1. Open the Code IDE and choose **Setup → Toolchain settings**.
2. For **LoomBASIC** source (`.lbas`), choose the MADS assembler executable, project build folder, emulator executable, and optional emulator arguments. The build path is `.lbas` → native `.asm` → MADS → `.xex`.
3. To work with **FastBasic** `.bas` source files in the same IDE, expand **Optional external toolchain: FastBasic (.bas)** and set the compiler executable, target, any extra compiler arguments, and optionally an engine ASM override.
4. Choose **Debug** for diagnostic builds or **Release** for normal distributable builds. Confirm that the desired source file is active before Build or Build + Run.

FastBasic support is an **optional toolchain compatibility feature**, not a switch that makes LoomBASIC and FastBasic source syntax interchangeable. Follow the compiler selected for the file being built.

### Automatic asset selection (v6.02.00)

With **Auto-detect assets from LoomBASIC source at Build** enabled in the asset/Skeleton settings, **Build** and **Build + Run** inspect the **active `.lbas` source** each time. Switching from a small test program to a larger game therefore does not require manually regenerating the Skeleton just to update clearly referenced assets.

- The build may select referenced font banks, maps, music, graphics pages, and relevant display features such as DLI.
- A program that uses only standard Graphics 0 text does not need an exported custom font bank. An empty font selection is valid.
- Automatic selection is **build-local**: it should not overwrite the project's saved manual asset choices when switching files.
- When references use variable IDs, inline assembly, or indirect calls, source analysis may not determine the complete dependency list. Keep the relevant assets available via manual selection/fallback and check the actual build log.

For example, this small program can use the compact native text build without selecting custom font artwork:

```basic
GRAPHICS 0
PRINT "hello"
ASM lda #$00
ASM sta $2C6
DO
LOOP
```

Simple one-line assembly with literal operands can use the compact build path in v6.02.00. Assembly blocks, external symbols, and includes may require the full native build path. The generated `_usage.txt` and the build log report what was included; confirm those reports before relying on an asset being omitted.

A `.mill` stores asset/editor state; a standalone `.lbas` does not automatically contain its font/maps/music artwork. Back up projects before substantial asset edits. If Build reports `PMG off`, `Font Blitter off`, or missing songs, review the source calls, asset data, and export settings.

## 14. Recipes and practical tips

### Randomized blimp height without hard-coded unsigned wrap

```basic
INT BLIMP_X=320
WORD BLIMP_Y=40
CONST BLIMP_TOP=20
CONST BLIMP_RANGE=50

PROC StepBlimp
  BLIMP_X=BLIMP_X-1
  IF BLIMP_X<-52
    BLIMP_X=320
    BLIMP_Y=BLIMP_TOP+(RANDOM16() MOD BLIMP_RANGE)
  ENDIF
  MovePMGX 0,BLIMP_X
  MovePMGX 1,BLIMP_X+12
  MovePMGX 2,BLIMP_X+24
  MovePMGX 3,BLIMP_X+36
ENDPROC
```

### Avoid blocking sound-effect loops

Use short POKEY updates from the main loop rather than a long `FOR…NEXT` delay. A one-frame pop followed by `SoundOff 4` can play while music continues on the other voices.

### Compact builds and diagnostics

Reed can generate small native executables when a program uses only simple language features. Common WORD arithmetic, constant-limit `FOR` loops, and certain BYTE-array updates have specialized compilation paths. Include only the assets the program requires, use the generated `_usage.txt` for a memory breakdown, and validate behavior in an emulator or on hardware. More advanced assembly or graphics features may require additional native support code.

---

## 15. Alphabetical and grouped command reference

This section draws on the **v6.01.98 Reed IDE's built-in command/help descriptions**, with v6.02.00 workflow notes above. Signatures are condensed; some commands are feature-conditional, experimental, or older aliases. `@` is shown where the help uses it; refer to §6 before removing the prefix. If a command uses an asset, export/select that asset in the `.mill` first.

### Memory, variables, and data

- **BYTE** — `BYTE X=1,Y=2`. Declare 8-bit variables; comma-separated declarations are allowed.
- **COPY** — `DIM A(15) BYTE`. Copy whole or constant ranges of numeric arrays with the same element type. Partial forms accept shared START,COUNT or SOURCESTART,DESTSTART,COUNT.
- **Data** — `DATA Speeds() BYTE = 1,2,3,4`. Declare an initialized BYTE/WORD/DWORD/FIXED or STRING table.
- **DEC** — `WORD N=10`. Native decrement of a BYTE or WORD scalar, wrapping at its declared integer width.
- **DWORD** — `DWORD SCORE=100000`. Declare 32-bit unsigned storage, or inferred FIXED for an inline decimal initializer.
- **ENUM** — `ENUM 5,FOREST,GRAVEYARD`. Syntax: ENUM [START,]NAME1,NAME2,... ; assigns consecutive integer constants starting at START or 0. Parameters: START is a constant integer 0..65535; names are unique identifiers. Example: ENUM 5,FOREST,GRAVEYARD; BYTE ID=GRAVEYARD. Notes: no Atari RAM, runtime lookup, or name strings; values inline just like CONST. Use BYTE for IDs 0..255, WORD above 255.
- **FILL** — `DIM FLAGS(15) BYTE`. Fill a BYTE array, optionally from constant START for constant COUNT elements. Uses the native MSET kernel.
- **FIXED** — `FIXED X=1.5,Y=0.0`. Declare signed 16.16 fixed-point variables.
- **INC** — `BYTE I=0`. Native increment of a BYTE or WORD scalar, wrapping at its declared integer width.
- **Memory** — `POKE $D01A,$24`. PEEK, DPEEK, POKE, and DPOKE accept either constant or computed 16-bit addresses.
- **MemoryReport** — `@MemoryReport`. Print or write the optional generated ByteLoom runtime memory report.
- **MMOVE** — `MMOVE ADR(SOURCE),ADR(DEST),1024`. Fast raw native 6502 overlap-safe memmove: MMOVE source,destination,count. Also accepts @MMOVE. DWORD expressions accepted with runtime 64K bounds checking. SB_RESULT: 0 OK, 1 DWORD out of range, 2 crosses $FFFF. On overlapping ranges uses backward copy when needed.
- **MSET** — `MSET ADR(BUFFER),1024,0`. Fast raw native 6502 fill: MSET address,count,value. Also accepts @MSET. INTEGER arguments are evaluated as unsigned DWORDs and validated against the 64K address space. Value uses low 8 bits. SB_RESULT: 0 OK, 1 DWORD out of addressable range, 2 crosses $FFFF. Raw writes include ROM/OS/I/O: use only safe RAM.
- **SIZEOF** — `PRINT SIZEOF(State)`. Return total static storage bytes for a declared scalar/array, including capacity/length headers for STRING slots. Suitable for binary I/O.
- **WORD** — `WORD X,Y,I`. Declare 16-bit variables; comma-separated declarations are allowed.

### Language, assembly, and control flow

- **#include LoomBASIC source** — `#include "tables.lbas"`. Compile another LoomBASIC file at this position. Put DATA Rooms in tables.lbas and PROC WaitKey in helpers.lbas. Paths are relative to the including file; nested includes and subfolders work. Symbols are shared. Includes are textual, so include shared declarations only once. Errors identify the original file and line. Open source tabs supply their current text, including unsaved edits. Existing INCLUDE "module.asm" remains…
- **ASM block** — `ASM`. Pass a block of MADS source directly into the generated native assembly.
- **ASM line** — `ASM lda #$00`. Pass one native MADS instruction through at this exact point.
- **DO** — `DO`. Unconditional loop; use appropriate exit or game-control logic.
- **FOR** — `FOR I=0 TO 10`. Integer counted loop.
- **IF** — `IF X>0 THEN PRINT X`. Conditional statement; use ELSE and ENDIF for multiline blocks.
- **INCLUDE** — `INCLUDE "module.asm"`. Assemble a native MADS module with the generated program.
- **Native call** — `@Procedure ARG0,ARG1`. Store up to sixteen 16-bit arguments in SB_ARG0..SB_ARG15, then JSR Procedure. Return a word in SB_RESULT.
- **Origin** — `ORIGIN $2000`. Set the native assembly and RUN entry origin. The generated SB_START label is placed exactly here.
- **PROC** — `PROC DrawThing`. Declare a LoomBASIC procedure.
- **WHILE** — `WHILE X<10`. Condition-controlled loop.

### Text, fonts, HUD, and DLI

- **HudBar** — `HudBar 2,1,75,12`. Four-argument percentage bar: X,Y,PERCENT,WIDTH (default FULL=16, EMPTY=0). For custom glyphs use HudBar X,Y,VALUE,MAX,WIDTH,FULL,EMPTY. Display a proportional bar with WIDTH 1..40, VALUE/MAX and two raw screen codes for filled/empty cells. Each bar character consumes one retained HUD cell. Works in compact SplitFont or full HUD; choose HUD_COMPACT_CELLS capacity accordingly.
- **HudChar** — `HudChar 2,0,33`. Set one HUD cell by Atari SCREEN CODE (0..255, inverse supported). X=0..39, Y=0..23. Staged for the next @FontBlitUpdateAll; no character-actor slots used.
- **HudClear** — `HudClear`. Remove all active HUD cells and restore original map characters in each framebuffer on its next render. Does not affect characters or map data.
- **HudErase** — `HudErase 2,0`. Deactivate a single retained HUD cell and restore its original tilemap background in each hidden framebuffer. Unlike @HudChar X,Y,0, no blank overlay remains. For moving formations; call before @FontBlitUpdateAll.
- **HudEraseGlyphs** — `HudEraseGlyphs 90,99`. Deactivate all retained HUD cells with screen codes in the inclusive FIRST..LAST range in one native pass. Their original tilemap cells are restored in both buffers. Useful for moving or animating character formations.
- **HudInit** — `HudInit`. v4.93: initialize 80 HUD character cells for GRAPHICS 0. Call after @DrawMapIndex and before the first FontBlitter render. Saves the 960-byte clean background for precise restoration.
- **HudNumber** — `HudNumber 9,0,SCORE,5`. Display an unsigned WORD value (0..65535) with zero padding to WIDTH 1..5. Small widths show the rightmost digits. Does not reformat the whole screen.
- **HudNumberPad** — `HudNumberPad 8,0,SCORE,5,1`. Full-HUD-only formatter; compact SplitFont uses HudNumber (zero-padded) instead. MODE: 0 zero-fill, 1 leading spaces (right aligned), 2 left aligned.
- **HudPrint** — `HudPrint 2,0,"LEVEL 1"`. Alias of @HudText: write a literal or STRING to retained HUD cells; same 40-column clipping and Atari screen-code conversion.
- **HudRegion** — `HudRegion 0,0,40,1`. Legacy full-HUD-only rectangle. Not supported by the compact SplitFont HUD; use HudText/HudBar to draw status areas. May use many retained cells.
- **HudText** — `HudText 2,0,"SCORE:"`. Draw literal or STRING text from X,Y, automatically converting ASCII/ATASCII text to Atari screen codes. Clips at the right edge. Staged until @FontBlitUpdateAll.
- **HudTileGrid** — `HudTileGrid X,Y,W,H,ADR(DATA),DX,DY`. General-purpose retained HUD tile batch. DATA is W*H BYTE screen codes, row major. Code 255 means transparent/skip. DX/DY are character-cell spacing; can be 1 for continuous tilemaps. Updates hidden screen through existing HUD; no direct screen writes. Check SB_RESULT (0 success, 2 bounds, 3 full, 5 glyph conflict).
- **HudTileGridStep** — `HudTileGridStep`. Optional with CONST HUD_TILEGRID_DIRECT=1 and CONST HUD_TILEGRID_TIMESLICE=1. Advances one tile-grid row per call, alternating old-region restoration and new drawing; SB_RESULT=0 pending/idle, 1 complete. During a pending job @HudTileGrid returns 6 (busy). This is single-buffer GR.0 and can expose transitional rows; do not use with FontBlitter.
- **LoadFonts** — `@LoadFonts`. Load the default exported Atari font bank.
- **POS@** — `POS@ 2,3`. Position the native GR.0 HUD write cursor at column X=0..39 and row Y=0..23 (zero-based). Constant positions are precomputed; variable positions use a row table. Does not move the Atari OS cursor. Direct text advances from this position.
- **Screen fill** — `GRAPHICS 0`. Fill the current 960-byte GR.0/ANTIC 2 screen directly in native 6502 code. The one-argument form fills the whole screen; use POKE for individual computed addresses.
- **ScreenFill** — `@ScreenFill 127`. Fast native fill of the current 40x24 / 960-byte text-map screen at SAVMSC with one byte value. Intended for GR.0/ANTIC 2 screens; much faster than a LoomBASIC POKE loop.
- **ScreenHide** — `ScreenHide`. Begin a visually concealed map or level transition. Masks the playfield colors without shutting off ANTIC DMA, allowing font and sprite setup to complete while concealed. Use before DrawMap/DrawMapIndex; call ScreenShow only after background and sprites are ready. Same as @ScreenHide.
- **ScreenShow** — `ScreenShow`. Finish a ScreenHide transition: restore the selected map/DLI palette at vertical blank and reveal the composed screen. Works with the prior @ScreenShow syntax. Do not call before map and sprite initialization finishes.
- **SetFont** — `@SetFont 0`. Select a font before FontBlitter initialization; do not change CHBASE during active FontBlitter rendering.
- **Text** — `POS@ 2,2`. Write a literal directly as Atari Graphics 0 screen codes without CIO. Supported characters: printable ASCII. Text is written to the compositor's screen buffers when active. Use POS@ for the desired starting location.
- **TextBar** — `TextBar 4,2,75,6`. Retained percentage bar, X,Y,PERCENT,WIDTH; or X,Y,VALUE,MAX,WIDTH,FULL,EMPTY. Same as HudBar.
- **TextChar** — `TextChar 4,4,12`. Retained one-cell HUD character; same as HudChar.
- **TextClear** — `' @TextClear is planned, not yet implemented`. Not implemented in v5.07.40; use POS@ and @Text with spaces to overwrite a HUD area.
- **TextErase** — `TextErase 4,4`. Erase a retained HUD cell; same as HudErase.
- **TextEraseGlyphs** — `TextEraseGlyphs 90,99`. Remove retained cells in a glyph range; same as HudEraseGlyphs.
- **TextHex** — `WORD VALUE=$00FF`. Output BYTE/WORD in hexadecimal using 2 or 4 digits (e.g. 00FF). Native character writes; no CIO.
- **TextInit** — `TextInit`. Initialize the established HUD renderer; same as HudInit. In SplitFont mode, call after DrawMap.
- **TextMoney** — `WORD CENTS=31500`. Format an unsigned BYTE/WORD amount stored in integer cents with exactly two decimal places, e.g. 31500 displays 315.00. Add the dollar sign using @Text. WORD range limits amounts to $655.35 in this version.
- **TextNum** — `WORD SCORE=415`. Write an unsigned BYTE/WORD decimal number, optionally padded with zeroes to a specified minimum width. Example 415 with width 6 displays 000415. Uses integer formatting, not CIO.
- **TextNumPad** — `TextNumPad 9,0,SCORE,5,1`. Full-HUD padded numeric text; same as HudNumberPad; not supported by compact SplitFont HUD.
- **TextPrint** — `TextPrint 2,0,"LEVEL 1"`. Retained HUD text; same as HudPrint.
- **TextRegion** — `TextRegion 0,0,40,1`. Legacy full-HUD region; same as HudRegion.
- **TextRight** — `WORD SCORE=415`. Right-align an unsigned BYTE/WORD decimal value in the given width, padding with spaces. Example 415 with width 6 displays ' 415'.
- **TextTileGrid** — `TextTileGrid 0,0,4,4,ADR(DATA),1,1`. Batch place retained HUD tiles; same as HudTileGrid.
- **TextTileGridStep** — `TextTileGridStep`. Advance retained HUD grid; same as HudTileGridStep.

### Graphics and vectors

- **DRAWTO** — `PLOT 20,20`. Native-backed bitmap-only Bresenham line from previous PLOT/DRAWTO point, color index 1; first PLOT establishes start position. For text modes use @VectorLine with Begin/End.
- **GRAPHICS** — `GRAPHICS 8+16`. Switch Atari graphics mode. +16 requests full screen. This does not itself create an editor graphics-page asset.
- **Graphics** — `GRAPHICS 0`. Native Atari screen setup plus Mill tilemaps and bitmap Graphics pages. +16 selects a full screen; +32 preserves screen RAM.
- **PLOT** — `GRAPHICS 8+16`. Native-backed bitmap-only plotted pixel (color index 1). Automatically links/initializes Vector drawing for the first constant GRAPHICS mode if @VectorInit is omitted. Use native @VectorPlot for custom ink or text-mode composition.
- **SETCOLOR** — `SETCOLOR 710,$2E  or  SETCOLOR 710,255,0,0`. Set an exact Atari color shadow byte 704–712, or approximate literal RGB into one byte. CODE IDE Palette shows 128 Atari NTSC swatches and inserts the exact value. In GR.0, ink/background share hue; independent true red text on black is not possible with these registers alone.
- **VBox** — `VBox X1,Y1,X2,Y2,C`. Native @VectorRect outline alias. Requires @VectorInit mode once, except PLOT/DRAWTO auto-initialize for bitmap mode.
- **VBoxF** — `VBoxF X1,Y1,X2,Y2,C`. Native @VectorFillRect filled alias. Requires @VectorInit mode once, except PLOT/DRAWTO auto-initialize for bitmap mode.
- **VCircle** — `VCircle X,Y,R,C`. Native @VectorCircle outline alias. Requires @VectorInit mode once, except PLOT/DRAWTO auto-initialize for bitmap mode.
- **VCircleF** — `VCircleF X,Y,R,C`. Native @VectorFillCircle filled alias. Requires @VectorInit mode once, except PLOT/DRAWTO auto-initialize for bitmap mode.
- **VectorAnim64** — `@VectorAnim64 FRAME,LENGTH`. Uses custom Anim64 frames saved in the current .mill project when available (64x64 fixed at 128,64; use LENGTH=100 for custom artwork). Rotate 360° in Anim64 creates 16/32/64/90 frames; loop FRAME to the selected count; otherwise GR.8 stress benchmark: 90 precomputed ray frames within a fixed 64x64 box centered on (160,96), FRAME 0..89, LENGTH 0..100%. Sparse byte-mask frames, no runtime trigonometry or Bresenham. Requires…
- **VectorAnim64Background** — `@VectorAnim64Background FRAME,LENGTH,X,Y`. v4.01 EXPERIMENTAL single persistent Anim64 object in GR.8, drawn before BlitDraw inside the normal compositor frame. Saves 9x64=576 bytes of original background, so unchanged animation frames do not redraw or compete with the sprite 240-byte dirty list. Movable X/Y with clipping. Only one large animation object. Changes still use a synchronous rectangle compare/copy, so an occasional transition pause is possible. Do not mi…
- **VectorAnim64Cached** — `@VectorAnim64Cached FRAME,LENGTH[,X,Y]`. GR.8 cached 64x64 animation. Optional X,Y places the upper-left artwork pixel; omitted coordinates default to (128,64). Movable path uses packed GR.8 writes with clipping (v3.98), reducing pixel-call overhead. Transitions still use synchronous layer replacement and can pause a blitter. Inside BlitFrameBegin/End, call BEFORE BlitDraw; unchanged frame and length skip all animation drawing. Version-stamped layer hash in v3.92…
- **VectorAnim64Direct** — `@VectorAnim64Direct FRAME,LENGTH,X,Y`. GR.8 packed 64x64 artwork, movable X/Y and edge clipping. Draw EVERY loop between @BlitFrameBegin and @BlitFrameEnd; the normal compositor restores the old frame. Unlike Cached, a new animation frame does not require a persistent-layer union, so dense flame frames that returned status 2 can display. It does redraw the artwork every iteration, so expect a lower but steadier update rate. Uses one shared 240-byte journal with…
- **VectorArc** — `@VectorArc X,Y,RX,RY,START,END,COLOR`. Elliptical arc from START to END in degrees 0..359. If END is less than START, the sweep wraps through 0.
- **VectorBegin** — `@VectorBegin`. Begin one text drawing frame: wait for the previous VBI handoff, restore old dirty cells in the hidden buffer, and share its glyph pool with FontBlitUpdateAll. Bitmap drawing writes directly; Begin/End are optional there.
- **VectorCircle** — `@VectorCircle X,Y,RADIUS,COLOR`. Integer midpoint circle outline with eight-way symmetry; radius 0..1023. Clips on all sides. Stretched hardware pixels can make a logical circle appear oval.
- **VectorEllipse** — `@VectorEllipse X,Y,RX,RY,COLOR`. Ellipse outline centered on X/Y. RX and RY are integer radii. The native renderer samples the perimeter in small degree steps and joins those points with Bresenham lines.
- **VectorEnd** — `@VectorEnd`. In experimental GR.0 FontAnim64+Vector scenes, draw vector shapes first, then @FontAnim64Draw* BEFORE this call; keep their screen areas separate and glyph sharing in Mode 0. Publish a completed text frame at the next VBI. If the shared glyph pool overflowed, discard the incomplete frame and retain the visible frame. SB_RESULT: 0 success, 1 overflow, 2 bad argument/order, 3 incompatible screen.
- **VectorFillArc** — `@VectorFillArc X,Y,RX,RY,START,END,COLOR`. Filled elliptical sector from START to END in degrees 0..359.
- **VectorFillCircle** — `@VectorFillCircle X,Y,RADIUS,COLOR`. Filled midpoint circle using clipped horizontal spans. In text modes, shapes consume one dynamic glyph per unique touched cell; overflow discards the unfinished frame.
- **VectorFillEllipse** — `@VectorFillEllipse X,Y,RX,RY,COLOR`. Filled ellipse using the sampled perimeter plus center-to-edge lines.
- **VectorFillRect** — `@VectorFillRect X1,Y1,X2,Y2,COLOR`. Native filled rectangle using full-byte horizontal spans, inclusive endpoints.
- **VectorHLine** — `@VectorHLine X,Y,LENGTH,COLOR`. Horizontal span to the right. LENGTH is 0..2047; zero draws nothing. Clipped bitmap spans mask the ends and fill whole bytes in the middle.
- **VectorInit** — `@VectorInit 8`. Initialize native drawing after GRAPHICS or DrawMap. One constant base mode 0..15 is linked per build. All modes except 0 require +16 full screen; a screen rebuild requires reinitialization.
- **VectorLayerClear** — `@VectorLayerClear`. GR.8 persistent vector layer: call INSIDE BlitFrameBegin only when the line changes. Restores old layer pixels to the shadow framebuffer before drawing the replacement vector.
- **VectorLayerCommit** — `@VectorLayerCommit`. After VectorLayerClear and drawing the new persistent vectors, save their packed pixels as the background for subsequent moving-sprite frames. Call BEFORE BlitDraw/BlitUpdateAll. GR.8 only, with BlitFrameBegin/End.
- **VectorLayerEditor** — `Graphics → Vector Layer → Export LoomBASIC`. Editable vector overlay: hover highlights lines and vertices. Drag existing geometry with LMB; Shift-click empty space extends the selected line, Shift-click another vertex connects to it, and Shift+MMB inserts a junction on an existing line and connects to it. Ordinary MMB inserts a midpoint, RMB deletes, and Shift-drag on empty canvas box-selects multiple elements for group movement. Vector editor displays a visible Graph…
- **VectorLayerQueueLine** — `@VectorLayerQueueLine 173,96,EX,EY,1`. Stage a GR.8 line asynchronously; ensure its endpoints are on-screen and its pixel length does not exceed 240. After queuing, call VectorLayerTick each frame inside the compositor.
- **VectorLayerTick** — `@VectorLayerTick`. Stage eight points on each tick. On completion, swaps the persistent layer inside the current compositor frame. Old vector remains visible until then. May cause a short pause during the final swap.
- **VectorLine** — `@VectorLine X1,Y1,X2,Y2,COLOR`. Integer Bresenham line, including both endpoints, clipped on all sides. On-screen bitmap lines update their pointer incrementally. Horizontal lines use the byte-span filler.
- **VectorPackedRay** — `@VectorPackedRay FRAME,LENGTH`. GR.8 packed-ray benchmark: FRAME 0..15 and LENGTH 0..100 percent. Byte-grouped length is approximate (up to seven pixels extra on horizontal sections). Requires BlitFrameBegin/End. Precomputed screen byte masks and dirty flags, no runtime Bresenham. Ray is still redrawn every frame; cached-background optimization remains future work.
- **VectorPlot** — `@VectorPlot X,Y,COLOR`. Set one logical pixel, clipped to the screen. Color 0 erases. Coordinates are signed 16-bit integers in -1024..1023; extract a FIXED integer word with DPEEK(ADR(F)+2). Text drawing requires Begin/End.
- **VectorRayToEdge** — `@VectorRayToEdge X,Y,ANGLE,COLOR`. Draw a bitmap vector ray from X/Y to the screen edge.
- **VectorRect** — `@VectorRect X1,Y1,X2,Y2,COLOR`. Native outline rectangle, inclusive endpoints; coordinates can be reversed; draws clipped horizontal and vertical spans.
- **VectorRestoreUnder** — `@VectorRestoreUnder X,Y,W,H,ADR(BUFFER)`. Bitmap-only: restore original packed screen bytes captured by VectorSaveUnder. Restore BEFORE recapturing or drawing at the next position. The rectangle must be fully on screen.
- **VectorSaveUnder** — `@VectorSaveUnder X,Y,W,H,ADR(BUFFER)`. Bitmap-only: copy all packed bytes touched by the rectangle into caller-owned BYTE buffer. Rectangle must be fully on screen. Buffer must hold H*(floor((X+W-1)/pixelsPerByte)-floor(X/pixelsPerByte)+1) bytes. GR.8 has 8 pixels/byte. Restore using identical coordinates and dimensions.
- **VectorTriangle** — `@VectorTriangle X1,Y1,X2,Y2,X3,Y3,COLOR`. Native outline triangle; shares the Bresenham line engine.
- **VectorVLine** — `@VectorVLine X,Y,LENGTH,COLOR`. Vertical span downward. LENGTH is 0..2047; zero draws nothing. Bitmap spans reuse one pixel mask and advance the screen pointer by row stride. Drawing uses the selected mode's logical coordinates.
- **VectorWaitVBlank** — `@VectorWaitVBlank`. Wait for the next operating-system frame tick. Helps stabilize updates, but does not provide true double-buffering or guarantee no tearing.
- **VEllipse** — `VEllipse X,Y,RX,RY,C`. Native @VectorEllipse outline alias. Requires @VectorInit mode once, except PLOT/DRAWTO auto-initialize for bitmap mode.
- **VEllipseF** — `VEllipseF X,Y,RX,RY,C`. Native @VectorFillEllipse filled alias. Requires @VectorInit mode once, except PLOT/DRAWTO auto-initialize for bitmap mode.
- **VHLine** — `VHLine X,Y,L,C`. Native @VectorHLine alias. Requires @VectorInit mode once, except PLOT/DRAWTO auto-initialize for bitmap mode.
- **VLine** — `VLine X1,Y1,X2,Y2,C`. Native @VectorLine alias. Requires @VectorInit mode once, except PLOT/DRAWTO auto-initialize for bitmap mode.
- **VPlot** — `VPlot X,Y,C`. Native @VectorPlot alias. Requires @VectorInit mode once, except PLOT/DRAWTO auto-initialize for bitmap mode.
- **VTriangle** — `VTriangle X1,Y1,X2,Y2,X3,Y3,C`. Native @VectorTriangle alias. Requires @VectorInit mode once, except PLOT/DRAWTO auto-initialize for bitmap mode.
- **VVLine** — `VVLine X,Y,L,C`. Native @VectorVLine alias. Requires @VectorInit mode once, except PLOT/DRAWTO auto-initialize for bitmap mode.

### Maps and collision

- **DrawMap** — `@DrawMap`. Draw the default exported tilemap and select its attached DLI scene.
- **DrawMapIndex** — `@DrawMapIndex 0`. Draw a specific exported tilemap, selecting its attached DLI scene.
- **MapDataAddress** — `@MapDataAddress 0`. Return the selected tilemap data address in SB_RESULT.
- **MapGet** — `GetMap=MapGet(15,14)`. Expression returning the current MapMaker backing tile's BYTE value (0..255). Invalid X/Y or missing map returns 65535 for WORD targets; a BYTE target truncates that to 255. Uses the same writable backing data as MapSet; no redraw required. Map index follows the most recently DrawMap/DrawMapIndex-selected map.
- **MapRefresh** — `MapRefresh 15,14`. Repaint one Graphics 0 map tile using current backing data, without DrawMap or resetting the screen. Coordinates 0..39,0..23. SB_RESULT=0 refreshed, 1 invalid coordinate/map/mode, 2 deferred when a sprite owns the cell. Checks both FontBlitter screen buffers; retry a deferred refresh after sprite moves. Does not update collision attributes.
- **MapReset** — `MapReset`. Restore every included MapMaker map to its original exported tiles, regardless of how many MapSet edits occurred. Call DrawMap to repaint the selected map. Linked only when referenced; uses an immutable compressed backup, a shared native decoder, and no edit journal. Requires additional resident RAM, checked by the protected-memory build guard.
- **MapSet** — `MapSet 15,14,127`. Change the active 40x24 MapMaker backing tile, retained across DrawMap. SB_RESULT=0 success, 1 invalid coordinates/map, no journal capacity limit. Does not repaint automatically or modify independent 2-bit collision flags; use MapRefresh X,Y for a single visible tile.
- **TileCollisionAt** — `@TileCollisionAt X,Y`. Query packed per-cell overlay of the current 40x24 map at pixel X,Y (0..319,0..191). SB_RESULT: 0 empty, 1 solid, 2 danger, 3 landing. Out of bounds = solid. No glyph/font dependence.

### Scrolling worlds and maps

- **AnticWorldActorDraw** — `@AnticWorldActorDraw GLYPH`. Heddle phase 3 experimental: replace the previously drawn 8x8 actor in the active scrolling world cache, drawing the new position before restoring the old. Call after @AnticWorldWait, no manual Erase needed between frames. SB_RESULT: 0 drawn, 1 not ready, 4 outside view/cache.
- **AnticWorldActorErase** — `@AnticWorldActorErase`. Restore the cached tile that was overwritten by @AnticWorldActorDraw; call BEFORE moving the actor or moving the camera (especially across chunk boundaries). SB_RESULT=0 even if there is nothing to erase.
- **AnticWorldActorGetX** — `@AnticWorldActorGetX`. Return stored logical actor world pixel X via SB_RESULT.
- **AnticWorldActorGetY** — `@AnticWorldActorGetY`. Return stored logical actor world pixel Y via SB_RESULT.
- **AnticWorldActorScreenX** — `@AnticWorldActorScreenX`. Project stored actor world X onto camera: SB_RESULT=0..319 or 65535 offscreen. Call @AnticWorldWait first.
- **AnticWorldActorScreenY** — `@AnticWorldActorScreenY`. Project stored actor world Y onto camera: SB_RESULT=0..191 or 65535 offscreen. Call @AnticWorldWait first.
- **AnticWorldActorSet** — `@AnticWorldActorSet PIXEL_X,PIXEL_Y`. Heddle phase 1: place one logical actor at world pixel coordinates 0..1023. No drawing yet. SB_RESULT 0 OK, 1 world not initialized, 2 out of range.
- **AnticWorldActorSolid** — `@AnticWorldActorSolid`. Read TILE_SOLID under the actor's top-left world cell, SB_RESULT 0/1. Actor rendering is not yet implemented.
- **AnticWorldActorTry** — `@AnticWorldActorTry PIXEL_X,PIXEL_Y`. Attempt to move one logical world actor. Checks TILE_SOLID at destination (top-left 8x8 cell); SB_RESULT 0 moved, 1 not ready, 2 out of world, 3 blocked. No drawing yet.
- **AnticWorldClock** — `@AnticWorldClock`. 16-bit VBlank timer in SB_RESULT.
- **AnticWorldFlagsAt** — `@AnticWorldFlagsAt COL,ROW`. Read MapMaker TILE_* property flags at global tile coordinate; out-of-world returns TILE_SOLID.
- **AnticWorldFogUpdate** — `@AnticWorldFogUpdate PX,PY,RADIUS`. Experimental 128x128 world fog: replaces the active 64x48 cache with LOS-visible tiles, radius 1..7; call after AnticWorldWait, before NPCsDraw. Walls are visible, tiles behind them are hidden. Only on player tile moves. Returns 0 on success, 65535 on invalid/busy. Do not use with Reed/foreground sprite compositors until tested.
- **AnticWorldFollow** — `@AnticWorldFollow X,Y`. Follow world pixel coordinates (up to 512x384), center/clamp; rounds X to even and Y to 8px.
- **AnticWorldFollowPixel** — `@AnticWorldFollowPixel X,Y`. EXPERIMENTAL 16-bit actor follow with 1-scanline Y movement; centered, clamped to 64×48 world.
- **AnticWorldFollowWorldPixel** — `@AnticWorldFollowWorldPixel X,Y`. Track a global 16-bit world actor across 128x128 tiles; viewport centered/clamped and cache updated.
- **AnticWorldGetWorldX** — `@AnticWorldGetWorldX`. Return last requested global camera X in SB_RESULT (call WorldWait first for committed position).
- **AnticWorldGetWorldY** — `@AnticWorldGetWorldY`. Return last requested global camera Y in SB_RESULT (call WorldWait first for committed position).
- **AnticWorldGetX** — `@AnticWorldGetX`. Read last committed camera X in SB_RESULT.
- **AnticWorldGetY** — `@AnticWorldGetY`. Read last committed camera Y in SB_RESULT.
- **AnticWorldInit** — `@AnticWorldInit`. 128x128 world with 64x48 working cache (40x24 GR.0 screen); rendering remains background-only. Horizontal HSCROL 2-pixel, vertical 8-scanline coarse. 3,456 bytes of resident world buffer; do not link FontBlitter or other scrollers.
- **AnticWorldLoad4** — `@AnticWorldLoad4 TL,TR,BL,BR`. Load four exported 40x24 MapMaker pages: top-left full 40 columns, top-right first 24, bottom-left full 40, bottom-right first 24.
- **AnticWorldLoadWorld** — `@AnticWorldLoadWorld`. Load a 128x128 MapMaker world into the chunk-source system; a 64x48 region is cached for drawing. Use instead of Load4.
- **AnticWorldLOS** — `@AnticWorldLOS X0,Y0,X1,Y1`. Native Bresenham LOS on the packed 128x128 world map. Coordinates are tiles 0..127. Returns 1 clear, 0 if a solid tile blocks (including target), 65535 if invalid or world not loaded. Link only when called; requires @AnticWorldInit and @AnticWorldLoadWorld.
- **AnticWorldMove** — `@AnticWorldMove X,Y`. Coarse vertical camera: X even 0..192, Y multiples of 8; backward-compatible.
- **AnticWorldMovePixel** — `@AnticWorldMovePixel X,Y`. EXPERIMENTAL: smooth vertical camera by 1 scanline (Y 0..192); X remains ANTIC 2-pixel resolution. A 25th guard row and VSCROL are used; test in Altirra.
- **AnticWorldMoveWorldPixel** — `@AnticWorldMoveWorldPixel X,Y`. 128x128 global 16-bit pixel camera: X 0..704 even, Y 0..832 any scanline. Automatically refills 64x48 cache.
- **AnticWorldNPCCreate** — `@AnticWorldNPCCreate ID,X,Y,GLYPH`. Heddle NPC16 experimental: create NPC slot 0..15, world pixel X/Y 0..1023, 8x8 glyph. Returns 0 OK, 1 not ready, 2 invalid/occupied drawn slot.
- **AnticWorldNPCGetX** — `@AnticWorldNPCGetX ID`. Read NPC world X coordinate via SB_RESULT; 65535 when invalid.
- **AnticWorldNPCGetY** — `@AnticWorldNPCGetY ID`. Read NPC world Y coordinate via SB_RESULT; 65535 when invalid.
- **AnticWorldNPCsDraw** — `@AnticWorldNPCsDraw`. Redraw up to 16 active character NPCs in 128x128 world after @AnticWorldWait. No second VBI. Only slots through the highest created slot are scanned. Visible count in internal SB_AW_NPC_COUNT. Keep positions separated; actor overlaps are not yet handled.
- **AnticWorldNPCsErase** — `@AnticWorldNPCsErase`. Restore saved background cells for all active NPCs before world shutdown.
- **AnticWorldNPCSet** — `@AnticWorldNPCSet ID,X,Y`. Move an existing NPC independently to world pixel X,Y (0..1023); no collision check yet. Returns 0 OK, 1 missing/unready, 2 invalid.
- **AnticWorldNPCTry** — `@AnticWorldNPCTry ID,X,Y,FLAGS`. Move a tile-sized NPC with collision checks. FLAGS=1 blocks solid world tiles, 2 blocks NPC-to-NPC shared cells, 3 does both; 0 bypasses. SB_RESULT: 0 moved, 1 unready/unknown ID, 2 bounds, 3 solid, 4 occupied NPC cell. Position is in world pixels. Call @AnticWorldNPCsDraw once after @AnticWorldWait.
- **AnticWorldPeek** — `@AnticWorldPeek COL,ROW`. Get 64x48 world tile byte at 0..63,0..47 into SB_RESULT.
- **AnticWorldPut** — `@AnticWorldPut COL,ROW,CODE`. Change a live 64x48 world tile in resident backing buffer.
- **AnticWorldReedArt** — `@AnticWorldReedArt OBJECT,FRAME`. Reed phase 3: select one 8x8 FontBlitter object/frame for the current slot-0 renderer. Return 0 success, 2 bad asset.
- **AnticWorldReedArt16Slot** — `@AnticWorldReedArt16Slot SLOT,OBJECT,FRAME`. Select 16x16 monochrome FontBlitter editor artwork (object 0..7, frame 0..7) for Reed drawing slot 0..3. Requires a 16x16 FontBlitter object. Use ReedSet SLOT,X,Y,16,16 at 8-pixel world-aligned coordinates, then ReedDraw. Returns 0 OK or 2 bad asset. FontBlitInit is NOT needed.
- **AnticWorldReedArtSlot** — `@AnticWorldReedArtSlot SLOT,OBJECT,FRAME`. Reed v5.07.55b: assign 8x8 artwork to any of four independently rendered slots. Use ReedSet and ReedDraw for each slot. Experimental static-camera compositor only: keep sprites separated by 16+ pixels; no shared cell footprints, no scrolling four-sprite transaction yet.
- **AnticWorldReedBatchBegin** — `@AnticWorldReedBatchBegin`. Start a four-slot static-camera batch. Set all sprite positions first, then draw each slot once, then @AnticWorldReedBatchEnd. Only supported with a stationary camera; no overlapping sprite footprints.
- **AnticWorldReedBatchEnd** — `@AnticWorldReedBatchEnd`. Publish the four staged Reed sprites in one VBI. All slots 0..3 must be staged with ReedDraw, then returns after publication. Experimental, stationary-camera only.
- **AnticWorldReedCameraStage** — `@AnticWorldReedCameraStage CAMERA_X,CAMERA_Y`. Stage C7 experimental 4-sprite camera transaction: call ReedBatchBegin, then CameraStage, then ReedSet/Draw for each of slots 0..3, then ReedBatchEnd. 8x8 FontBlitter art, nonoverlapping sprite footprints, 30Hz trial. One VBI publishes the camera and all four sprite cells. No intermediate WorldWait. Returns 0 or 7 busy. Do not mix with FontBlitUpdateAll.
- **AnticWorldReedCells** — `@AnticWorldReedCells SLOT`. For an 8x8 Reed object, return number of 8x8 screen cells potentially touched: 1, 2, or 4. Returns 65535 if its top-left is offscreen or the object is not 8x8. This is a footprint diagnostic; it does NOT draw a sprite.
- **AnticWorldReedDraw** — `@AnticWorldReedDraw SLOT`. Experimental v5.07.55b: draw four 8x8 sprites with subpixel positions, or four 16x16 sprites aligned to 8-pixel boundaries (v5.07.55d trial). Assign ArtSlot and ReedSet first. Slots 0..3 reserve glyph codes 96..127; do not use these in world map or NPCs. Overlapping sprite character footprints are rejected. 16x16 defaults to embedded trial patterns; use ReedArt16Slot to select FontBlitter artwork. ArtSlot applies only to 8x…
- **AnticWorldReedErase** — `@AnticWorldReedErase`. Restore up to four saved background tiles from the Reed 2B experimental 8x8 test sprite. Call before world shutdown. No competing VBI.
- **AnticWorldReedFrame** — `@AnticWorldReedFrame CAMERA_X,CAMERA_Y,SPRITE_X,SPRITE_Y`. Experimental camera/Reed transaction, including a one-VBI cross-cache handoff. Requires prior @AnticWorldReedSet 0,X,Y,8,8, @AnticWorldReedArt 0,0, @AnticWorldReedDraw 0. Do not insert @AnticWorldWait between frames. One Reed sprite only.
- **AnticWorldReedGetX** — `@AnticWorldReedGetX SLOT`. Read the sprite rectangle's world X as SB_RESULT; 65535 if slot not initialized.
- **AnticWorldReedGetY** — `@AnticWorldReedGetY SLOT`. Read the sprite rectangle's world Y as SB_RESULT; 65535 if slot not initialized.
- **AnticWorldReedPixelBatchBegin** — `@AnticWorldReedPixelBatchBegin`. Begin staging four Pixel16 sprites, then call PixelDraw 0..3 once and PixelBatchEnd. Stationary camera, non-overlapping footprints.
- **AnticWorldReedPixelBatchEnd** — `@AnticWorldReedPixelBatchEnd`. Commit four staged Pixel16 sprites in one VBI. Returns 0 or 2 missing sprite, 7 busy.
- **AnticWorldReedPixelDraw** — `@AnticWorldReedPixelDraw 0`. v5.07.55d3 experimental four-slot 16x16 pixel compositor, slots 0..3; nonoverlapping 3x3 footprints only. Uses ReedSet 0,X,Y,16,16 and ReedArt16Slot 0,OBJECT,FRAME. Position may advance one pixel. Needs a stationary camera; selects unused map glyphs automatically. Do NOT combine with ReedDraw or ReedBatch in the same program. Returns 0 OK, 2 bad args, 4 offscreen, 7 busy.
- **AnticWorldReedPixelGroupDraw** — `@AnticWorldReedPixelGroupDraw S0,S1,S2,S3`. d10e bounded neighboring-cell compositor: 4 mixed 8x8/16x16 artwork objects, each starting 0..8 pixels to the right/below the primary cell origin. Combined 3x3 glyph footprint, ERR 9 for out-of-bounds. Not yet unrestricted overlap. Stationary camera.
- **AnticWorldReedPixelPairDraw** — `@AnticWorldReedPixelPairDraw PRIMARY,SECONDARY`. d10b experimental shared 3x3 glyph pair: combines two configured 16x16 sprites into one sprite footprint, transparent black pixels OR composited. BOTH must occupy the same 8x8 world-cell origin, returning ERR 9 otherwise. Secondary must not be separately rendered. Normal PixelDraw still rejects overlap with ERR 8. Stationary camera only.
- **AnticWorldReedPixelRegionCells** — `@AnticWorldReedPixelRegionCells`. d10f preflight: returns 16-bit area in 8x8 font cells of the bounding rectangle around active Reed slots 0..3. It does not allocate, compose, or draw these cells. Zero means no active sprites.
- **AnticWorldReedPixelSharedCells** — `@AnticWorldReedPixelSharedCells SLOT_A,SLOT_B`. d10a overlap preflight: returns 0..9 shared 3x3 Reed Pixel16 character cells in SB_RESULT; 2 for bad/unconfigured slots, 1 if world not ready. Does not render overlapping artwork. Existing ERR 8 protection remains active.
- **AnticWorldReedPixelTwoPairsDraw** — `@AnticWorldReedPixelTwoPairsDraw`. d10g bounded two-island renderer: compose 0+1 and 2+3 as two independently positioned 3x3 glyph regions; both pairs must share cell origins internally and their 3x3 regions must not overlap. Two VBI commits. ERR 9 on unsupported geometry.
- **AnticWorldReedScreenX** — `@AnticWorldReedScreenX SLOT`. Project sprite's world top-left X to camera-relative X (0..319); returns 65535 if top-left outside visible X. Does not clip partial object pixels.
- **AnticWorldReedScreenY** — `@AnticWorldReedScreenY SLOT`. Project sprite's world top-left Y to camera-relative Y (0..191); returns 65535 if top-left outside visible Y. Does not clip partial object pixels.
- **AnticWorldReedSet** — `@AnticWorldReedSet SLOT,X,Y,WIDTH,HEIGHT`. Reed Phase 1: store a sprite's global pixel rectangle (16 geometry slots, 0..15; 1..64px width and height; drawing remains slots 0..3). Returns 0 valid, 1 world not ready, 2 invalid ID or geometry. POSITION ONLY; no drawing yet.
- **AnticWorldReedSubX** — `@AnticWorldReedSubX SLOT`. Pixel offset inside the current 8-pixel screen cell (0..7) for a Reed object; returns 65535 if its left edge is outside the viewport.
- **AnticWorldReedSubY** — `@AnticWorldReedSubY SLOT`. Pixel offset inside the current 8-pixel screen cell (0..7) for a Reed object; returns 65535 if its top edge is outside the viewport.
- **AnticWorldReedVisible** — `@AnticWorldReedVisible SLOT`. Test whether an object's pixel rectangle overlaps the 320x192 world viewport (including partial overlap). SB_RESULT=1 visible, 0 offscreen, 65535 for invalid slot. Call after @AnticWorldWait. No drawing yet.
- **AnticWorldRefillStats** — `@AnticWorldRefillStats INDEX`. ANTIC World 128x128 refill diagnostics after @AnticWorldLoadWorld. INDEX: 0 emergency refills, 1 synchronous rows total, 2 maximum synchronous rows, 3 worst refill VBI, 4 cache activations, 5 prefetched rows, 6 cache preparations, 7 boundary-wait ticks, 8 waits crossing a VBI, 9 activations crossing a VBI, 10 max boundary-wait ticks, 11 max activation ticks, 12 max prepare raster units, 13 max prefetch raster units, 14 max…
- **AnticWorldScreenX** — `@AnticWorldScreenX WORLD_X`. Project a 16-bit world pixel X into the current camera. SB_RESULT=0..319 when visible, 65535 otherwise. Call @AnticWorldWait before projecting.
- **AnticWorldScreenY** — `@AnticWorldScreenY WORLD_Y`. Project a 16-bit world pixel Y into the current camera. SB_RESULT=0..191 when visible, 65535 otherwise. Call @AnticWorldWait before projecting.
- **AnticWorldShutdown** — `@AnticWorldShutdown`. Stop Reed world VBI, restore OS font/display list. Call before GRAPHICS 0 for readable text. Safe to call again.
- **AnticWorldSolidAt** — `@AnticWorldSolidAt COL,ROW`. SB_RESULT=1 if tile is TILE_SOLID or outside 128x128 world, else 0.
- **AnticWorldTileAt** — `@AnticWorldTileAt COL,ROW`. Read raw map tile at global tile coordinate 0..127,0..127. SB_RESULT=tile code, or 65535 if outside world.
- **AnticWorldWait** — `@AnticWorldWait`. Wait for requested camera update to commit at VBlank.
- **WorldFill** — `WorldFill 2,2,12,8,114`. Fill a rectangle in global world tile coordinates; width/height are counts. Requires glyph registered in active 16-entry palette. SB_RESULT=0 success, 1 missing glyph, 2 invalid rectangle. Call WorldRefresh afterward.
- **WorldGet** — `TILE=WorldGet(10,10)`. Read the current world tile at global X,Y into a WORD, using existing AnticWorldTileAt native helper. Out-of-bounds returns 65535.
- **WorldGlyphAdd** — `WorldGlyphAdd 114`. Register a glyph 0..127 in the next unused compact world palette slot (maximum 16). Existing glyph succeeds without using a slot. Requires @AnticWorldLoadWorld; use WorldRefresh after WorldSet. SB_RESULT=0 success, 1 full/invalid. Does not change existing tiles.
- **WorldGlyphCount** — `WorldGlyphCount`. Get current compact-world palette entry count in SB_RESULT (0..16). No map change.
- **WorldGlyphFree** — `WorldGlyphFree`. Get remaining compact-world palette slots in SB_RESULT (0..16). No map change.
- **WorldGlyphRemove** — `WorldGlyphRemove 114`. Remove an unused, runtime-added LAST palette slot. Scans the full 8192-byte compact map. SB_RESULT=0 removed, 1 invalid/not registered, 2 referenced by tiles, 3 original slot or non-last slot. Preserves all existing map indices.
- **WorldGlyphReplace** — `WorldGlyphReplace 7,115`. Change palette SLOT (0 to current count-1) to GLYPH 0..127. Every world tile using this slot changes appearance globally after WorldRefresh. Duplicate glyphs rejected. SB_RESULT=0 success, 1 invalid/duplicate, 2 invalid slot. WorldReset restores palette if used.
- **WorldGlyphValid** — `WorldGlyphValid 114`. SB_RESULT=0 if glyph is registered in the 16-entry world palette; 1 if unavailable/invalid. Query only, not a locked-glyph test.
- **WorldRefresh** — `WorldRefresh 50,70`. With X,Y, refresh one tile in the active scrolling-world cache, using world coordinates (0..127). With no arguments, WorldRefresh rebuilds the current cache. Do not run a full cache rebuild every frame. Avoid updating while world cache transfers or sprite ownership are active.
- **WorldReset** — `WorldReset`. Restore all 8192 bytes of the original packed 128x128 AnticWorld, regardless of prior WorldSet edits. Call WorldRefresh to rebuild the viewport. Busy/not-ready status is preserved. Uses an immutable compressed source and shared decoder; RAM guard remains mandatory.
- **WorldSet** — `WorldSet 50,70,0`. Change one tile in the resident packed 128x128 AnticWorld source at global world tile coordinates. TILE must be a glyph already present in its compact palette. Requires AnticWorldLoadWorld. SB_RESULT=0 success, 1 unavailable glyph, 2 invalid coordinates, no journal capacity limit. Does not itself repaint or change independent collision attributes.

### FontBlitter, sprites, and animation

- **BlitAutoTick** — `@BlitAutoTick ADR(BX),ADR(BY),ADR(BF),ADR(BM),ADR(BA),COUNT,FRAMECOUNT`. Advance Fast Batch positions and animation in ASM. BM supplies fixed speeds/directions; BA supplies the fixed animation delay/counter.
- **BlitDLIClearRow** — `@BlitDLIClearRow ROW`. Clear the DLI bit for a visible row in both alternating Fast Batch display lists.
- **BlitDLISetRow** — `@BlitDLISetRow ROW`. Set the DLI bit for a visible row in both alternating Fast Batch display lists.
- **BlitDraw** — `@BlitDraw 0,0,100,80`. Draw a single authored bitmap object/frame at X,Y; pixel 0 is transparent. Previous frames must be erased by restoring your saved background.
- **BlitFrameBegin** — `@BlitFrameBegin`. GR.8 experimental two-phase compositor. First call copies the permanent visible bitmap into a 7,680-byte shadow screen; later calls restore previous changes only in the shadow screen. Requires @BlitInit; do not change GRAPHICS mode during animation.
- **BlitFrameEnd** — `@BlitFrameEnd`. Commit only changed shadow-screen bytes to the visible GR.8 display; no visible erase pass. SB_RESULT=0 success; 1 dirty-byte capacity exceeded (240). Requires 7,680 extra Atari bytes, plus dirty lists.
- **BlitHide** — `@BlitHide OBJ`. Restore the legacy blitter slot matching OBJ and hide it.
- **BlitHideAll** — `@BlitHideAll`. Hide all active software blitters in reverse draw order.
- **BlitHideInstance** — `@BlitHideInstance INST`. Restore the saved background for one runtime blitter instance and hide it.
- **BlitInit** — `@BlitInit`. Initialize native bitmap blitter and shared vector pixel writer after GRAPHICS or @DrawGraphicsPage.
- **BlitInstance** — `@BlitInstance INST,OBJ,X,Y,FRAME`. Draw one artwork object in an independent runtime instance slot. 16 simultaneous slots are available.
- **BlitInstanceDir8** — `@BlitInstanceDir8 INST,OBJ,X,Y,ANGLE`. Draw one artwork object in an independent instance slot using baked 8-way facing frames.
- **BlitLoadRaw** — `@BlitLoadRaw SOURCE`. Load an uncompressed bitmap background into both Fast Batch framebuffers.
- **BlitLoadRLE** — `@BlitLoadRLE SOURCE`. Decode an RLE bitmap background into both Fast Batch framebuffers.
- **BlitMove** — `@BlitMove OBJ,X,Y,FRAME`. Move/draw a software blitter frame at GR.8 pixel coordinates.
- **BlitMoveDir8** — `@BlitMoveDir8 OBJ,X,Y,ANGLE`. Select one of eight baked facing frames. 0=right, 90=down, 180=left, 270=up.
- **BlitSync** — `@BlitSync`. Synchronize software blitter drawing with the display. Normally call once per game frame.
- **BlitUpdateAll** — `@BlitUpdateAll ADR(BO),ADR(BX),ADR(BY),ADR(BF),COUNT`. Draw up to 16 bitmap instances from BO/BF BYTE and BX/BY WORD arrays. Restore the static background first to prevent trails. Does not perform its own framebuffer swap.
- **CharActorAnimate** — `@CharActorAnimate 0,16,4,8`. v4.90: loop actor 0 through glyphs 16..19. Last argument is the number of @CharActorTick calls per frame (1..255). Validates the whole glyph range; SB_RESULT=0 success, 1 invalid actor, 2 invalid range/delay, 5 glyph conflicts with FontBlitter's reserved pool.
- **CharActorAnimMode** — `@CharActorAnimMode 0,1`. v4.90: mode 0 cycles every tick; mode 1 cycles only if @CharActorMove/MoveTo succeeded since last tick, using the idle glyph (or first animation frame) otherwise.
- **CharActorErase** — `@CharActorErase 0`. Remove actor from the actor engine and restore the background.
- **CharActorGetGlyph** — `@CharActorGetGlyph 0`. v4.90: return the actor's current screen glyph in SB_RESULT (0..255); use for animation unit tests.
- **CharActorGetLastFlags** — `@CharActorGetLastFlags 0`. Return the destination TILE_* flags from the most recent @CharActorMove / MoveTo attempt, including blocked moves. Use after checking movement status.
- **CharActorGetPos** — `@CharActorGetPos 0`. Return position as SB_RESULT low byte X, high byte Y (cell coordinates).
- **CharActorGetTileFlags** — `@CharActorGetTileFlags 0`. Return all MapMaker TILE_* flags under actor's current cell in SB_RESULT. The lookup uses the underlying tilemap, not an overlaid sprite glyph.
- **CharActorHide** — `@CharActorHide 0`. Hide actor and restore underlying character cell.
- **CharActorHit** — `@CharActorHit 0,1`. 1 if two active, visible 8x8 character actors occupy the same map cell, otherwise 0 in SB_RESULT.
- **CharActorHitAll** — `@CharActorHitAll 0`. Check actor against all other visible character actors. SB_RESULT 1/0; SB_CA_HIT_ACTOR gives first overlapping actor ID or 255.
- **CharActorHitBlitter** — `@CharActorHitBlitter 0,0,ADR(BO),ADR(BX),ADR(BY)`. Pixel-rectangle intersection of character actor 0 (8x8) and FontBlitter array slot 0. SB_RESULT 1/0. Requires FontBlitter and arrays containing object IDs (BYTE) and X/Y (WORD); no render occurs.
- **CharActorInit** — `@CharActorInit 0,6,6,16`. v4.90: create an 8x8 glyph actor (0..15) at map cell X 0..39, Y 0..23. Native renderer preserves the underlying map, including with FontBlitter Mode 2.
- **CharActorMove** — `@CharActorMove 0,1,0`. Move in signed 8-pixel cell steps. Reads exported MapMaker TILE_SOLID and TILE_ONEWAY flags. SB_RESULT: 0 OK, 1 bad actor, 2 bounds, 3 blocked. See @CharActorGetLastFlags for the attempted destination.
- **CharActorMoveTo** — `@CharActorMoveTo 0,10,10`. Move actor to an absolute cell with MapMaker property collision; TILE_ONEWAY blocks entry when moving downward.
- **CharActorReset** — `@CharActorReset`. Discard all actor instances when starting/rebuilding a GR.0 map. Call after @DrawMap. When using FontBlitter, CharActor changes appear on the next @FontBlitUpdateAll.
- **CharActorSetGlyph** — `@CharActorSetGlyph 0,17`. Change character glyph (screen code), preserving its underlying tile.
- **CharActorSetIdleGlyph** — `@CharActorSetIdleGlyph 0,20`. v4.90: idle glyph for movement-only animation. Use 255 to revert to the first walking frame while idle.
- **CharActorSetSolid** — `@CharActorSetSolid 0,64`. Legacy optional additional blocked glyph for actor 0; MapMaker TILE_SOLID/TILE_ONEWAY properties always apply. Pass 255 to disable only this additional legacy filter.
- **CharActorShow** — `@CharActorShow 0`. Show actor without changing its current position.
- **CharActorStopAnimation** — `@CharActorStopAnimation 0`. v4.90: stop animation on actor 0, preserving its currently visible glyph.
- **CharActorTick** — `@CharActorTick`. v4.90: advance independently configured animations once. Call once per game update, before @FontBlitUpdateAll if using FontBlitter. No implicit frame timer; returns SB_RESULT=0.
- **FontAnim64Draw** — `@FontAnim64Draw FRAME,CELLX,CELLY`. GR.0 and experimental full-screen GR.7+16/GR.8+16. In bitmap modes, CELLS are 8x8 pixels and the 64x64 object must fit fully onscreen. Experimental with GR.0 vectors in Mode 0: call @VectorBegin, draw vectors first, then @FontAnim64Draw, then @VectorEnd, and keep the bounding boxes separate. Draw one 64x64 lander animation using precomputed Anim64 frames (16-bit tile dictionary; more than 256 unique tiles supported). X,Y ar…
- **FontAnim64DrawPixel** — `@FontAnim64DrawPixel FRAME,PIXELX,PIXELY`. v4.15 combined hidden-bank rendering: pixel X movement with VBlank-published font+screen. PIXELY still snaps to 8-pixel rows. Reserves only the glyph positions touched by your saved artwork (up to 72 for dense 64x64). For simultaneous FontBlitter objects, call @FontBlitUpdateAll ADR(BO),ADR(BX),ADR(BY),ADR(BF),COUNT FIRST and @FontAnim64DrawPixel FRAME,PX,PY SECOND every loop. Publish once at VBlank. Boss and small objects…
- **FontAnim64DrawPixelXY** — `@FontAnim64DrawPixelXY FRAME,PIXELX,PIXELY`. In experimental bitmap GR.7+16 or GR.8+16, X must be packed-byte aligned (4 or 8 pixels respectively); Y supports movement of 1..16 pixels per draw with incremental overlap, larger moves use restore/repaint. The 64x64 object must fit fully on screen. In GRAPHICS 0 v4.28, 1-pixel X/Y movement. Uses up to 81 glyph cells for dense 64x64 art; requires room in the shared glyph pool. Call after FontBlitUpdateAll when combined. Ke…
- **FontAnim64Init** — `@FontAnim64Init`. Initialize one up-to-64x64 character/bitmap animation. GR.0 uses private glyphs; full-screen GR.7+16 and GR.8+16 use a packed-byte-aligned overlay with save-under. Bitmap builds require @VectorInit 7/8. Reuses the hidden FontBlitter font/screen buffers and reserves glyphs only for character positions occupied by the saved frames. A full 64x64 still needs up to 64 or 72 glyphs. Call after GRAPHICS 0.
- **FontAnim64Shutdown** — `@FontAnim64Shutdown`. Restore the character cells beneath the 64x64 lander. Call before @FontBlitShutdown or changing GRAPHICS modes.
- **FontBlitActorHit** — `@FontBlitActorHit A,B,ADR(BO),ADR(BX),ADR(BY)`. Test two render slots without moving or rendering them. Object dimensions are taken from BO and may be 1x1, 8x8, or 16x16. SB_RESULT=1 on overlap; SB_HIT_ACTOR=B.
- **FontBlitActorHitAll** — `@FontBlitActorHitAll SUBJECT,ADR(BO),ADR(BX),ADR(BY),FIRST,LAST`. Test SUBJECT against FIRST..LAST inclusive without invoking actor physics. SB_RESULT=1 on the first overlap and SB_HIT_ACTOR gives its slot; no hit returns 0 and 255.
- **FontBlitActorUpdateAll** — `@FontBlitActorUpdateAll ADR(BO),ADR(BX),ADR(BY),ADR(VX),ADR(VY),ADR(BF),ADR(AC),ADR(AD),COUNT,MAP,SOLID,GRAVITY`. Apply velocity/gravity/map collision/animation then perform one grouped render for up to 16 actors. Set bit 7 of SOLID to enable actor-vs-actor AABB blocking.
- **FontBlitAnimateGlyphs** — `@FontBlitAnimateGlyphs SOURCE,FIRST,COUNT`. Copy ordinary glyph bytes into the native private font.
- **FontBlitFrameCount** — `@FontBlitFrameCount`. Return the number of video frames elapsed while the native Font Blitter VBI is installed. This counter can be used for frame-delta game logic.
- **FontBlitFrameLimit** — `CONST FONTBLIT_FRAME_LIMIT_0=1`. Optional per-object frame-count override; 1 keeps frame 0, N keeps frames 0..N-1 including intentional blank holds. Default auto-detects the last populated frame. Excluded frames cannot be animated; a single retained frame is treated as static by the renderer. Configure only if your game never uses the excluded frames. Saves resident frame bytes, retains the pre-shifted fast renderer.
- **FontBlitGetAllocatorStats** — `DIM AL(7) WORD`. v5.01 Debug: eight WORDs: 0 dirty cells, 1 physical glyphs allocated, 2 reused cell references, 3 glyph capacity, 4 first rejected object index (255=none), 5 requested objects, 6 completed objects, 7 update status (0/1). Call after UpdateAll.
- **FontBlitGetJournalCapacity** — `@FontBlitGetJournalCapacity`. Return currently configured logical journal limit (128 or 192) in SB_RESULT. Does not return physical glyph capacity.
- **FontBlitGetPhysicalGlyphs** — `@FontBlitGetPhysicalGlyphs`. Return active physical dynamic glyph count in the last frame (SB_RESULT), excluding reclaimed duplicates. Compare with FBSTATS(1) dirty screen cells.
- **FontBlitGetSharedGlyphs** — `@FontBlitGetSharedGlyphs`. Return physical character slots reclaimed by live sharing in last rendered frame (WORD).
- **FontBlitGetStats** — `DIM FBSTATS(7)`. Copy eight WORD diagnostics: 0 COMPLETE objects rendered, 1 allocated cells used, 2 total glyph-cell capacity, 3 frame delta, 4 accumulated missed frames, 5 last error (1 = glyph overflow), 6 map collisions, 7 actor collisions. v4.20 borrows glyph codes unused by the initial GR.0 screen (no DLI); FBSTATS(2) reports actual runtime capacity.
- **FontBlitGetWarningStats** — `DIM WD(7) WORD`. v5.03 Debug/Mode 2. Per-render warning attribution: 0 reason bitmask (1 journal, 2 physical, 4 hysteresis skip, 8 rollback), 1 dirty cells at FIRST warning, 2 physical glyphs at FIRST warning, 3 object index at FIRST warning (255 none), 4 journal hit count, 5 physical allocation failures, 6 latched skips, 7 mid-render rollbacks. Stats reset at each UpdateAll; sample after UpdateAll and before the next frame.
- **FontBlitInit** — `@FontBlitInit`. Initialize the native text Font Blitter (GR.0/1/2/12/13). Optional: the first UpdateAll / background-bank call initializes automatically after screen setup; other text modes require full screen (+16). Returns SB_RESULT=0 success, 1 glyph overflow, 2 bad argument, 3 incompatible screen/font layout.
- **FontBlitProfileEnable** — `@FontBlitProfileEnable 1`. v4.43 optional native profiler. 1 enables low-resolution VBI stage timing; 0 disables. Instrumentation is linked only when profiler API is referenced.
- **FontBlitProfileGet** — `DIM PROFILE(7)`. Read 8 WORD metrics: 0 total renderer VBIs, 1 restore VBIs, 2 draw VBIs (includes sharing), 3 sharing commit VBIs (subset of draw), 4 commit calls, 5 exact-pattern comparison attempts, 6 copy-on-write detachments, 7 physical allocations. Time readings are coarse, instrumented, and may undercount sub-frame work.
- **FontBlitProfileReset** — `@FontBlitProfileReset`. Zero the eight accumulated 16-bit profiler metrics without changing the renderer.
- **FontBlitRectBlocked** — `@FontBlitRectBlocked MAP,X,Y,W,H,SOLID`. Return 1 in SB_RESULT if any touched cell matches one raw glyph value or the rectangle leaves the map.
- **FontBlitRectFlags** — `@FontBlitRectFlags MAP,X,Y,W,H`. Fast cell-level query: scan touched map cells once and OR their MapMaker property flags into SB_RESULT. Best for TILE_SOLID movement blocking and broad triggers.
- **FontBlitRectPixelFlags** — `@FontBlitRectPixelFlags MAP,X,Y,W,H`. Precise glyph-pixel query. Only flagged map glyph pixels actually overlapped by the rectangle contribute to SB_RESULT. Inverse map characters are handled as inverted glyph pixels. Ideal for small TILE_DANGER/PICKUP shapes.
- **FontBlitRegionGetStats** — `DIM RG(7) WORD`. V5.04 EXP: per-buffer identity tracker for first drawn 32x32 sprite. Eight WORDs: commits, same pose, moved, frame changed, cold, invalidations, last X, last Y. Metadata ONLY: no final glyph retention or speed-up yet.
- **FontBlitRegionInvalidate** — `@FontBlitRegionInvalidate`. V5.04 EXP: invalidate both region tracker entries after map edits/camera changes. Does not alter glyphs, screen cells, or Mode 2 allocator.
- **FontBlitResetStats** — `@FontBlitResetStats`. Clear the Font Blitter diagnostics counters and restart frame-delta accounting from the current VBI frame.
- **FontBlitSetBackgroundBank** — `@FontBlitSetBackgroundBank 0`. Queue one of up to eight exported Mill font banks for the next hidden renderer frame; single-frame sprites remain visible.
- **FontBlitSetGlyphSharing** — `@FontBlitSetGlyphSharing 1`. GR.0: 0=legacy; 1=verified COW recycling; 2=optimized staged candidate sharing (new glyph allocated only for a unique pattern). 128 dirty cells / 96 physical glyphs. FontAnim64 and vectors can co-link experimentally with mode 0 only. Mode 1/2 COW remains incompatible.
- **FontBlitSetJournalCapacity** — `@FontBlitSetJournalCapacity 192`. v5.02 experimental GR.0 Mode 2 journal: 128=original safe limit, 192=expanded logical cell limit. Call after Init and SetGlyphSharing 2, BEFORE the first UpdateAll. Does not increase physical glyph capacity. Adds 769 bytes work RAM when linked. Keep existing DLI/music/FontAnim64 restrictions.
- **FontBlitSetOverflowPolicy** — `@FontBlitSetOverflowPolicy 1`. v5.01 experimental: 0 = prioritized partial object list (original behavior), 1 = hold previously displayed complete frame if any object is rejected. Return status 1 on incomplete frame. Does not increase glyph capacity.
- **FontBlitSetSpriteContrast** — `@FontBlitSetSpriteContrast 1`. Toggle sprite XOR contrast (1) or classic transparent OR compositing (0); invoke once after initialization.
- **FontBlitShutdown** — `@FontBlitShutdown`. Restore the original screen characters and CHBASE before changing screen mode.
- **FontBlitSweepY** — `@FontBlitSweepY MAP,X,Y,W,H,DIST,DIR`. Swept vertical movement helper. Tests one pixel at a time against TILE_SOLID so gravity/jumps stop exactly at floors/ceilings and cannot tunnel. DIR=SWEEP_UP or SWEEP_DOWN; SB_RESULT is final Y, SB_SWEEP_BLOCKED is 1 when blocked.
- **FontBlitTileAt** — `@FontBlitTileAt MAP,X,Y`. Return the 0..127 tile glyph at pixel X/Y in SB_RESULT; outside returns 255.
- **FontBlitUpdateAll** — `@FontBlitUpdateAll ADR(BO),ADR(BX),ADR(BY),ADR(BF),COUNT`. Wait for the previous VBI handoff, group/composite unique dirty cells into the hidden text screen/font pair, then queue it for the next immediate VBI. v3.19 keeps O(1) grouped-cell lookup and the specialized 8x8 packed-row path. Render-only calls accept up to 64 instances.
- **Sprite** — `Sprite 5,1,160,100,0`. Set instance slot, artwork ID (0..7), pixel X/Y and frame (0..15); does not render until UpdateSprites. Auto Detect links literal/CONST art IDs; dynamic IDs conservatively link all authored objects.
- **SpriteFrame** — `SpriteFrame 5,2`. Select frame 0..15 for a bitmap sprite instance (or its authored frame in Graphics 0). Bitmap artwork 0..7; 16 active sprite slots are separate.
- **SpriteGlyphSharing** — `SpriteGlyphSharing 0`. Graphics 0 FontBlitter only; glyph sharing is not applicable to bitmap Sprite mode and the compiler reports an error there.
- **SpriteInit** — `SpriteInit 8`. Game-friendly sprite setup. In Graphics 0 uses the existing FontBlitter (1..64 slots). After a single exported bitmap DrawGraphicsPage N, uses native bitmap blitter (1..16 slots) for Graphics 3/5/7/8/9/10/11/15; bitmap artwork Auto Detected by default from Sprite ART IDs (Manual/All available in Skeleton/Export).
- **SpriteShutdown** — `SpriteShutdown`. Graphics 0: call FontBlitShutdown. Bitmap modes: hide slots and redraw the static graphics page; no character bank is changed.

### Hardware PMG and missiles

- **DisablePMG** — `@DisablePMG`. Disable native PMG DMA while leaving Mill PMG source data resident.
- **DrawPMG** — `@DrawPMG`. Initialize native single-line PMG DMA and draw every nonblank Mill PMG object.
- **DrawPMGObject** — `@DrawPMGObject 0`. Redraw one native PMG object at its saved position and current animation frame.
- **HidePMG** — `@HidePMG 0`. Hide one PMG object without losing its saved logical X position.
- **MovePMG** — `@MovePMG 0,X,Y`. Move PMG in logical 320x192 coordinates. X-only changes update HPOS directly; Y changes redraw only the active sprite's occupied vertical span (v5.04.6).
- **MovePMGX** — `@MovePMGX 0,X`. Fast horizontal-only native PMG movement.
- **MovePMGY** — `@MovePMGY 0,Y`. Move one PMG object vertically and redraw it.
- **PMGAutoGetX** — `@PMGAutoGetX 0`. Read the current VBI-controlled logical X of player 0..3 into SB_RESULT.
- **PMGAutoJoystick** — `@PMGAutoJoystick 0,2`. Move one PMG player using joystick 0 every VBI at STEP high-resolution pixels per frame.
- **PMGAutoStart** — `@PMGAutoStart`. Install an opt-in deferred VBI PMG X scheduler. Call after @DrawPMG; stop before changing screens.
- **PMGAutoStop** — `@PMGAutoStop`. Unhook the PMG VBI and restore the previous deferred VBI vector.
- **PMGAutoVelocity** — `@PMGAutoVelocity 1,2`. Move one PMG player automatically every VBI; velocity -8..8 high-res pixels/frame.
- **PMGTick** — `@PMGTick`. Advance native PMG animation once per Atari jiffy when needed.
- **ShowPMG** — `@ShowPMG 0`. Show a previously hidden PMG object at its saved X position.

### Music and sound

- **MusicPlay** — `MusicPlay`. Alias of @StartMusic; start existing VBI-driven exported LoomMusic song.
- **MusicSelect** — `MusicSelect 0`. Alias of @SelectSong INDEX.
- **MusicStop** — `MusicStop`. Alias of @StopMusic.
- **MusicTick** — `@MusicTick`. Compatibility no-op in generated games; VBI advances POKEY music automatically.
- **SelectSong** — `@SelectSong SONG`. Select one of the exported song constants before starting playback.
- **SFX** — `SFX 1`. Start a built-in one-shot nonblocking effect on POKEY voice 4: IDs 1 shot, 2 explosion, 3 jump, 4 hit. Compile-time constant ID only. Call SFXTick once per game loop until finished; reserve voice 4 from LoomMusic.
- **SFXStop** — `SFXStop`. Stop the current built-in effect and silence POKEY voice 4.
- **SFXTick** — `SFXTick`. Decrease active SFX duration by one application tick; silence voice 4 when duration ends. Call once per displayed game frame; NOT an automatic VBI timer.
- **Sound** — `Sound 4,80,10,8`. Direct POKEY sound on channel 1..4: frequency divider, 4-bit distortion, 4-bit volume. This does not reserve a LoomMusic voice.
- **SoundOff** — `SoundOff 4`. Zero selected POKEY channel's volume/control register.
- **StartMusic** — `@StartMusic`. Start the currently selected exported POKEY song.
- **StopMusic** — `@StopMusic`. Stop POKEY music and silence the music channels.

### Strings and file I/O

- **GET / PUT** — `OPEN #2,4,0,"K:"`. Transfer one ATASCII byte on a valid channel. GET stores a numeric value and may block. PUT requires 0..255. Always check SB_IO_STATUS; GET returns 0 on a CIO error.
- **INPUT** — `STRING Command(80)`. Read an edited line from screen-editor channel 0 or a previously opened channel. Removes ATASCII EOL, bounds the STRING copy, and reports CIO status. Truncation returns 137; INPUT is blocking.
- **INSTR** — `P=INSTR(Command,"KEY")`. Case-sensitive substring search. Returns a 1-based position, or 0 if absent. Optional start is 1-based. Use SPLIT to turn a command into a STRING array.
- **LOAD / SAVE arrays** — `SAVE "D:STATE.DAT",State`. Transfer a whole declared variable/array using channel 1, then close it. Supports BYTE/WORD/DWORD/FIXED/STRING. Files use raw storage; types/dimensions must match. SAVE overwrites. A failed or short LOAD may partly change state. Check SB_IO_STATUS immediately.
- **OPEN / CLOSE** — `OPEN #1,4,0,"D:TEXT.TXT"`. CIO channels 1..7. Modes: 4 read, 8 write/overwrite, 9 append, 12 read/write when supported. Channel 0 stays reserved for E:. SB_IO_STATUS=1 success, >=128 error.
- **Print** — `PRINT "X=";X`. Print quoted ATASCII text plus BYTE/WORD/DWORD/FIXED values through the OS screen editor. FIXED prints four fractional digits. Semicolon joins items; comma adds a space; a trailing separator suppresses the newline.
- **PRINT channel** — `OPEN #1,8,0,"D:TEXT.TXT"`. Write ATASCII text/numbers to an opened channel. Semicolon/comma and newline behavior match screen PRINT. A failed write stops the remainder of that PRINT and records SB_IO_STATUS. Plain PRINT always uses channel 0.
- **SPLIT** — `DIM Words(7) STRING * 16`. Split on spaces or a quoted one-byte delimiter. Collapses repeated delimiters, clears unused entries, and snapshots the source. SB_RESULT is token count. SB_STR_STATUS: 0 OK, 1 truncated token, 2 too many tokens, 3 bad dynamic index.
- **STRING** — `STRING Command(80)`. Static writable strings, capacity 1..255 bytes. DIM bounds are inclusive. Use ordinary names, without $. Assignment, concatenation +, comparisons, and PRINT support STRING values.
- **String functions** — `Command=UCASE(Command)`. LEN is byte length; ASC returns the first byte or 0 when empty. MID uses a 1-based start and count. LEFT/RIGHT take a byte count. UCASE/LCASE convert ordinary ASCII letters; inverse ATASCII bytes are preserved.
- **String tables** — `DATA Rooms() STRING = "A cave.","A forest."`. Initialized, writable STRING tables with zero-based indexes. Capacity defaults to the longest string or uses STRING * capacity. Each slot stores capacity/length headers and ATASCII payload.

### Additional commands and features

- **@WaitKey** — `@WaitKey`. Compatibility assembler call: waits silently for raw keyboard scan code using OS CH $02FC and puts it in SB_RESULT. WaitKey() now also works as a standalone statement.
- **ADR** — `WORD P=ADR(BG)`. Address of a declared scalar or array, useful with memory and vector-buffer operations.
- **Anim64 Rotate 360** — `Anim 64 → Generate 360° rotation…`. Draw one sprite frame and generate 16, 32, 64 or 90 rotated frames with selectable pivot, direction, auto-centering for smaller artwork (such as 32x32), optional visual-center locking to reduce rotation wobble, and optional thin-line preservation. Use Play and onion-skin preview for cleanup. Save JSON/Mill to preserve the frame count and use @VectorAnim64Cached FRAME,100,X,Y; loop FRAME below the active count. Rotation is g…
- **AnticBandAutoScroll** — `@AnticBandAutoScroll PERIOD,MAX_X`. Horizontal camera motion, 2 pixels per PERIOD frames; staged mode advances per completed prepared frame, committing camera and sprite buffers together.
- **AnticBandAutoStop** — `@AnticBandAutoStop`. Stop native auto camera stepping without shutting down the ANTIC band.
- **AnticBandGetX** — `@AnticBandGetX`. Return the committed ANTIC camera pixel offset in SB_RESULT (0..128). For GR.0 direct-grid hits, worldX=projectileScreenX+SB_RESULT, col=(worldX-gridOriginX)/16; only even cell columns contain aliens. Queued @AnticBandMove may differ.
- **AnticBandHudFont** — `@AnticBandHudFont 1`. Experimental v5.06.69 opt-in 1KB immutable HUD font with DLI switches at scrolling-band boundaries; call AFTER @AnticBandStageInit and BEFORE @AnticBandStageSlots 6 and first render. Argument 0 disables and restores standard font sharing. Requires exclusive ANTIC DLI ownership; 1KB additional RAM.
- **AnticBandInit** — `@AnticBandInit TOP,HEIGHT`. GRAPHICS 0: reserve one hardware-scrolled display-list band, up to 10 visible rows, with a separate 64x16 backing world. Init CLEARS this world; fill it with @AnticBandPut before StageInit. The normal 40x24 exported map is NOT copied into the band automatically. Single-band only; do not mix with tile HUD or FontBlitter.
- **AnticBandMove** — `@AnticBandMove PIXEL_X,CHAR_Y`. Pan the camera through the backing world: positive PIXEL_X (even 0..128) moves visible tiles LEFT, decreasing moves tiles RIGHT; vertical camera CHAR_Y 0..16-HEIGHT. For 2-frame aliens, export two font banks and alternate @SetFont 0 / @SetFont 1 during VBlank.
- **AnticBandOverlay** — `@AnticBandOverlay COL,ROW,CODE`. v5.06.0 retained single-glyph overlay on ANTIC backing world. Saves/restores underlying character. World aligned 8x8 prototype; NOT yet the full pixel-level FontBlitter renderer.
- **AnticBandOverlay4** — `@AnticBandOverlay4 COL,ROW,BASE`. Retained 2x2 tile overlay (BASE..BASE+3), restores the four original world cells at each move.
- **AnticBandOverlay4Clear** — `@AnticBandOverlay4Clear`. Restore all four retained background world cells.
- **AnticBandOverlay4Screen** — `@AnticBandOverlay4Screen PIXEL_X,ROW,BASE`. Experimental native GRAPHICS 0 diamond overlay: screen X is WORD 0..312 in the visible playfield (ANTIC 4-char left buffer compensated); pixel phase recomposed in VBI. Y character-aligned; one sprite only.
- **AnticBandOverlay4ScreenPixel** — `@AnticBandOverlay4ScreenPixel PIXEL_X,PIXEL_Y,BASE`. Experimental GR.0 native 8x8 diamond: screen X WORD 0..312, Y in pixels relative to the TOP of the scrolling band, 0..(HEIGHT*8-8). Pixel phase on both axes recomposed in VBI; one sprite and 4 reserved glyphs only.
- **AnticBandOverlayClear** — `@AnticBandOverlayClear`. Restore the underlying ANTIC world character under the retained overlay.
- **AnticBandPerf** — `@AnticBandPerf`. Read last VBI compositor workload and peak VBI workload (WORD SB_RESULT: last in low byte, peak in high byte, VCOUNT two-scanline ticks). Wrap-corrected NTSC/PAL VCOUNT ticks; each tick is 2 scanlines; measured modulo one frame. Diagnostic only.
- **AnticBandPerfRender** — `@AnticBandPerfRender`. Read renderer-only native VBI duration, last low byte/peak high byte, NTSC/PAL VCOUNT two-scanline units. Excludes auto-scroll and camera LMS setup. Diagnostic only.
- **AnticBandPut** — `@AnticBandPut COL,ROW,CODE`. Write a real 8x8 screen-code tile to the 64x16 scrolling background (COL 0..63, ROW 0..15), independently of sprite overlays. Call after @AnticBandInit to make the band visible; populate once at startup, not every render. Six staged sprites reserve codes 100..123.
- **AnticBandShutdown** — `@AnticBandShutdown`. Restore original OS display list and zero HSCROL before GRAPHICS/mode reset.
- **AnticBandSprite** — `@AnticBandSprite ID,X,Y,FRAME`. v5.06.41 single-write safe 3-slot native 8x8 overlays (IDs 0=diamond,1=alien,2=thin laser). Screen X is WORD 0..312 and Y is pixel 0..HEIGHT*8-8, FRAME 0/1. Reserves writable font codes 112..123; do not combine with legacy Overlay4.
- **AnticBandSpriteArt** — `@AnticBandSpriteArt ID,FRAME,ADR(ROWS)`. Replace one 8x8 slot/frame shape using 8 bitmap row bytes (bit 7 is leftmost). Precomputes horizontal shifts once; update before StageRender. Suitable for raw 8x8 FontBlitter frame row exports.
- **AnticBandSpriteHide** — `@AnticBandSpriteHide ID`. Hide slot ID 0..2 by default, 0..5 with StageSlots in the experimental multi-overlay renderer; restores background at next VBI.
- **AnticBandSpriteWorld** — `@AnticBandSpriteWorld ID,WORLDX,Y,FRAME`. Stage mode: sprite X in world pixels relative to visible-map origin at camera=0; stage camera is subtracted from world X. Offscreen objects are hidden (full 8x8 clipping not yet available). IDs 0..2 by default, 0..5 after @AnticBandStageSlots 6.
- **AnticBandStageBgPtrCache** — `@AnticBandStageBgPtrCache 1`. v5.06.53: optional reuse of underlying font-source pointers when consecutive sprite cells share the same tile glyph (1=on, 0=off). Staged renderer only.
- **AnticBandStageCache** — `@AnticBandStageCache 1`. Enable or disable per-buffer immutable-background glyph reuse (1=on, 0=off). Uses generic overlap and tilemap safety checks.
- **AnticBandStageClock** — `@AnticBandStageClock`. Read a 16-bit VBI tick clock since StageInit, atomically in SB_RESULT. Use elapsed tick differences for fixed-step gameplay independent of frame presentation.
- **AnticBandStageCull** — `@AnticBandStageCull 1`. v5.06.70 opt-in staging cull for 8x8 sprites entirely below the active ANTIC band (Y >= band height*8). Preserves partly visible bottom-edge sprites. Horizontal world/screen bounds remain checked. Use only after StageInit.
- **AnticBandStageCullPerf** — `@AnticBandStageCullPerf`. Read counts from the most recent compositor pass: low SB_RESULT = sprite requests reaching rendering; high = vertically culled sprite requests. A pass with no changes may return 0/0. Culling does not perform pixel-partial top/left clipping.
- **AnticBandStageFast** — `@AnticBandStageFast 6`. v5.06.73 experimental staged compositor: modes 0..5 unchanged; opt-in 6 uses a precomputed glyph-address offset table in the stage compositor and preserves aligned X-phase optimization. Test against mode 4 and 5; uses 256 additional ROM/RAM data bytes. Staged only.
- **AnticBandStageInit** — `@AnticBandStageInit`. Experimental v5.06.43 opt-in double-buffer GR.0 sprites. Call after @AnticBandInit, @SetFont and tile initialization. Reserves second 1024-byte world and 1024-byte aligned font copy. Staged frames can carry a synchronized camera snapshot; call AutoScroll after StageInit.
- **AnticBandStagePace** — `@AnticBandStagePace 2`. v5.06.62 optional VBI swap pacing, interval 1..4 video frames (1 is original, 2 targets 30fps NTSC/25fps PAL). Stage-only; incomplete frames remain hidden.
- **AnticBandStagePaceCounts** — `@AnticBandStagePaceCounts`. Return count of 1-frame and 2-frame stage swaps in low/high byte (counters saturate at 255).
- **AnticBandStagePaceHealth** — `@AnticBandStagePaceHealth`. SB_RESULT low = intentional READY-but-held VBIs, high = VBIs where a frame was not READY at the presentation deadline (both saturate at 255).
- **AnticBandStagePaceLate** — `@AnticBandStagePaceLate`. Return number of successful stage swaps separated by 3+ video frames, saturating at 255.
- **AnticBandStagePacePerf** — `@AnticBandStagePacePerf`. Return last/peak gap between successful staged VBI buffer swaps (low/high bytes, video-frame units).
- **AnticBandStagePartial** — `@AnticBandStagePartial 0`. v5.06.50 diagnostic: 0=proven full recompose path; 1=experimental per-buffer partial redraw. Camera steps and overlap may erase partial savings.
- **AnticBandStagePerf** — `@AnticBandStagePerf`. Main-thread staging cost: returns low byte=last and high byte=peak number of VBI entries during complete staged frame preparation.
- **AnticBandStagePerfCamera** — `@AnticBandStagePerfCamera`. v5.06.50 diagnostic: low=peak stage prep when inactive bank camera unchanged; high=peak when inactive bank camera changed (2 scanlines/tick).
- **AnticBandStagePerfCompose** — `@AnticBandStagePerfCompose`. v5.06.50 diagnostic: low=last/high=peak native sprite-composition ticks inside StageRender (2 scanlines/tick, modulo video frame).
- **AnticBandStagePerfGlyph** — `@AnticBandStagePerfGlyph`. v5.06.52: low=last/high=peak measured native glyph-pixel generation across sprite calls per stage frame, in VCOUNT ticks.
- **AnticBandStagePerfLongLast** — `@AnticBandStagePerfLongLast`. v5.06.60 estimated 16-bit last StageRender time in two-scanline VCOUNT ticks across VBI frames. SB_RESULT=full WORD.
- **AnticBandStagePerfLongPeak** — `@AnticBandStagePerfLongPeak`. v5.06.60 estimated 16-bit peak StageRender time in two-scanline VCOUNT ticks across VBI frames. SB_RESULT=full WORD.
- **AnticBandStagePerfPlacement** — `@AnticBandStagePerfPlacement`. v5.06.52: low=last/high=peak compositor time excluding the measured glyph-pixel work; covers sprite placement, restoration and measurement overhead.
- **AnticBandStagePerfTicks** — `@AnticBandStagePerfTicks`. More precise StageRender cost: low byte=last/high byte=peak VCOUNT 2-scanline ticks, with NTSC/PAL wrap handling. Also consult StagePerf for >1-frame prepares.
- **AnticBandStageRender** — `@AnticBandStageRender`. Prepare sprites in an invisible screen+font pair. v5.06.49 reuses unchanged layers per bank, restores changed layers, and fully rebuilds after tile edits/camera/overlap. SB_RESULT=0 frame ready, 2 pending VBI.
- **AnticBandStageSlots** — `@AnticBandStageSlots 6`. Opt-in staged 8x8 sprite slots, count 3..6 before first StageRender. The 64x16 scrolling world must avoid dynamic glyph codes 100..123. Non-scrolling HUD may use these codes only when @AnticBandHudFont 1 is enabled; otherwise rejects conflicts. Slots 0..2 remain compatible.
- **AnticBandStageWait** — `@AnticBandStageWait`. Staged mode frame pacing: wait for the previous submitted frame to be displayed by VBI. Use instead of PAUSE in the staged game loop. SB_RESULT=0 success, 1 if not initialized.
- **AnticFullClock** — `@AnticFullClock`. Read 16-bit count of video frames since full-height engine initialization.
- **AnticFullGetX** — `@AnticFullGetX`. Read last committed camera X (0..192) in SB_RESULT.
- **AnticFullInit** — `@AnticFullInit`. Experimental GR.0 full-height 40x24 horizontal ANTIC scroller, 64x24 backing world. Background only: no staged sprites, FontBlitter, DLI or vectors. Starts a chained VBI, allocates a 1728-byte padded live world and full-screen display list.
- **AnticFullLoadPages** — `@AnticFullLoadPages LEFT_PTR,RIGHT_PTR`. Copy 24 rows from two MapMaker page pointers: all 40 columns from LEFT and the first 24 columns from RIGHT. Acquire pointers with @MapDataAddress 0 and 1, with Map enabled in Skeleton/Export. Fast native one-time copy.
- **AnticFullMove** — `@AnticFullMove X`. Request horizontal camera X even from 0 to 192 pixels, coarse+hardware 2-pixel fine scrolling. Applied only in VBlank; check SB_RESULT.
- **AnticFullPeek** — `@AnticFullPeek COL,ROW`. Read a tile from the 64x24 world into SB_RESULT (0..255), for full-height import verification.
- **AnticFullPut** — `@AnticFullPut COL,ROW,CODE`. Write a 64x24 world tile, X=0..63, Y=0..23. Background-only experimental renderer; no sprite layer.
- **AnticFullShutdown** — `@AnticFullShutdown`. Restore the previous ANTIC display list and deferred VBI chain, disable HSCROL. Call before switching GRAPHICS mode.
- **AnticFullWait** — `@AnticFullWait`. Wait for the current pending full-height camera update to be committed during VBlank.
- **Binary I/O** — `BGET #1,ADR(State),SIZEOF(State)`. Read/write a raw block from/to an opened channel. SB_IO_COUNT holds transferred bytes. Length 0 is a no-op. Pointer and length must stay within allocated memory.
- **BitmapArtworkAutoDetect** — `' Skeleton/Export > Native bitmap artwork > auto`. Build-time setting: scans Sprite slot,ART,x,y,frame and BlitDraw ART,frame,x,y for literal or CONST artwork IDs 0..7. Unknown dynamic IDs include all authored objects; manual/all are alternative export choices. 16 active bitmap slots are separate from 8 artwork objects.
- **COLOR** — `GRAPHICS 0`. COLOR(R,G,B), RGB(R,G,B), CLR(R,G,B) expressions return the closest Atari NTSC hue/luminance byte (literal 0..255 channels). As a standalone statement, COLOR(R,G,B) uses the last constant GRAPHICS mode: GR.0/8 set foreground hue (710) and brightness (709), preserving background brightness; GR.1/2/12/13 set normal-text color register 708; GR.3-7/14/15 set playfield register 708; GR.9/11 set shared GTIA component 712. GR.10 n…
- **CONST** — `CONST SPEED=3`. Declare a compile-time constant.
- **Control flow** — `IF X<10 THEN X=X+1`. Native IF/ELIF/ELSE, FOR/NEXT, WHILE/WEND, and DO/LOOP control flow.
- **COS** — `FIXED C=COS(45)`. Trigonometric cosine; the angle is in degrees and the result is signed 16.16 FIXED.
- **DIM** — `DIM BG(2447) BYTE`. Declare an array; the subscript is the inclusive upper bound, so BG(2447) reserves 2448 bytes.
- **DisableDLI** — `@DisableDLI`. Disable active DLI effects.
- **DPEEK** — `WORD W=0`. Read a little-endian 16-bit word from memory: low byte at address, high byte at address+1. For FIXED F, DPEEK(ADR(F)+2) reads its integer word.
- **DPOKE** — `DPOKE $0058,$4000`. Write a 16-bit little-endian word at an address; the low byte goes at address, high byte at address+1.
- **DrawGraphicsPage** — `@DrawGraphicsPage PAGE`. Draw/switch to an exported ByteLoom graphics page.
- **G8Char** — `@G8Char X,Y,CHAR,FONT`. Draw one 8x8 font glyph into a GRAPHICS 8 bitmap.
- **G8Score** — `@G8Score X,Y,SCORE,DIGITS,FONT`. Draw a zero-padded 1..5 digit score into GRAPHICS 8.
- **G8Text** — `@G8Text X,Y,ADR(TEXT$),FONT`. Draw a string into GRAPHICS 8 using a ByteLoom font bank as bitmap artwork.
- **HideCursor** — `@HideCursor`. Set OS CRSINH ($02F0/752) to 1 and send an innocuous cursor-control pair to the E: editor so the old visible cursor disappears immediately. Call after GRAPHICS 0 or DrawMap.
- **HideSprite** — `HideSprite 5`. Hide instance by setting its object ID to 255; restored by ShowSprite.
- **I/O status** — `Status=SB_IO_STATUS`. CIO 1 is success; >=128 is error, including 136 EOF and 137 truncated input. SB_IO_COUNT is a WORD byte count. LOAD/SAVE retain transfer error/count through their internal CLOSE.
- **INT** — `INT X=-15,Y=-100`. Signed 16-bit integer (-32768..32767); signed comparisons and numeric printing. WORD remains unsigned.
- **MoveSprite** — `MoveSprite 5,170,100`. Move a game-friendly sprite in pixel coordinates; batched until UpdateSprites.
- **Native assets** — `@LoadFonts`. Use the source-specific native asset pack generated from the Mill's fonts, songs, and per-map/page DLI scenes.
- **Native Font actors** — `@FontBlitActorUpdateAll ADR(BO),ADR(BX),ADR(BY),ADR(VX),ADR(VY),ADR(BF),ADR(AC),ADR(AD),COUNT,MAP,SOLID,GRAVITY`. Combined native motion, gravity, tile collision, animation and one grouped Font Blitter render. Use SOLID+$80 to also block actors against one another; the low 7 bits remain the solid map glyph.
- **Native Font Blitter** — `@FontBlitInit`. Grouped, double-buffered text renderer for GRAPHICS 0/1/2/12/13 and 1x1/8x8/16x16 Mill objects. One kernel is selected per build. Objects sharing a character cell share one generated glyph; an immediate-VBI handshake publishes completed frames.
- **Native Font collision** — `@FontBlitTileAt MAP,X,Y`. RectFlags is the fast cell-property query used for blocking movement. RectPixelFlags only reports flagged glyphs where the rectangle overlaps a visible glyph pixel. SweepY moves vertically one pixel at a time against TILE_SOLID and returns the final Y.
- **Native Font object collision** — `@FontBlitActorHit 49,48,ADR(BO),ADR(BX),ADR(BY)`. Collision-only AABB queries for the 64-slot grouped renderer. Sizes come from BO, so 1x1/8x8/16x16 objects can be mixed. SB_RESULT is 1 on hit; SB_HIT_ACTOR identifies the other slot.
- **Native map data** — `@MapDataAddress 0`. Get the 960-byte collision-map address for a Mill tilemap, or the current OS screen-memory address.
- **Native PMG** — `@DrawPMG`. Call-driven single-line Player/Missile Graphics. Objects 0-3 are players; 4-7 are missiles. PMG is automatically re-armed after GRAPHICS/map/page screen rebuilds.
- **PathInit** — `@PathInit ID,X,Y`. Initialize a Motion/Path mover at the supplied logical position.
- **PathSetAngle** — `@PathSetAngle ID,ANGLE,SPEED`. Set mover direction in degrees and speed in pixels per tick.
- **PathSetTarget** — `@PathSetTarget ID,X,Y,TARGETX,TARGETY,SPEED`. Aim a mover directly at a target and set PATHANGLE to the nearest 8-way facing direction.
- **PathSetVelocity** — `@PathSetVelocity ID,DX88,DY88`. Set signed 8.8 fixed-point X/Y velocity.
- **PathStop** — `@PathStop ID`. Stop a Motion/Path mover.
- **PathTick** — `@PathTick ID`. Advance one Motion/Path mover and update PATHX/PATHY.
- **PEEK** — `BYTE V=0`. Read one byte from a constant or computed Atari memory address. PEEK returns 0..255. Memory access uses inline native code; no external runtime needed.
- **POKE** — `POKE 710,$0E`. Write one byte to Atari memory. Address and value may be expressions. Color registers use Atari hue/luminance bytes.
- **Random** — `R=RANDOM()`. Read POKEY's hardware pseudo-random byte (0..255). RANDOM() is a compiler intrinsic and costs the same code/time as PEEK($D20A); using MOD for a range can add/use the 16-bit divide helper.
- **RANDOM16** — `WORD R=RANDOM16()`. Return a 16-bit PRNG value. Call RANDOMIZE() once to seed from clock/POKEY; RANDOMIZE(seed) makes a repeatable sequence.
- **RANDOMIZE** — `RANDOMIZE()`. Seed the native PRNG once at startup. Does not need repeating every frame.
- **ShowCursor** — `@ShowCursor`. Clear OS CRSINH ($02F0/752) and send an E: editor cursor-control pair to show the cursor immediately.
- **ShowSprite** — `ShowSprite 5`. Restore the previously selected artwork ID for the slot.
- **Signed FIXED radar diagnostics** — `FIXED S,C,FY`. Check SIN(270) ~= -1, COS(270) ~= 0, FY ~= 68, and EY=68. If S is wrong the trig routine is at fault; if S is right but FY is wrong signed FIXED multiplication/addition is at fault.
- **SIN** — `FIXED S=SIN(45)`. Trigonometric sine; the angle is in degrees and the result is signed 16.16 FIXED.
- **TAN** — `FIXED T=TAN(45)`. Trigonometric tangent; degree input. Near odd multiples of 90 degrees the result may overflow.
- **Timer** — `PULSE=TIMER(0.2)`. Shared, non-blocking VBI pulse. Returns 1 at most once per interval for each distinct duration; otherwise 0. Cache one PULSE per frame and apply to any number of blitters. NTSC 60Hz base; Atari PAL requires adjusted timing.
- **UpdateSprites** — `UpdateSprites`. Graphics 0: existing FontBlitter. All supported bitmap graphics modes: one-time shadow capture, then dirty packed-byte restoration and commit only. 240-byte unique packed-byte change limit per frame; no full-page redraw per update. Coordinates are individual logical pixels; max 16 slots.
- **UseDLIScene** — `@UseDLIScene 0`. Select an exported DLI scene.
- **Variables** — `BYTE State = 0`. Declare static BYTE/WORD/DWORD/FIXED scalars, including comma-separated names and initializers (WORD X,Y,I or BYTE A=1,B=2). DIM declares inclusive-bound arrays. FIXED is signed 16.16.
- **WaitKey** — `WaitKey()  ' silent wait, no variable needed`. Blocking, silent keyboard intrinsic. Can be used alone as WaitKey() or assigned as KEY=WaitKey(). Returns raw Atari OS CH ($02FC) keyboard scan code when assigned, not ATASCII. No character is echoed. @WaitKey remains supported.
- **WaitScan** — `WaitScan()`. Blocking silent native intrinsic. WaitScan() also works without an assignment. Returns a raw Atari OS CH keyboard scan code when assigned; equivalent to WaitKey() in v3.83. Requires OS keyboard interrupts.

### Parameter reminders

| Parameter | Meaning |
|---|---|
| `X`, `Y` | Screen/map/world coordinate (check whether pixels or tile cells). |
| `OBJ` / `ART` | Authored artwork/object identifier. |
| `SLOT` / `INST` | Independent runtime sprite instance. |
| `FRAME` | Zero-based animation frame index. |
| `COUNT` | Number of entries to process, not highest array index. |
| `ADR(…)` | Address of a variable/array for native routines. |
| `SB_RESULT` | Return value/status of the most recent supported native call. |
| `BANK` | Font bank index, not necessarily screen character code. |
| `MAP` | Map ID or pointer as specified by the command; don't mix them. |

### Known limitations and precautions

- Some commands are **experimental** or tailored to a specific graphics mode and may conflict with other renderers.
- The latest `INT` support is signed 16-bit, but not all arithmetic operators and conversions have exhaustive runtime testing.
- Many native `@` calls are **not** freely interchangeable with a user-defined expression `FUNC`.
- `MSET`/`MMOVE` accept raw memory addresses; they cannot protect you from writing to ROM, hardware registers, or another subsystem's reserved RAM.
- Animated font banks and FontBlitter have additional glyph ownership and journal rules; avoid directly overwriting a live renderer's dynamic glyphs.
- `#include` inserts LoomBASIC source while `INCLUDE` inserts native MADS assembly.
- The command tables were originally assembled from **v6.01.98 Reed** Help. Consult the current IDE Help/F1 for command changes introduced after that snapshot.

---

*Programmer and Graphics by Ronald McDaniel (Harbor Lights examples). ByteLoom Werx / LoomBASIC manual draft, December 2026.*
