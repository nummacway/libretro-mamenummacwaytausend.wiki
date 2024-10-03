# Support List

This updated version of MAME 2000 grabs the low-hanging fruits from the Neo Geo tree. It adds support all parent ROMs that can be run with around 64 MiB of available ROM memory and require no other new code, e.g. decryption or new input. This targets cheap devices known as SF2000 or GB300, to which the FPS numbers refer. You need a mod called multicore on these devices. The SF2000 also has FBNeo by default which also performs much better, but cannot run a few ROMs (in any version or any way), including Metal Slug 4 and Sengoku 3. If you want to play these games, you must use this mod.

With the exception of the decrypted ROMs and a few other exceptions, derived ROMs weren't added yet.

Remember you need `neogeo.zip` ROM for MAME 2000 in addition to your game ROM. Also note that there is no progress indicator on SF2000 and GB300 and the largest games may take one minute to load, especially with the crappy stock card.


## M2K Games

_(For the games in this section, use MAME 2000 (aka MAME 0.37b5) ROM sets. I suggest you use non-merged sets.)_

### Optimized ROM Load Order
These games are available in the normal MAME 2000, but this mod loads the CROM early. This reduces memory usage so they work with less than 64 MiB of ROM memory:
| Year | Romset | Parent | Company | Name | Avg FPS | Remarks |
| ---- | ------ | ------ | ------- | ---- | ------: | ------- |
| 1997 | `lastblad` | / | SNK | The Last Blade | 40 | |
| 1997 | `kof97` | / | SNK | The King of Fighters '97 | 40 | |

This kind of optimization is also used for `gladmort` and `cyborgforce`. `teot` is instead not loaded in full (because it is an overdump). `mslug4fd` and `preisl2n` use both strategies.

### Enabled Test Drivers
These drivers were disabled in the normal MAME 2000, but I found they were working fine:
| Year | Romset | Parent | Company | Name | Avg FPS | Remarks |
| ---- | ------ | ------ | ------- | ---- | ------: | ------- |
| 1999 | ctomaday | / | Visco | Captain Tomaday | 55 | |
| 1999 | pbobbl2n | / | Taito | Puzzle Bobble 2 / Bust-A-Move Again | 45 | |


## Newly-Added Games

_(For the games in this section, use FBNeo ROM sets. I suggest you use non-merged sets. Sets from the third list in this section are hard to find.)_

Important: Filenames inside the ZIP matter, as does the name of the ZIP. Use unmerged ROM sets for current versions of FBNeo.

