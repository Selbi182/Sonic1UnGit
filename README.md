# Sonic 1 UnGit Disassembly
This is a fork of the [Sonic 1 GitHub disassembly targeting _asm68k_](https://github.com/sonicretro/s1disasm/tree/asm68k) (based on _v26.08_) that aims to provide a significantly nicer out-of-the-box experience.

The primary focus of this project is to optimize the Sonic 1 engine as much as possible, as well as adding quality-of-life improvements where possible that make creating ROM hacks more convenient. Furthermore, most of the superfluous bloat that's part of the community disassembly has been deleted, and it comes with almost all of [the guides on the Sonic Retro Wiki](https://info.sonicretro.org/SCHG_How-to:Guide#Sonic_the_Hedgehog_.2816-bit.29) already implemented for convenience.

No AI was used to create this project.

## Highlights
- 16:9 widescreen support out of the box, through a separate build script
- Toggleable enhancements like Spin Dash, Peelout, and Homing Attack (see start of `sonic1.asm`)
- Pre-installed [Mega PCM 2.2](https://github.com/vladikcomper/MegaPCM) and did various sound driver optimizations
- Extensive engine optimizations:
  - S3K object and ring managers
  - S3K-style object IDs (i.e. longword for `obID` that directly points to the ROM location, instead of `obRoutine`)
  - Reworked level drawing system through a buffer, to reduce VBlank workload
  - Greatly optimized sprite rendering, including enhanced culling and S3K priority system
  - Lost rings are handled through a new pseudo-object
  - Manually optimized many objects by hand (e.g. GHZ spiked helix)
  - `DisplaySprite` and `RememberState` have been converted into in-lined macros
  - Greatly increased maximum level width
- A ton of bug fixes, quality-of-life improvements, and other minor optimizations

...And way more stuff, too much to list it all here. I recommend taking a look through the [commit history](https://github.com/Selbi182/Sonic1UnGit/commits/main).
