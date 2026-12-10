# EE 202L Guitar Notch Filter

This project uses an LM324-based active notch filter designed to attenuate the guitar signal around 196 Hz. It includes LTspice schematics for the 1× and 10× configurations and the KiCad files for the four-layer board.

- [LTSpice](LTSpice/) contains the two simulation schematics and the LM324 model. Open either schematic and run its AC sweep to view the response around the target frequency.
- [KiCad](KiCad/) contains the project, schematic, and PCB layout. Open `Guitar.kicad_pro` in KiCad.
- [Images](Images/) has folders for PCB design, PCB assembly, testing, and guitar assembly.

Tolerance simulations, Gerber exports, photos, and the final report are pending.