| Year | Romset        | Parent     | Company         | Name                       | Avg FPS | Remarks |
| ---- | ------------- | ---------- | --------------- | -------------------------- | ------: | ------- |
| 2022 | `19yy`        | /          | (hack)          | 19YY                            | 35 | Couldn't get `19yyo` to work
| 2021 | `abyssali`    | /          | Kako Eimon      | Abyssal Infants                 | 40 | 
| 1991 | `alpham2p`    | `alpha2m`  | SNK             | Alpha Mission II (prototype)    | 50 | proto of a `m2k` game; added just to test `GFX_LOAD_QUAD`
| 2023 | `amazoneo`    | /          | IQ_232          | Soldier Girl Amazon Neo         | 45 | rotated 270°, but `m2k`'s rotation feature is too bugged
| 2000 | `b2b`         | /          | Visco           | Bang Bang Busters               | 55 | 
| 2006 | `cnbe`        | /          | Blastar         | Codename - Blut Engel           | 60 | 
| ???? | `columnsn`    | /          | (homebrew)      | Columns                         | 60 | 
| 1996 | `crswd2bl`    | /          | Razoola         | Crossed Swords 2 (bootleg)      | 45 | 
| 2023 | `cyborgforce` | /          | NEO.BYTE.FORCE  | Cyborg Force!                   | 40 | portraits glitch in character selection
| 2000 | `diggerma`    | /          | Kyle Hodgetts   | Digger Man (prototype)          | 55 | 
| 2022 | `etyphoon`<br>`teot` | /   | OzzyOuzo        | The Eye of Typhoon (beta 7)     | 45 | 
| 1995 | `froman2b`    | /          | (bootleg)       | Idol Mahjong Final Romance 2    | 55 | 
| 1996 | `ghostlop`    | /          | Data East Corp. | Ghostlop (prototype)            | 50 | 
| 2024 | `gladmort`    | /          | PixelHeart      | GladMort (Demo 2)               | 40 | 
| 2022 | `hypernoid`   | /          | NeoHomeBrew     | Hypernoid                       | 40 | 
| 1996 | `ironclad`    | /          | Saurus          | Choutetsu Brikin'ger            | 45 | 
| 2014 | `knightsch`   | /          | NeoBitz         | Knight's Chance                 | 60 | Commercial aftermarket; name easily confused; BSoD-prone
| 2005 | `lasthope`    | /          | NG:DEV.TEAM     | Last Hope                       | 60 | 
| 2007 | `lhcdb`       | /          | NG:Dev.Team     | Last Hope CD Beta               | 40 | 
| 2021 | `looptris`    | `looptrsp` | Blastar         | Looptris                        | 55 | 
| 2022 | `looptrsp`    | /          | Blastar         | Looptris Plus                   | 55 | 
| 2005 | `ltorb`       | /          | Blastar         | Jonas Indiana Lost Temple of RA | 60 | 
| 2022 | `mslug3x`     | /          | WillNie         | Metal Slug 3X (Complete Coll.)  | 40 | some palette glitches in menus
| ???? | `neonopon`    | /          | Blastar         | Neo No Panepon                  | 60 | 
| 2010 | `neopang`     | /          | CEL             | Neo Pang                        | 60 | 
| 2002 | `neopong`     | /          | Neo Dev Corp.   | Neo Pong                        | 55 | 
| 2013 | `neotet`      | /          | Crim/Stephan    | NeoGeo 2-Player Tetris          | 60 | 
| 2012 | `neothndr`    | /          | Sebastian Mihai | Neo Thunder                     | 60 | no sound (seems normal)
| 2020 | `neotris`     | /          | Chipsonsteroids | NeoTRIS                         | 45 | 
| 2006 | `ngem2k`      | /          | (homebrew)      | NGEM2K                          | 60 | 
| 2006 | `ngfrog`      | /          | Rastersoft      | Frog Feast                      | 60 | 
| 199? | `poknight`    | /          | Jeff Kurtz      | Poker Night                     | 60 | 
| 2019 | `proneon`     | /          | FULLSET         | Project Neon (Caravan Edition)  | 35 | rotated 270°, but `m2k`'s rotation feature is too bugged
| 2012 | `santaball`   | /          | NeoHomeBrew     | SantaBall                       | 60 | 
| 2012 | `timesup`     | /          | NGF Dev. Inc.   | Time's UP! (Demo)               | 50 | 
| 2011 | `totc`        | /          | FACE Corp. / N.C.I. | Treasure of the Caribbean   | 50 | 
| 2019 | `xenocrisis`<br>`xeno` | / | Bitmap Bureau   | Xeno Crisis                     | 45 | 
| 2023 | `xeviousng`   | /          | Namco           | Xevious (Neo-Geo Conversion)    | 50 | rotated 270°, but `m2k`'s rotation feature is too bugged
| 2023 | `yoyoshkn`    | /          | LudoScience     | Yo-Yo Shuriken                  | 45 | Author mispelled in FBNeo source
| 1996 | `zintrckb`    | /          | (bootleg)       | Zintrick / Oshidashi Zentrix    | 45 | 

### Decrypted ROMs

This is a list of supported normally-encrypted ROMs whose unencrypted variants are widely available in FBNeo rom collections and working with ~63.1 MiB RAM:
| Year | Romset | Parent | Company | Name | Avg FPS | Remarks |
| ---- | ------ | ------ | ------- | ---- | ------: | ------- |
| 2000 | `bangbead` | `bangbedp` | Visco | Bang Bead (prototype?) | 50 | Assuming the original is a massive overdump
| 2002 | `mslug4fd` | `mslug4` | Mega / Noise Factory | Metal Slug 4 (Fully Decrypted) | 45 | 
| 2000 | `nitdbl`   | `nitd` | Eleven / Gavaking | Nightmare in the Dark (bootleg) | 45 | 
| 2001 | `sengk3fd` | `sengoku3` | Noise Factory / SNK | Sengoku 3 (Fully Decrypted) | 50 | 

