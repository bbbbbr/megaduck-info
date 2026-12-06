# Mega Duck / Cougar Boy Console Info
A collection of technical information and resources for the Mega Duck console brought together in one place. Much of it researched by others, some by me (minor sound reg fixes, laptop model docs, some ports and patches, etc).

[Web version](https://bbbbbr.github.io/megaduck-info/)

## References
- [Sean Riddle](https://www.seanriddle.com/megaduck.html)
- MAME: [1](https://github.com/mamedev/mame/blob/cd2b19164f38de66ff2e0f3b2f923b1abab598dd/src/devices/bus/gameboy/mdslot.cpp) [2](https://github.com/mamedev/mame/blob/ac3c4190eeb647596523182572e535424106421c/src/devices/bus/gameboy/rom.cpp) [3](https://github.com/mamedev/mame/blob/cd2b19164f38de66ff2e0f3b2f923b1abab598dd/hash/megaduck.xml)
- [MiSTer](https://github.com/MiSTer-devel/Gameboy_MiSTer/blob/4b06b6600683cf6b8b242d00c75baab160cd61ee/rtl/megaswizzle.sv)

## Credits / Thanks
Sean Riddle, Ruud van Falier, Nitro2k, Toxa, Youkal3, Zwenergy, Inside Gadgets, Kuddel, ManCloud


# Software

### Homebrew Games / Programs
- Browse releases (and find source code links) on the [MegaDuck Homebrew and ROM Hack showcase](https://bbbbbr.github.io/megaduck-gallery/).
  - There's also a view for [showing what's new](https://bbbbbr.github.io/megaduck-gallery/?sortSelector=Recently+Added)

### ROM Patches
Patches for running Game Boy games on the MegaDuck
- See ROM patches in the [MegaDuck Homebrew and ROM Hack showcase](https://bbbbbr.github.io/megaduck-gallery/index.html?softwareTags=ROM+Hack)

### Homebrew Music Tools
- [Droneboy for MegaDuck](https://github.com/bbbbbr/Droneboy_MegaDuck)


### Emulators/FPGA Re-implementations
- [Super Junior SameDuck](https://github.com/bbbbbr/SuperJuniorSameDuck):
  - Fork of SameBoy with support for MegaDuck Handheld and Laptop models (Development oriented)
  - Has correct audio emulation

- [MiSTer Game Boy/MegaDuck core](https://github.com/MiSTer-devel/Gameboy_MiSTer/):
  - Has support for MegaDuck Handheld and Laptop models models
  - Has correct audio emulation
  
- [MAME](https://www.mamedev.org/), [Arcade DB Entry](http://adb.arcadeitalia.net/dettaglio_mame.php?game_name=megaduck), [Cart list xml](https://github.com/mamedev/mame/blob/4a6c54dd5e4fc06ef535816fa6c2f4597d2f593f/hash/megaduck.xml#L4)
- [SameDuck](https://github.com/LIJI32/SameBoy/compare/SameDuck) branch of SameBoy (modified version of SameBoy, not pre-built)
- [Analogue Pocket OpenFPGA core](https://github.com/spiritualized1997/openFPGA-Megaduck)


### Development Tools

#### SDKs / Build related

##### C language
- [GBDK-2020](https://github.com/gbdk-2020/gbdk-2020): C dev kit, supports Mega Duck as a build target
- [Cate83](https://github.com/inufuto/Cate) - A C-like programming language compiler for sm83 cpus (MegaDuck, Game Boy)
  - There are [several example game programs](https://github.com/inufuto/Cate_examples/tree/main/megaduck) for the MegaDuck

##### ASM
- [hardware.inc for MegaDuck](https://github.com/bbbbbr/hUGEDriver/blob/uncap_megaduck/include/hardware.inc): Hardware constants and addresses for use with asm/RGBDS
  - Newer [hardware.inc](https://github.com/bbbbbr/hUGEDriver/blob/master_megaduck/include/hardware.inc) base version
- [Asm83](https://github.com/inufuto/asm8) - An Assembler, linker and librarian for retro CPUs including the sm83 (MegaDuck, Game Boy)

#### Music / SFX
- [Mega Duck port of the hUGE Driver](https://github.com/bbbbbr/hUGEDriver) Game Boy music driver
- [Mega Duck port of the CBTFX](https://github.com/bbbbbr/CBT-FX) Game Boy Sound FX driver
#### Peripherals
- Sample code for interfacing with the MegaDuck Laptop model Keyboard, RTC and speech module (Quique and Junior Computer). See related partial [docs](https://github.com/bbbbbr/megaduck-quique-disasm/blob/main/docs/Megaduck%20Quique%20info.md)
  - [GBDK examples](https://github.com/gbdk-2020/gbdk-2020/tree/develop/gbdk-lib/examples/megaduck) 
  - [RGBDS asm examples](https://github.com/bbbbbr/megaduck_laptop_asm_examples)
- [Audio recordings](https://github.com/bbbbbr/megaduck-info/tree/main/assets/laptop_speech/) of the 6 built-in speech phrases for the German and Spanish MegaDuck Laptop models


# Hardware

### Flash Cartridges
- [picoDuck by zwenergy](https://github.com/zwenergy/picoDuck) an Open-source RP2040-based flash cart
  - [Alternate firmware](https://github.com/bbbbbr/picoDuck/releases/tag/1MB_MD2_only_v1.0) which supports up to 1MB ROMs with the MD2 (only) type MBC (required for some homebrew and rom patches)
- [A2 Heaven multi-flash cart](http://www.a2heaven.com/webshop/index.php?rt=product/product&product_id=172)
- [Inside Gadgets 32K flash cart](https://shop.insidegadgets.com/product/megaduck-32kb-flash-cart/) - Compatible with [GBXCart flasher](https://www.gbxcart.com/)
- [3D Printable cartridge shell](https://github.com/bbbbbr/megaduck_cartridge_shell)

### Hardware Schematics / PCB Info
- [Laptop Model Schematics](https://github.com/ManCloud/MegaDuck_SJC)

### Adapters
- [Adapter to plug Game Boy (flash) carts into the MegaDuck](https://github.com/bbbbbr/gb_to_megaduck_cart_adapter/)
  - Alternate [sub board design](https://github.com/Raphael-Boichot/Megaduck-to-game-boy-camera-adapter) which has the cart sticking up instead of down

### Display mod / LCD Header info
- [Display adapter board by zwenergy](https://github.com/zwenergy/MegaDuck-GB-IPS-Adapter) for Game Boy DMG style display kits
- [Ruud van Falier's DMG IPS adapter mod](https://hackaday.io/project/191431-mega-duck-aka-cougarboy-ips-screen-mod)
  - [3D printable bracket for the DMG IPS display](https://www.thingiverse.com/thing:6590836)
- [Game Boy Pocket (MGB) to Mega Duck display adapter](/assets/Diagram_Game_Boy_Pocket_MGB_to_Mega_Duck_to_display_adapter.jpg)

### Laptop model Gamepad
- [Info for building a replacement Gamepad / "Mouse"](/docs/Quique_gamepad.md) for the MegaDuck Laptop model

### Serial Link Port
- The link port on the Mega Duck has the same pin order and signals as the Game Boy, but a different connector style (bare header).
- The serial control registers have the same address, control flags and behavior as a the Game Boy

With the use of a connector style adapter a Mega Duck and a Game Boy can exchange data over their link ports.
- [Breakout board for Game Boy style link port cable receptacle](https://www.tindie.com/products/vaguilar/link-port-breakout-board-gameboy-coloradvancesp/)

Diagram showing the link port <ins>receptacle</ins>*1 pinout when looking at the side of the console:

```
      Front of console
-----------------------------------
                                   |
--------      -----------------    |
 volume |    | CLK  SIN  VCC*2 |   |
 dial   |    | GND   -   SOUT  |   |
--------      -----------------    |
                                   |
-----------------------------------                                   
       Back of console

```
- 1: View and pinout is of the connector receptacle, *not* of the cable
- 2: For most uses the VCC pin should not be connected



### Cartridge Pinout
- [Mega Duck Cart Dumping](https://www.seanriddle.com/megaduck.html)
- Scans:
  - OEM (Pile Wonder) [Front](/assets/megaduck_cartridge_oem_1200dpi_front.jpg) / [Back](/assets/megaduck_cartridge_oem_1200dpi_back.jpg)
  - IG 32K  [Front](/assets/megaduck_cartridge_insidegadgets32k_1200dpi_front.jpg) / [Back](/assets/megaduck_cartridge_insidegadgets32k_1200dpi_back.jpg)

### AC Adapters
Handheld
  - 3.5 mm exterior, 1.35mm interior
  - 6 volts, centrer NEGATIVE polarity

Laptop
  - 3.5 mm exterior, 1.35mm interior
  - 9 volts, centrer POSITIVE polarity
  - [Example picture](/assets/megaduck_super_quique_laptop_universal_ac_adapter_9v.jpg)

### USB Video Streaming
- [MegaDuck Interceptor](https://github.com/bbbbbr/megaduck-interceptor) Modified firmware for the [GB Interceptor](https://github.com/Staacks/gbinterceptor) which allows it to work with a MegaDuck. The device streams emulated video from the console over USB. Requires [cart slot adapter](https://github.com/bbbbbr/gb_to_megaduck_cart_adapter/) for the device to connect to the MegaDuck.

### MBCs / Bank Switching

| Extension      | Informal # | Switchable ROM Bank   | Max  | ROM Bank Range | SRAM Bank | Max  | SRAM Bank Range | SRAM Reg Style |
| -------------- | ---------- | --------------------- | ---- | -------------- | --------- | ---- | --------------- | -------------- |
| `.duck`,`.bin` |            | fixed                 | 32K  |                | none      | 0    |                 |                |
| `.md0`         | `0xE0`     | 32K (`0x0000-0x7FFF`) | 512K | 0 - 15         | 8K        | 32K  | 0 - 3           | MD0            |
| `.md1`         | `0xE1`     | 32K (`0x0000-0x7FFF`) | 64K  | 0 - 1          | none      | 0    |                 |                |
| `.md2`         | `0xE2`     | 16K (`0x4000-0x7FFF`) | 256K | 1-3 or 1-7     | none      | 0    |                 |                |
| `.md20s`       | `0xE3`     | 16K (`0x4000-0x7FFF`) | 4MB  | 1 - 255        | 8K        | 32K  | 0 - 3           | MD0            |
| `.md25s`       | `0xE4`     | 16K (`0x4000-0x7FFF`) | 4MB  | 1 - 255        | 8K        | 128K | 0 - 15          | MBC5           |

#### MD0
  - Extension: `.md0`
  - Informal MBC: `0xE0`
  - Register: `0x1000`
    - ROM Bank: Write `0 - 15` in Lower Nibble (mask `0x0F`), switches full 32K ROM region
    - SRAM Bank: Write (`0 - 3`) in Upper Nibble (mask `0x30`), 8K banks at `0xA000 - 0xBFFF`, No SRAM enable
      - Note: SRAM is a secondary cart in memory cart slot
  - Games/Programs: Laptop System ROM, Bilder Lexikon, DataBank (requires SRAM cart)
  - Laptop Games: MegaDuck_Laptop_BilderLexikon.md0, MegaDuck_Laptop_DataBank.md0
  - System ROMs: MegaDuck_Laptop_SystemROM_German.md0, MegaDuck_Laptop_SystemROM_Spanish.md0
  - Games: Duck Duck Wordyl
  - Note: Delay of ~41 M-Cycles used (executed from WRAM) after writing bank switch before resuming execution in ROM. Unclear if required.

#### No MBC
  - Extension: `.duck`, `.bin`
  - 32K with NO switchable banks
  - No SRAM
  - Extension `.bin` is used for banked ROMs with some emulators
  - Games: Arctic Zone, Bomb Disposer, Magic Maze, Pile Wonder, Street Rider, The Brick Wall, Trap and Turn, Vex 

#### MD1
  - Extension: `.md1`
  - Informal MBC: `0xE1`
  - ROM Bank Register: `0xB000`, Write `0 - 1`, switches full 32K ROM region at (`0x0000 - 0x7FFF`) 
  - No SRAM
  - Games: Puppet Knight, Suleiman’s Treasure

#### MD2
  - Extension: `.md2`
  - Informal MBC: `0xE2`
  - ROM Bank Register: `0x0001`, Write `1 - 3` or `1 - 7`, switches upper 16K ROM at `0x4000 - 0x7FFF`
  - Fixed 16K lower bank 0 at `0x0000 - 0x3FFF`
  - No SRAM
  - Laptop Games: MegaDuck_Laptop_MusikModul.md2
  - Games: 2nd Space, Ant Soldiers, Armour Force, Beast Fighter, Black Forest Tale, Captain Knick Knack, Commin Five in One, Duck Adventures, Four in One, Magic Tower, Railway, Snake Roy, Worm Visitor, Zipball

#### MD20S
  - Like `MD2`, but with the MD0 SRAM memory cart plugged in to the laptop
  - Extension: `.md20s`
  - Informal MBC: `0xE3`
  - Additional Register:
    - SRAM Bank: `0x1000`, Write (`0 - 3`) in Upper Nibble (mask `0x30`), 8K banks at `0xA000 - 0xBFFF`, No SRAM enable
  - Games: QR-Paint, Workboy (rom patch)

#### MD25S
  - Like `MD2`, but with the MBC5 SRAM memory
  - Extension: `.md25s`
  - Informal MBC: `0xE4`
  - Additional Registers:
    - SRAM Bank: `0x4000`, Write (`0 - 15`) 8K banks at `0xA000 - 0xBFFF`
    - SRAM Enable: `0x0000`, Write `0x0A` to enable SRAM, other values to disable SRAM
  - Games: Pokemon Red/Blue (rom patch)   

MBC type per game is according to [Reddit](https://www.reddit.com/r/AnaloguePocket/comments/zgmwqh/question_about_the_mega_duck_core_and_rom_file/)

#### Implementation in emulators
Game Boy ROMs contain an embedded meta-data header which (usually) indicates the type of MBC (Memory Bank Controller) used. This allows emulators to automatically emulate the correct cart hardware (the Game Boy hardware itself ignores this and doesn't need it since the cart hardware is present). 

OEM Mega Duck ROMs lack this header which means that emulators have to use other methods to infer what type of cart MBC is required by a given ROM.

The main methods for selecting the right MegaDuck cart MBC:
- By File Extension (`.md1` = 32K banks, `.md2` = Upper 16K Banks, `.bin` = 32k no mbc)
  - Analogue Pocket OpenFPGA MegaDuck Core
- By hashes of the ROMs
  - MAME (partially)
- By emulating both MBC styles at the same time in case a game uses either. This works since the two MBCs use a different register address.
  - MAME (partially), MiSTer


# System ROMs
- Handheld Model: No System/Boot ROM
- CEFA Toys Super Quique Laptop Model (Spanish): [Partial disassembly of the System ROM](https://github.com/bbbbbr/megaduck-quique-disasm/)
- Hartung Super Junior Computer (German)



# Known Hardware/Software issues

### Laptop: RTC reset if WRAM modified at 0xDBFC-0xDBFE
For the Spanish laptop model games run from the ROM cart slot which modify WRAM at `0xDBFC-0xDBFE` will cause the System ROM to reset the RTC when it is (soft) powered back up. The reset RTC action appears to have been turned off in the German laptop model System ROM.

Details:
- The System ROM of the Spanish laptop model [checks WRAM](https://github.com/bbbbbr/megaduck-quique-disasm/blob/4f13e459170b4a1b644f43dd4ff3ad7f01eb1dd5/src/sysrom_bank_0_32k.asm#L241) (`0xDBFC-0xDBFE`) at startup for the sequence `0xAA, 0xE4, 0x55`. If the bytes found do not match the sequence then the System ROM will reset the RTC to power-on defaults (`January 1, 1994, 6th day, 00:00:00`).
- During first cold power-up from no battery/mains the RTC reset is normal and expected behavior since the RTC needs to be initialized due to lack of battery backup. Once the laptop has been turned on the RTC and WRAM remain powered (the power button is a soft power-on/off via the peripheral controller ASIC).
- It's common in games to zero out WRAM on startup (GBDK's crt0 does this) so that it is populated with known values. However any game which does this, or which uses that region of WRAM for it's own purpose will trigger the RTC reset.
- The workaround is to either not clear and use those values, or to restore them before the program stops running.


### Laptop: Crash on soft power-up if stack points to cart SRAM
The German and Spanish laptop model System ROMs get stuck in a boot crash if a game run from the ROM cart slot moved the stack pointer to the cart SRAM range. Typically this cannot be resolved with the soft power-off button (which often becomes unusable during the crash) and instead requires a hard power-off (remove batteries, unplug from mains and wait ~ 5-10 minutes for capacitors to sufficiently drain)

Details:
- The CPU does not reset the stack pointer when the Reset pin is strobed
- The soft power-off/on button does not appear to fully power down the CPU, but does seem to reset it during soft power-on
- The Mega Duck does not run a on-chip Boot ROM on power up and reset. This means once execution transfers to the user program after a reset, the stack pointer is not guaranteed to be at a known value (unlike the Game Boy where it's Boot ROM will set the stack pointer).
- After power up the laptop System ROMs are executed and do a `call` and later `ret` *before* setting up the stack pointer.
- So if this is a soft power-on and the stack pointer was previously moved to cart SRAM by a game (run from the ROM cart slot, such as the Mega Duck ROM hacked Wario Land), and there is no SRAM cart plugged into the RAM cart slot, then this will trigger the crash.
- A workaround is to plug a SRAM cart into the RAM cart slot before soft powering on the laptop (removing the ROM cart if it has cart SRAM)


# Porting from Game Boy to Mega Duck
Developing for the Mega Duck is mostly identical (cpu & integrated peripherals) to the Original Game Boy though it has a couple changes listed below.

Register and flag names will mostly follow those in the Game Boy dev `hardware.inc`, but may have some GBDK-isms.

Most of this research was done by others, I've added a small amount.

### Summary of Hardware changes versus the Game Boy:

Physical / Hardware:
  - Different cartridge pinout / connector
  - Different serial link port connector shape

Programming:
 - No Boot ROM
 - Cartridge Boot Logo: not present on Mega Duck
 - Cartridge Header data: not present on Mega Duck
   - Checksum header: not present on Mega Duck. **Do not apply checksum to ROM** after building as on the Game Boy
 - Program Entry Point: `0x0000` (on Game Boy: `0x0100` )
 - Initial registers
   - Handheld Models: (`AF, BC, DE, HL, SP`) are random at startup (due to lack of boot rom) with some affinity toward `0xFFFF` / `0x0000`
   - Laptop Model: Based on System ROM design (no stack init before first call/ret) it appears SP is NOT `0x0000` at power-on
     - Possibly it's something like 0xFFFE or lower which would allow pushing and popping the stack before init without a resulting crash
 - Serial control
   - Laptop Mode: Some Game Boy emulators do not support triggering SC to send **before** loading the send value into SB, however this is a design pattern that the Laptop System ROM uses to interface with the hardware. So it needs to be implemented to more closely follow the hardware (same for Game Boy).
   - For Super Junior SameDuck it is implemented as follows: Writing 0x81 to SC -> Resets serial master clock=low, Does *NOT* clock the first bit immediately. Instead waits for serial_master_clock to complete a full low->hi->low transition before the first bit gets clocked on negative edge.
 - Display registers address and flag definitions: Some changed (details below)
 - VRAM data:
   - The user program should clear it before use.
   - For Handhelds: since a boot ROM does not run on startup it means Tile Map and Pattern data are not cleared and will have (consistent) random data.
    - For Laptop models: The System ROM will not clear VRAM before launching a user program from the system menu. The font patterns left in VRAM on program startup can be used to tell the difference between the Super Quique (Spanish) and Super Junior (German) laptop models. See [example code](https://github.com/bbbbbr/megaduck_laptop_gbdk_examples/blob/main/megaduck_keyboard/src/megaduck_model.c).
  - Audio registers address and flag definitions: Some changed (details below)
  - Different MBC bank switching register addresses than Game Boy MBCs

Laptop:
  - Built-in System ROM
  - Additional Cart Slot for add-on Memory Card (access not yet documented)
  - Peripherals attached via Serial/Link port
    - Keyboard + Piano Keys
    - RTC
    - Cart
    - Detached Gamepad
    - Mechanism to launch cartridges in the Cart Slot
    - External communication port for the printer (type not yet documented)

### Sound Register Value/Data Changes
These changes should be kept in mind when porting Sound Effects and Music Drivers written for the Game Boy.

1. Registers `NR12, NR22, NR42, and NR43` have their contents nybble swapped.
    - To maintain compatibility with the Game Boy the value to write (or the value read) can be converted this way: `((uint8_t)(value << 4) | (uint8_t)(value >> 4))`
2. Register `NR32` has the volume bit values changed.
    - `Game Boy:  Bits:6..5 : 00 = mute, 01 = 100%, 10 = 50%, 11 = 25%`
    - `Mega Duck: Bits:6..5 : 00 = mute, 01 = 25%,  10 = 50%, 11 = 100%`
    - To maintain compatibility witht he Game Boy the value to write (or the value read) can be converted this way: `(((~(uint8_t)value) + (uint8_t)0x20u) & (uint8_t)0x60u)`

### Sound Register Changes Table
- `Addr Change` means deviation from the expected linear incrementing register address order per sound channel that the Game Boy registers follow. The shuffled order on the Mega Duck can break assumptions in Game Boy sound drivers which attempt to write each channel as a sequential block using an incrementing register pointer.

| Reg  | Alt Name   | Game Boy | Mega Duck | Data Change        | Addr Change |
| ---- | ---------- | -------- | --------- | ------------------ | ----------- |
| NR10 | rAUD1SWEEP | 0xFF10   | 0xFF20    |                    |             |
| NR11 | rAUD1LEN   | 0xFF11   | 0xFF22    |                    | Addr +1     |
| NR12 | rAUD1ENV   | 0xFF12   | 0xFF21    | nybble swap        | Addr -1     |
| NR13 | rAUD1LOW   | 0xFF13   | 0xFF23    |                    |             |
| NR14 | rAUD1HIGH  | 0xFF14   | 0xFF24    |                    |             |
|      |            |          |           |                    |             |
| NR21 | rAUD2LEN   | 0xFF16   | 0xFF25    |                    | Addr -1     |
| NR22 | rAUD2ENV   | 0xFF17   | 0xFF27    | nybble swap        |             |
| NR23 | rAUD2LOW   | 0xFF18   | 0xFF28    |                    |             |
| NR24 | rAUD2HIGH  | 0xFF19   | 0xFF29    |                    |             |
|      |            |          |           |                    |             |
| NR30 | rAUD3ENA   | 0xFF1A   | 0xFF2A    |                    |             |
| NR31 | rAUD3LEN   | 0xFF1B   | 0xFF2B    |                    |             |
| NR32 | rAUD3LEVEL | 0xFF1C   | 0xFF2C    | volume bit swizzle |             |
| NR33 | rAUD3LOW   | 0xFF1D   | 0xFF2E    |                    | Addr +1     |
| NR34 | rAUD3HIGH  | 0xFF1E   | 0xFF2D    |                    | Addr -1     |
|      |            |          |           |                    |             |
| NR41 | rAUD4LEN   | 0xFF20   | 0xFF40    |                    |             |
| NR42 | rAUD4ENV   | 0xFF21   | 0xFF42    | nybble swap        | Addr +1     |
| NR43 | rAUD4POLY  | 0xFF22   | 0xFF41    | nybble swap        | Addr -1     |
| NR44 | rAUD4GO    | 0xFF23   | 0xFF43    |                    |             |
|      |            |          |           |                    |             |
| NR50 | rAUDVOL    | 0xFF24   | 0xFF44    |                    |             |
| NR51 | rAUDTERM   | 0xFF25   | 0xFF46    |                    | Addr +1     |
| NR52 | rAUDENA    | 0xFF26   | 0xFF45    |                    | Addr +1     |


### Graphics Register Bit Flag Changes

| LCDC Flag       | Game Boy | Mega Duck |        | Purpose                                          |
| --------------- | -------- | --------- | ------ | ------------------------------------------------ |
| LCDCF_B_ON      | .7       | .7        | (same) | Bit for LCD On/Off Select                        |
| LCDCF_B_WIN9C00 | .6       | .3        |        | Bit for Window Tile Map Region Select            |
| LCDCF_B_WINON   | .5       | .5        | (same) | Bit for Window Display On/Off Control            |
| LCDCF_B_BG8000  | .4       | .4        | (same) | Bit for BG & Window Tile Data Region Select      |
| LCDCF_B_BG9C00  | .3       | .2        |        | Bit for BG Tile Map Region Select                |
| LCDCF_B_OBJ16   | .2       | .1        |        | Bit for Sprites Size Select                      |
| LCDCF_B_OBJON   | .1       | .0        |        | Bit for Sprites Display Visible/Hidden Select    |
| LCDCF_B_BGON    | .0       | .6        |        | Bit for Background Display Visible Hidden Select |

### Graphics Register Address Changes

| Register | Game Boy | Mega Duck |
| -------- | -------- | --------- |
| LCDC     | 0xFF40   | 0xFF10    |
| STAT     | 0xFF41   | 0xFF11    |
| SCY      | 0xFF42   | 0xFF12    |
| SCX      | 0xFF43   | 0xFF13    |
| LY       | 0xFF44   | 0xFF18    |
| LYC      | 0xFF45   | 0xFF19    |
| DMA      | 0xFF46   | 0xFF1A    |
| BGP      | 0xFF47   | 0xFF1B    |
| OBP0     | 0xFF48   | 0xFF14    |
| OBP1     | 0xFF49   | 0xFF15    |
| WY       | 0xFF4A   | 0xFF16    |
| WX       | 0xFF4B   | 0xFF17    |

