# Popup MOS

## A batteries-included SDCard template for Agon Light / Console8

Compatible with Console8 MOS 2.2+

## Updates

The most recent version of this software collection can be found at
https://github.com/tomm/popup-mos

## Contents
### files in bin/
bin/aed.bin v1.6.3
Text editor with selection, copy/paste between files, undo/redo, find and syntax highlighting.
Its fonts, syntax and theme files are in config/aed/. Requires MOS 2.3.3 or later.
https://github.com/avalonbits/aed

bin/acc.bin v0.4.0
C compiler that runs on the Agon and builds MOS programs (and moslets) from C99 source.
Its C library, runtime and headers are in lib/acc/, where acc expects them.
https://github.com/avalonbits/acc

bin/basic.bin v1.0RC1
Agon BBC BASIC v5.0 in eZ80/ADL mode (used the full 512KB RAM)
https://github.com/envenomator/agon-bbc-basic

bin/bbcbasic.bin v1.06
Agon BBC BASIC v3.0 in Z80 mode (limited to 64KB RAM)
https://github.com/breakintoprogram/agon-bbc-basic/

bin/bbcbasic24.bin v1.03
Agon BBC BASIC v3.0 in eZ80/ADL mode (uses the full 512KB RAM)
https://github.com/breakintoprogram/agon-bbc-basic-adl/

bin/crc32.bin v1.0
Creates a CRC32 checksum of a given file
https://github.com/envenomator/agon-crc32

bin/ez80asm.bin v2.3
EZ80 Assembler for Agon
https://github.com/envenomator/agon-ez80asm

bin/zap.bin v1.1.0
Fast single-pass eZ80 assembler; a drop-in replacement for ez80asm (same command line, syntax and output bytes)
https://github.com/avalonbits/zap

bin/gunzip.bin v0.3
Decompressor for GNU-zipped archive files
https://github.com/sijnstra/agon-projects/tree/main/gunzip

bin/loadfont.bin
Requires VDP-2.8.0+. Loads raw binary fonts and PSF fonts as used by the Linux console.
https://github.com/lennart-benschop/agon-utilities

bin/unzip.bin v0.4
Decompressor for PKZip/Windows Zip files (including subdirectories)
https://github.com/sijnstra/agon-projects/tree/main/unzip

bin/vi.bin v1.09
A port of Busybox VI
https://github.com/tomm/toms-agon-experiments/tree/main/vi

bin/sort.bin
Sorts lines in a text file in ASCII-lexigographic order.
https://github.com/lennart-benschop/agon-utilities

bin/gpiovideodriver.bin
GPIO video driver for Framebuffer MOS
https://github.com/tomm/vga-ez80

bin/termbench.bin
A terminal-mode benchmarking tool
https://github.com/tomm/rusty-vdp/tree/main/agon-tools

bin/vdpbench.bin
A VDP benchmarking tool
https://github.com/tomm/rusty-vdp/tree/main/agon-tools

### files in config/
config/aed/
Fonts, syntax highlighting grammars and colour themes used by bin/aed.bin. aed writes its settings to config/aed.ini on first run.
https://github.com/avalonbits/aed

### files in demos/
Various demo files to showcase features of the Agon Light/Console8

### files in docs/
Agon documentation based on https://github.com/breakintoprogram/agon-docs/wiki

### files in fonts/
fonts/fantasy.F08
Example free bitmap font by EPTO to demonstrate loadfont, downloaded from:
https://github.com/epto/epto-fonts/tree/master

### files in games/
games/akalabeth.bas
Akalabeth: World of Doom, often referred to as Ultima 0 (the first Ultima style game), ported to Agon's BBC Basic. More at:
https://github.com/sijnstra/Akalabeth

games/chuckie.bin
Agon rewrite of Chuckie Egg, including sound and joystick. Source code from the author at:
https://github.com/xianpinder/AgonChuckieEgg

games/drugwars v1.1
An adaption of the DOS version of the game, converted to BBC BASIC (Z80) for the Agon Light
https://github.com/oldpatientsea/DRUG-WARS-for-the-Agon-Light

games/flagon.bin
Flappy bird clone for Agon
https://github.com/sijnstra/agdev-projects/tree/main/flagon

games/invaders.bin v0.1
Space Invaders
https://github.com/pgregory/agon-light-invaders

games/lander_28.bin
Lunar Lander
https://github.com/richardturnnidge/lunar_lander

games/starship_sentinel.bin
Starship Sentinel - shoot 'em up style game. Destroy all the invaders before running out of fuel or air.
https://github.com/richardturnnidge/starship_sentinel

games/sokoban.bin v1.3
A custom port of the Sokoban game for the Agon platform
https://github.com/envenomator/agon-sokoban

games/rokky.bin
Dungeons and Diamonds game for Agon Light
https://github.com/nihirash/Agon-rokky

games/X-O.bin
Naughts and Crosses written in Pascal. Source coming soon.

### files in lib/
lib/acc/
The C library (libc.a), runtime (rt.a) and headers (include/) used by bin/acc.bin.
https://github.com/avalonbits/acc

### files in mos/
mos/ansiplay.bin
See /demos/ansi for files to play
https://github.com/sijnstra/agon-projects/blob/main/ANSIplay/Release/ansiplay.bin

mos/bootlogo.bin
Bootlogo showing current screen settings and palette; recommended to add to autoexec.txt
https://github.com/sijnstra/agon-projects/tree/main/bootlogo

mos/cal.bin
Calendar utility
https://github.com/lennart-benschop/agon-utilities

mos/calc24.bin
24bit integer calculator usable from command line or interactive
https://github.com/sijnstra/agon-projects/tree/main/calc24

mos/comp.bin
File compare uitility
https://github.com/lennart-benschop/agon-utilities

mos/concat.bin
File concatenation utility
https://github.com/lennart-benschop/agon-utilities

mos/find.bin
Utility to find files in any directory
https://github.com/lennart-benschop/agon-utilities

mos/flash.bin v1.9
Agon MOS firmware upgrade utility
https://github.com/envenomator/agon-flash

mos/fontctl.bin
Font control utility to select which loaded font to use
https://github.com/lennart-benschop/agon-utilities

mos/grep.bin
*nix grep utility for Agon
https://github.com/lennart-benschop/agon-utilities

mos/hexdump.bin
Interactive file hexdumper
https://github.com/sijnstra/agon-projects

mos/matrix.bin
Interactive screen saver/demo
https://github.com/sijnstra/agondev-projects

mos/memfill.bin
Fill a memory space with a particular value to assist with debugging
https://github.com/lennart-benschop/agon-utilities

mos/more.bin
Text file viewer
https://github.com/lennart-benschop/agon-utilities/

mos/nano.bin
Text editor
https://github.com/lennart-benschop/agon-utilities/

mos/playmod.bin release11
Agon .MOD tracker
https://github.com/HeathenUK/agon_mod

mos/strings.bin
A minimal implementation of the *nix strings utility
https://github.com/sijnstra/agon-projects

mos/wc.bin
Tool to count lines, words and characters in a file
https://github.com/lennart-benschop/agon-utilities

utils/agon-bench.bin
Benchmarking tool
https://github.com/tomm/toms-agon-experiments