To make `mslug4fd` work despite the 64 MiB RAM constraint, it omits a tiny section at the end of CROM 5 and 6 which – other than in `rbff2` – I believe is not used. Same applies to `preisl2n` (where it is BTW is not the reason for its palette glitches, as it also glitches if you fully load the CROM but omit the VROM). `mslug4fd` and `preisl2n` also load CROM early.

Unencrypted versions of a few encrypted ROMs do not usually appear in ROM collections. HBMAME collections have these in subfolders in merged sets, but this requires manual repackaging of the ZIPs due to MAME 2000's inability to process files in subfolders. After doing this, zupapa is the only one of the four sets (plus bangbead) that works, likely because the lack of decrypted s1, so I decided to use other sources for the unencrypted ROMs. Other than for the ones in the previous list, you need to original encrypted ROMs (for FBNeo), too.

| Year | Romset     | Parent     | Company           | Name                             | Avg FPS | Remarks |
| ---- | ---------- | ---------- | ----------------- | -------------------------------- | ------: | ------- |
| 1999 | `ganryun`  | `ganryu`   | Visco             | Ganryu / Musashi Ganryuki (Decrypted) | 50 | 
| 1999 | `preisl2n` | `preisle2` | Yumekobo / Saurus | Prehistoric Isle 2 (Decrypted)   |      50 | Palette partially glitches quite often
| 1999 | `zupapan`  | `zupapa`   | SNK               | Zupapa! (Decrypted)              |      45 | 

The following files are required inside these sets (in addition to the FBNeo set given in the _Parent_ column):
- `ganryun.zip`: `gann_c1.rom`, `gann_c2.rom`, `gann_s1.rom`
- `preisl2n.zip`: `pi2n_c1.rom` to `pi2n_c6.rom`, `pi2n_s1.rom`
- `zupapan.zip`: `zupan_c1.rom`, `zupan_c2.rom`, `zupan_s1.rom`

### Demos
| Year | Romset | Parent | Company | Name | Remarks |
| ---- | ------ | ------ | ------- | ---- | ------- |
| | `neo2500` | / |  |  | 
| | `neo3ddmo` | / |  |  | 
| | `neocstlv` | / |  |  | 
| | `neodemo` | / |  |  | 
| | `neogalag` | / |  |  | 
| | `neoprimo` | / |  |  | 
| | `neoww2` | `neo2500` |  |  | I gave it a parent because `neoww2`'s M-ROM is empty
| | `ngftdemo` | / |  |  | 

Tests
| Year | Romset | Parent | Company | Name | Avg FPS | Remarks |
| ---- | ------ | ------ | ------- | ---- | ------: | ------- |
| ???? | `4play` | / | SNK | 4 player input test | 
| 2022 | `ngmontst` | / | M.Priewe / NeoHomeBrew | Monitor Test Patterns Tool | 
| ???? | `syscheck` | / | Blastar | Neo System Check | 
| 2023 | `test240p` | / | Artemio | 240p Test Suite | 


# Non-Working Games
## M2K Games
Games from MAME 2000 that require more than ~63.1 MiB of RAM during load even after optimization:
(allocated RAM to this point plus total size of the file that is being extracted, even if that file is not used in full)
| Year | Romset | Parent | Company | Name | Memory | Remarks |
| ---- | ------ | ------ | ------- | ---- | -----: | ------- |
| | `shocktr2` | / |  |  | 64 MiB | 
| | `rbff2` | / |  |  | 66 MiB | 
| | `lastbld2` | / |  |  | 69 MiB | 
| | `kof98` | / |  |  | 85 MiB | 

