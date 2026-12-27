# ByteLoom Werx

**Version 6.05.11 · Skulltip Studios · Atari 8-bit**

Write a game in LoomBASIC, draw its artwork, build maps and add sound in one IDE. ByteLoom Werx translates LoomBASIC into native 6502 assembly. MADS assembles the game into an Atari `.xex` executable.

## Getting started on Windows

1. Double-click the ByteLoom Werx **`.exe`** file to launch the application.
2. Open **Project Settings → Toolchain**. Check the path to the MADS assembler and select your Atari 8-bit emulator.
3. Create a LoomBASIC program or open an existing `.lbas` file. If the game uses artwork, maps or music, open its matching `.mill` project as well.
4. Press **F5** to build and run the game in your emulator. Press **F7** to force a fresh build without launching the emulator.

The Windows `.exe` runs the development environment. The `.xex` file it builds is your Atari game. You can also transfer that file to compatible Atari hardware.

## What you can build

- **Maps and scrolling.** Create character maps in MapMaker, assign tile properties, follow a player with the world camera or scroll a single band of the screen.
- **Sprites and animation.** Draw sprites in the Blitter editor, animate them along paths and add rotation, movement and collision detection.
- **Graphics and text.** Edit fonts, bitmap pages and vector shapes. Add text boxes and score displays. Use FontBlitter for character-based sprites and FontAnim64 for 64×64 animation.
- **Atari hardware.** Design player/missile graphics (PMG), set up display list interrupts (DLI) for screen effects and play POKEY sound effects or switch between resident songs.

## Managing projects

Keep your LoomBASIC source files (`.lbas`) and Mill project (`.mill`) together when backing up a game or sharing it with collaborators. The Mill stores artwork, maps, music and project settings.

By default, ByteLoom Werx scans your code to select assets for each build. You can also select assets manually. Check the build report and `.usage` file to see which resources the game includes and how much Atari memory remains.

## Help and examples

- **In the editor**, press **Ctrl+Space** for code suggestions. Press **F1** on a command to open its reference or on a declared symbol to jump to its definition.
- **[LoomBASIC Programmer’s Guide](LoomBASIC_Programmers_Guide_6.05.11.pdf)** includes guided lessons, programming examples and a searchable command reference.
- The **[examples archive](LoomBASIC_Examples_6.05.11.zip)** includes 27 LoomBASIC listings. Extract the archive and check `README.txt` for each program’s requirements.

## Support

Email [Skulltip Studios](mailto:drarem@gmail.com) at **drarem@gmail.com** for support or licensing questions.

For a bug report, include the ByteLoom Werx version, graphics mode, build settings, emulator or Atari model, steps to reproduce the problem, and what happened. Include relevant MADS output for build failures. Remove personal file paths and unrelated assets before sharing a sample project.

## License

ByteLoom Werx is proprietary software. The ByteLoom Werx EULA permits you to publish, distribute and sell your games royalty-free, including the generated runtime code integrated into those games. Redistribution of the IDE or its source requires authorization. See **Help → EULA** for the complete terms.

Copyright © 2026–2027 Skulltip Studios. All rights reserved.