Estimated RAM is under the condition that one reduces RAM allocation to ROM that is actually used (not all `0xFF` or `0x00`).
`rbff2` would have worked without the small amount of data at the and of `c5`/`c6`, but that turned out to be the background.
Except for `kof98`, you could probably load these without audio, but that requires changing the source code.

## Test Drivers
These are MAME 2000 test drivers that require more than ~63.1 MiB of RAM during load:
| Year | Romset | Parent | Company | Name | Memory | Remarks |
| ---- | ------ | ------ | ------- | ---- | -----: | ------- |
| | `garou` | / |  |  | ~90 MiB | 
| | `mslugx` | / |  |  | 67 MiB | 
| | `kof99` | / |  |  | ~96 MiB | 

You could run `mslugx` without VROM. However, this can only be done by recompiling, as `m2k`'s audio setting does not affect what is loaded, despite the ROMs being tagged for this. As my mod originally wasn't intended solely for the SF2000/GB300, I decided not to remove audio support for these games.

## New Games
Games that simply didn't work after many attempts to make them work:
- `beast` (no input, but video perfectly fine - I now believe this is a demo and not supposed to have input, so I disabled it for no reason)
- `cabalng` (long wait on initial red screen, no logo, glitched tiles)
- `dragonsh` (long wait on initial red screen, no logo, glitched tiles)
- `jockeygp` (no video and just a permanent horrible sound, not matter what decrypted version)
- `moshougi` (too many palette glitches on sprites, use mosyougi instead)
- `nblktiger` (no video after glitched NG logo, audio works, probably no input either)
- `nsmb` (bright blue screen after glitched NG logo, audio works, probably no input either)
- `pnyaa` (too many palette glitches on sprites, no matter if cat or dog SRAM)
- `sbp`
- `vliner` (at least 7.0a, just shows "SRAM ERROR")
- `cndi`, `ducki`, `dwi`, `ghostbi`, `robocopi`, `spidermi`, `tmnti` (FMV demos, don't get past boot animation supposedly because of region)

Plus the following games that are too large for 63.1 MiB of ROM memory:
- `badapple` (homebrew tech demo)
- `cphd` (homebrew demo)
- `kf2k3pcb` (probably there's no decrypted set anyway)
- `kof2000`
- `kof2001`
- `kof2002`
- `kof2003`
- `matrim`
- `ms5pcb` (probably there's no decrypted set anyway)
- `mslug3`
- `mslug5`
- `rotd` (probably there's no decrypted set anyway)
- `s1945p` (probably there's no decrypted set anyway)
- `samsh5sp`
- `samsho5`
- `svc`
- `svcpcb` (probably there's no decrypted set anyway)

No in-depth analysis of their size has been conducted, even though it might help: `bangbedp` is claimed to actually be identical (and not just a prototype) to the way larger `bangbead` (CROM is 6M vs. 16M), meaning the latter is a massive overdump.

The devices this mod targets come with a stock FBNeo emulator which – with [some help](https://github.com/nummacway/gb300-sf2000-tool/releases/) – can run some or all variants of the sets in the two lists above, except for `badapple`, `dragonsh`, `sbp`, `vliner`, JAMMA PCBs (MAME does not consider them clones, but you are free to do so) and the FMV demos.


# Added Duplicates (Aliases)
Because this mod aims to merge MAME 2000, MAME 2003-Plus, FBNeo and Arcade Italia namings, it provides the following aliases:
- The Eye of Typhoon ((final) beta 7 version only): `teot` = `etyphoon`
- Xeno Crisis: `xeno` = `xenocrisis`

Planned but not yet included:
- Bust-a-Move: `pbobble` = `pbobblen`
- Tecmo World Soccer '96: `twsoc96` = `tws96 

# Unknown
I didn't find much about the game back when I made this mod. I will probably add it now that I found the information (if it works).

| Year | Romset | Parent | Company | Name | Avg FPS | Remarks |
| ---- | ------ | ------ | ------- | ---- | ------: | ------- |
| 2020 | bonusstage | / | Totologic | Bonusstage | | |
