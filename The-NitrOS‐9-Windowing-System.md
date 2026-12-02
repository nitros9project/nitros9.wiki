# The NitrOS-9 Windowing System

Reference documentation for device and overlay windows, graphics commands, and text control sequences.

[Documentation home](Home) · [User guide](The-NitrOS‐9-User-Guide) · [System programmer’s guide](The-NitrOS‐9-System-Programmers-Guide)

## Contents

- [Chapter 1: Types of OS-9 Windows](#chapter-1)
- [Chapter 2: Commands and parameters](#chapter-2)
- [Chapter 3: General commands](#chapter-3)
- [Chapter 4: Drawing commands](#chapter-4)
- [Chapter 5: Text commands](#chapter-5)

## Command index

**General commands:** [Bcolor](#command-bcolor) · [BoldSW](#command-boldsw) · [Border](#command-border) · [CWArea](#command-cwarea) · [DefColr](#command-defcolr) · [DfnGPBuf](#command-dfngpbuf) · [DWEnd](#command-dwend) · [DWProtSW](#command-dwprotsw) · [DWSet](#command-dwset) · [Fcolor](#command-fcolor) · [Font](#command-font) · [GCSet](#command-gcset) · [GetBlk](#command-getblk) · [GPLoad](#command-gpload) · [KilBuf](#command-kilbuf) · [Lset](#command-lset) · [OWEnd](#command-owend) · [OWSet](#command-owset) · [Palette](#command-palette) · [PropSw](#command-propsw) · [Pset](#command-pset) · [PutBlk](#command-putblk) · [ScaleSw](#command-scalesw) · [Select](#command-select) · [TCharSW](#command-tcharsw)

**Drawing commands:** [Arc3P](#command-arc3p) · [Bar](#command-bar) · [Rbar](#command-rbar) · [BOX](#command-box) · [RBOX](#command-rbox) · [Circle](#command-circle) · [Ellipse](#command-ellipse) · [FFill](#command-ffill) · [Line](#command-line) · [RLine](#command-rline) · [LineM](#command-linem) · [RLineM](#command-rlinem) · [Point](#command-point) · [RPoint](#command-rpoint) · [PutGC](#command-putgc) · [SetDPtr](#command-setdptr) · [RSetDPtr](#command-rsetdptr)

[Text control codes](#chapter-5) · [Parameter abbreviations](#parameters)

<a id="chapter-1"></a>

## Chapter 1: Types of OS-9 Windows

[Back to contents](#contents)

### Types of OS-9 Windows

Unlike many operating systems, OS-9 has a built-in windows program. This driver, the Windowing System, lets you lay one or more smaller screen displays, called windows, on your screen display.

With these windows, you can perform several tasks at the same time. For example, suppose you are writing a business letter using a word processor in one window. You can go to a spread sheet program in another window, get a price quote you need, return to the word processor, and include the price in the letter.

The Windowing System allows as many windows as your computer's memory can support, with a maximum of 32 at one time.

In OS-9, there are two types of windows: device and overlay.

### Device Windows
A device window is one that can run a program or utility. This is the type of window you would use in the word processor/spreadsheet example given above. Each device window acts as an individual terminal.

The device windows are designated as devices /wl - /w7. You open a device window as you do any other OS-9 device. You tell OS-9 the window's parameters including whether the window is for text or graphics. If you want to run a process in the window, you can start an execution environment, such as a shell, on the window. (See "Opening a Device Window," later in this chapter, and the DWSet command in Chapter 3 . )

**Note:** If you want only to send output to the device window without running a process in the window, do not start a shell on the window.

Device windows cannot overlay each other, and their boundaries cannot overlap.

### Overlay Windows

An overlay window is a window that you open on top of a device window. (You can place overlay windows over other overlay windows, but there must always be a device window at the bottom of the stack.) The purpose of overlay windows is to display computer dialog. You cannot fork a shell to an overlay window; however, you can run a shell in an overlay window. Overlay windows assume the screen type of the device windows they overlay.

### Opening a Device Window

To open a device window, follow these steps. Press **Enter** after each command.

1. Allocate memory for the window with `iniz`:

   ```text
   iniz /wnumber
   ```

   Replace `number` with the device window number (1–7). If you do not specify a number, OS-9 uses the next available device window. If you omit `iniz`, memory is allocated dynamically as needed.

2. Send an escape sequence defining the screen type, size, and colors. For example, use either:

   ```text
   wcreate -5= 2 20 10 40 10 01 00 00
   ```

   or:

   ```text
   display 1b 20 02 14 0a 28 0a 01 00 00
   ```

   These send a DWSet sequence for the next available window. `wcreate` accepts decimal values; `display` requires hexadecimal values. To address a particular device, redirect the command:

   ```text
   wcreate -5= 2 20 10 40 10 01 00 00 >/w2
   ```

   The `wcreate` parameters in this example are:

| Parameter | Value | Meaning |
| --- | --- | --- |
| Screen type | 2 | 80 × 24, text only |
| Starting column | 20 | Character/column 20 |
| Starting row | 10 | Line/row 10 |
| Width | 40 | 40 characters |
| Height | 10 | 10 lines |
| Foreground | 01 | Blue |
| Background | 00 | White |
| Border | 00 | White |

If no escape sequence is sent, OS-9 uses the defaults in the window descriptors:

| Window | Screen type (characters/line) | Starting position (horizontal, vertical) | Size (columns, rows) |
| --- | --- | --- | --- |
| 1 | 40 (text) | 0, 0 | 27, 11 |
| 2 | 40 (text) | 28, 0 | 12, 11 |
| 3 | 40 (text) | 0, 12 | 40, 12 |
| 4 | 80 (text) | 0, 0 | 60, 11 |
| 5 | 80 (text) | 60, 0 | 19, 11 |
| 6 | 80 (text) | 80, 0 | 80, 12 |
| 7 | 80 (text) | 0, 0 | 80, 24 |

3. Fork a shell to the window:

   ```text
   shell i=/wnumber&
   ```

   Replace `number` with the number used in `iniz` or `wcreate`. The `i=` parameter creates an immortal shell, protecting the window and shell from being destroyed if you accidentally exit with **Ctrl+Break**. If you omit `i=`, the shell is forked to the next available device window.

You now have a window that can run its own tasks. Information displayed in that window is automatically scaled to the window's size.

### Opening an Overlay Window
To open an overlay window, use the Overlay Window Set function. (See OWSet in Chapter 3, "General Commands.")

<a id="chapter-2"></a>

## Chapter 2: Commands and parameters

[Back to contents](#contents)

### Overview of Commands and Parameters

The windowing commands are divided among three chapters, based on their functions.

Chapter 3 describes the general commands. These commands let you create windows and buffers, access buffers, set switches, and maintain the window environment.

Chapter 4 describes the drawing commands. Besides letting you draw all kinds of images (circles, ellipses, arcs, and boxes, to name a few), these commands also enable you to color areas or to fill them with patterns.

Chapter 5 describes the text commands. Use these commands to manipulate the text cursor and the text attributes. Text commands operate on hardware text screens (Screen Types 1 and 2) and graphics windows if a font is selected.

Each command description lists the command's name, code, and parameters. To call a Windowing System command using OS-9's display command, type display, followed by the command code and the values you want to supply for the parameters.

### Parameters
The following is a complete list of the parameter abbreviations used in Chapters 3, 4, and 5. All parameters represent a single byte of information.

| Parameter | Description |
| --- | --- |
| HBX | High-order byte of x value |
| LBX | Low-order byte of x value |
| HBY | High-order byte of y value |
| LBY | Low-order byte of y value |
| HBXo | High-order byte of x offset (relative) |
| LBXo | Low-order byte of x offset (relative) |
| HBYo | High-order byte of y offset (relative) |
| LBYo | Low-order byte of y offset (relative) |
| HBR | High-order byte of radius |
| LBR | Low-order byte of radius |
| HBL | High-order byte of length |
| LBL | Low-order byte of length |
| HSX | High-order byte of size in x direction |
| LSX | Low-order byte of size in x direction |
| HSY | High-order byte of size in y direction |
| LSY | Low-order byte of size in y direction |
| HBRx | High-order byte of radius in x direction |
| LBRx | Low-order byte of radius in x direction |
| GRP | GET/PUT buffer group number (1–254) |
| BFN | GET/PUT buffer number (1–255) |
| LCD | Logic code number |
| PRN | Palette register number (0–15, wraps mod 15) |
| CTN | Color table number (0–63, wraps mod 64) |
| FNM | Font number |
| CPX | Character position x (0–xmax) |
| CPY | Character position y (0–ymax) |
| STY | Screen type |
| SVS | Save switch (0 = no save; 1 = save area under overlay) |
| SZX | Size in x (columns) |
| SZY | Size in y (rows) |
| XDR | Dimension ratio x |
| YDR | Dimension ratio y |
| BSW | Binary switch (0 = off; 1 = on) |

The dimension ratio is YDR/XDR.

<a id="chapter-3"></a>

## Chapter 3: General commands

[Back to contents](#contents)

### General Commands

The general commands let you set up and customize windows. They also let you set up and access image buffers and select colors for the screen.

<a id="command-bcolor"></a>

### Bcolor — Background Color

**Function:** Lets you choose a color palette register to use as the background color. See the Palette command for setting up the actual colors.

**Code:** `1B 33`

**Parameters:** PRN

<a id="command-boldsw"></a>

### BoldSW — Bold Switch

**Function:** Enables or disables boldfacing for text on graphics screens. If boldface is on, the screen displays subsequent characters in bold. If boldface is off, the screen displays subsequent characters in the regular font.

**Code:** `1B 3D`

**Parameters:** BSW (= switch ) 00 = off (Default) 01 = on

**Notes:**

- You can use BoldSw with any font.
- Boldface is not supported on hardware text screens (Screen Types 1 and 2).

<a id="command-border"></a>

### Border — Screen Color

**Function:** Lets you change the palette register used for the screen border. See the Palette command for setting up the actual colors.

**Code:** `1B 34`

**Parameters:** PRN

**Notes:**

- You set the border by selecting a palette register to use for the border register. When the actual color is changed in the palette register selected by the command, the color of the screen border changes to the new color. In general, the border register usually matches the background palette register.

<a id="command-cwarea"></a>

### CWArea — Change Working Area

**Function:** Lets you alter the working area of the window. Normally, the system uses this call for high-level windowing, but you can use it to restrict output to a smaller area of the window.

**Code:** `1B 25`

**Parameters:** CPX CPY SZX SZY

**Notes:**

- You cannot change a window's working area to be larger than the predefined-area of the window as set by DWSet or OWSet.
- All drawing and window updating commands are done on the current working area of a window. The working area defaults to the entire size of the window.
- Scaling, when in use, is also performed relative to the current working area of a window.
- The CWArea command allows users to restrict the working area of a window to smaller than
the full window size. Functions which might be done by opening a non-saved overlay window to draw or clear an image and then closing the overlay can be accomplished by using this command to shorten execution time where an actual overlay window is not needed.

<a id="command-defcolr"></a>

### DefColr — Default Color

**Function:** Sets the palette registers back to their default values. The actual values of the palette registers depend on the type of monitor you are using. (See montype in OS-9 Level Two Commands.)

**Code:** `1B 30`

**Parameters:** None

**Notes:**

- The default color definitions apply only to high-resolution graphics and text displays.
- The system sets the palette registers to a proper compatibility mode when switching to screens using the older VDG emulation modes. See the table below:

#### Window System VDG-Compatible Modes

| Palette registers | Color | VDG code | Color | VDG code | Color |
| --- | --- | --- | --- | --- | --- |
| 00 & 08 | White | 00 | Green | 08 | Black |
| 01 & 09 | Blue | 01 | Yellow | 09 | Green |
| 02 & 10 | Black | 02 | Blue | 0A | Black |
| 03 & 11 | Green | 03 | Red | 0B | Buff |
| 04 & 12 | Red | 04 | Buff | 0C | Black |
| 05 & 13 | Yellow | 05 | Cyan | 0D | Green |
| 06 & 14 | Magenta | 06 | Magenta | 0E | Black |
| 07 & 15 | Cyan | 07 | Orange | 0F | Orange |

- The SetStat call lets you change the default color palette definition when using the windowing system. Default colors in the VDG-Compatible Mode cannot be changed. See the OS-9 Level Two Technical Reference manual for information on SetStat.

- The system's default colors are used whenever you create a new window.

<a id="command-dfngpbuf"></a>

### DfnGPBuf — Define GET/PUT Buffer

**Function:** Lets you define the size of the GET/PUT buffers for the system. Once you allocate a GET/PUT buffer, it remains allocated until you use the Ki1Buf command to delete it.

OS-9 allocates memory for GET/PUT buffers in 8K blocks that are then divided into the different GET/PUT buffers. Buffers are divided into buffer groups. Therefore, all commands dealing with GET/PUT buffers must specify both a group number and a buffer number within that group.

**Code:** `1B 29`

**Parameters:** GRP BFN HBL LBL

**Technical:** The buffer usage map is as follows:

| Group number | Buffer number¹ | Use |
| --- | --- | --- |
| 0 | 1–255 | Internal use only (returns errors) |
| 1–199 | 1–255 | General use by applications² |
| 200–254 | 1–255 | Reserved (Microware use only)³ |
| 255 | 1–255 | Internal use only (returns errors) |

1. Buffer Number 0 is invalid and cannot be used.
2. The application program should request its user ID via the GetID system call
to use as its group number for buffer allocation.
3. The standard group numbers are defined as follows:

Note - The names, buffer groups, and buffer numbers are defined in the assembly definition file The decimal number you use to call these are in parentheses next to the name. For example, to select the Arrow pointer, Grp-Ptr and Ptr-Arr, you use 202,1 as the group/buffer - number.

| Group / buffer | Description |
| --- | --- |
| Grp-Fnt (200) | Font group for system fonts |
| Fnt-S8x8 (1) | Standard 8×8 font |
| Fnt_S6x8 (2) | Standard 6×8 font |
| Fnt-G8x8 (3) | Standard graphics font |
| Grp-Clip (201) | Clipboarding group (for Multiview) |
| Grp_Ptr (202) | Graphics cursor (pointer) group |
| Ptr_Arr (1) | Arrow pointer (hp = 0,0) |
| Ptr-Pen (2) | Pencil pointer (hp = 0,0) |
| Ptr_LCH (3) | Large crosshair pointer (hp = 7,7) |
| Ptr_Slp (4) | Sleep indicator (hourglass) |
| Ptr_Ill (5) | Illegal indicator |
| Ptr-Txt (6) | Text pointer (hp = 3,3) |
| Ptr_SCH (7) | Small crosshair pointer (hp = 3,3) |

The standard fonts are in `SYS/StdFonts`.

hp=hit point, the coordinates of the actual point on the object at which the cursor should be centered. The standard pointers are in the file SYS/StdPtrs.

| Group / buffer | Description |
| --- | --- |
| Grp-Pat2 (203) | Two-color patterns |
| Grp_Pat4 (204) | Four-color patterns |
| Grp_Pat6 (205) | Sixteen-color patterns |
| Pat_Dot (1) | Dot pattern |
| Pat_Vrt (2) | Vertical line pattern |
| Pat_Hrz (3) | Horizontal line pattern |
| Pat_XHtc (4) | Crosshatch pattern |
| Pat_LSnt (5) | Left-slanted lines |
| Pat_RSnt (6) | Right-slanted lines |
| Pat_SDot (7) | Small dot pattern |
| Pat_BDot (8) | Large dot pattern |

Each pattern is found within each of the pattern groups.

**Standard patterns are in the files**
SYS/StdPats_2, SYS/StdPats_4, and SYS/StdPats_16.

All files have GPLoad commands imbedded in file, along with the data. To load fonts, pointers, or patterns, simply merge them to any window device: For example: merge SYS/StdFonts ENTER sends the standard font to standard output which may be redirected to another device if the current output device is not a window device (such as when term is a VDG screen).

You only need to load fonts once for the entire system. Once a Get/Put buffer is loaded, it is available to all devices and processes in the system.

<a id="command-dwend"></a>

### DWEnd — Device Window End

**Function:** Ends a current device window. DWEnd closes the display window. If the window was the last device window on the screen, DWEnd also deallocates the memory used by the window. If the window is an interactive window, OS-9 automatically switches you to a new device window, if one is available.

**Code:** `1B 24`

**Parameters:** None

**Notes:**

- DWEnd is only needed for windows that have been attached via the iniz utility or the I$Attach
system call. Non-attached windows have an implied DWEnd command that is executed when
you close the path.

<a id="command-dwprotsw"></a>

### DWProtSW — Device Window Protect Switch

**Function:** Disables and enables device window protection. By default, device windows are protected so that you cannot overlay them with other device windows. This type of protection helps avoid the possibility of destroying the contents of either or both windows.

**Code:** `1B 36`

**Parameters:** BSW

BSW = switch 00=off 01 = on (Default)

**Notes:**

- We recommend that you not turn off device window protection. If you do, however, use extreme discretion because you might destroy the contents of the windows. OS-9 does not return an error if you request that a new window be placed over an area of the screen which is already in use by an unprotected window.

<a id="command-dwset"></a>

### DWSet — Device Window Set

**Function:** Lets you define a window's size and location on the physical screen. Use DWSet after opening a path to a device window.

**Code:** `1B 20`

**Parameters:** STY CPX CPY SZX SZY PRN1 PRN2 PRN3

PRN 1 = Foreground PRN2 = Background PRN3 = Border (if STY 1)

**Notes:**

- The iniz and display commands open paths to the device window.
- When using DWSet in a program, you must first open the device.
- Output to a new window is ignored until OS-9 receives a DWSet command, unless defaults are
present in the device descriptor (/wl-/w7). If defaults are present in the device descriptors, OS-9 automatically executes DWSet, using those defaults.
- When OS-9 receives the DWSet, it allocates memory for the window, and clears the window to
the current background color. If the standard font is already in memory, OS-9 assigns it as the default font. If the standard font is not in memory, you must execute a font set (Font) command after loading the fonts to produce text output on a graphics window.
- Use the Screen Type code (STY) to define the resolution and color mode of the new screen. If
the screen type code is zero, OS-9 opens the window on the process's currently selected screen. If the code is 01, OS-9 opens the window on the currently displayed screen. If the code is non-zero, OS-9 allocates a new screen for the window. The following describes the acceptable screen types:

| Code | Screen size | Colors | Memory (bytes) | Type |
| --- | --- | --- | --- | --- |
| FF | Current displayed screen¹ | — | — | — |
| 00 | Process’s current screen | — | — | — |
| 01 | 40 × 24 | 8 & 8 | 2000 | Text |
| 02 | 80 × 24 | 8 & 8 | 4000 | Text |
| 05 | 640 × 192 | 2 | 16000 | Graphics |
| 06 | 320 × 192 | 4 | 16000 | Graphics |
| 07 | 640 × 192 | 4 | 32000 | Graphics |
| 08 | 320 × 192 | 16 | 32000 | Graphics |

1. Use the Current Displayed Screen option only in procedure files to display several windows on the same physical screen. All programs should operate on that process's current screen.
The location of the window on the physical screen is determined by the diagonal line defined by: (CPX,CPY) and (CPX + SZX, CPY + SZY). The foreground, background, and border register numbers (PRN1, PRN2, and PRN3) define the palette registers used for the foreground and background colors. See the Palette command in this chapter for more information.

When an implicit or explicit DWSet command is done on a window, the window automatically clears to the background color.

All windows on the screen must be of the same type (either text or graphics).

Values in the palette register affect all windows on the screen. However, you can choose which register to use for foreground and background for each window. That is, OS-9 maintains palette registers and border register numbers for the entire screen and foreground and background registers numbers for each individual window.

OS-9 deallocates memory for a screen when you terminate the last window on that screen.

<a id="command-fcolor"></a>

### Fcolor — Foreground Color

**Function:** Lets you select a color palette register for the foreground color. See the Palette command for setting the actual colors.

**Code:** `1B 32`

**Parameters:** PRN

<a id="command-font"></a>

### Font — Select Font

**Function:** Lets you select/change the current font. Before you can use this command, the font must be loaded into the specified GET/PUT group and buffer (using GPLoad). See the GPLoad command for information on loading font buffers.

**Code:** `1B 3A`

**Parameters:** GRP BFN

**Notes:**

- You can select proportional spacing for the font by using PropSw.
- All font data is a 2-color bit map of the font.
- Each character in the font data consists of 8 bytes of data. The first byte defines the top scan
line, the second byte defines the second scan line, and so on. The high-order bit of each byte defines the first pixel of the scan line, the next bit defines the next pixel, and so on. For example, the letter "A" would be represented like this:

| Byte (hexadecimal) | Pixel representation |
| --- | --- |
| `10` | `...#....` |
| `28` | `..#.#...` |
| `44` | `.#...#..` |
| `44` | `.#...#..` |
| `7C` | `.#####..` |
| `44` | `.#...#..` |
| `44` | `.#...#..` |
| `00` | `........` |

Note that 6x8 fonts ignore the last 2 bits per byte.

The fonts are ordered with characters in the following ranges:

| Character range | Contents |
| --- | --- |
| `$00–$1F` | International characters (see mapping below) |
| `$20–$7F` | Standard ASCII characters |

International characters or any characters in the font below character $20 (hex) are printed according to the following table:

| Position in font | Character / character-code transcription |
| --- | --- |
| `$00` | a $C1 A $E1 |
| `$01` | b $C2 B $E2 |
| `$02` | c $C3 C $E3 |
| `$03` | d $C4 D $E4 |
| `$04` | e $C5 E $E5 |
| `$05` | f $C6 F $E6 |
| `$06` | a $C7 G $E7 |
| `$07` | $C8 H $E8 |
| `$08` | a $C9 I $E9 |
| `$09` | a $CA J $EA |
| `$0A` | a $CB K $EB |
| `$0B` | i $CC L $EC |
| `$0C` | i $CD M $ED |
| `$0D` | 13 $CE N $EE |
| `$0E` | A $CF O $EF |
| `$0F` | _ $DO P $FO |
| `$10` | o $D1 0 $F1 |
| `$11` | ae $D2 R $F2 |
| `$12` | lE $D3 S $F3 |
| `$13` | 6 $D4 T $F4 |
| `$14` | 0 $D5 U $F5 |
| `$15` | 0 $D6 V $F6 |
| `$16` | a $D7 W $F7 |
| `$17` | a $D8 x $F8 |
| `$18` | 0 $D9 y $F9 |
| `$19` | 0 $DA _z $FA |
| `$1A` | 0 $AA $BA |
| `$1B` | § $AB $BB |
| `$1C` | E $AC $BC |
| `$1D` | ± $AD $BD |
| `$1E` | ° $AE $BE |
| `$1F` | f $AF $BF |

*The historical transcription above contains ambiguous character glyphs; they are retained rather than guessed.*

<a id="command-gcset"></a>

### GCSet — Graphics Cursor Set

**Function:** Creates a GET/PUT buffer for defining the graphics cursor that the system displays. You must use GCSet to display a graphic cursor.

**Code:** `1B 39`

**Parameters:** GRP BFN

**Notes:**

- To turn off the graphics cursor specify GRP as 00.
- A system standard buffer or a user-defined buffer can be used for the graphics cursor.

<a id="command-getblk"></a>

### GetBlk — Get Block

**Function:** Saves an area of the screen to a GET/PUT buffer. Once the block is saved, you can put it back in its original location or in another on the screen, using the PutBlk command.

**Code:** `1B 2C`

**Parameters:** GRP BFN HBX LBX HBY LBY HSX LSX HSY LSY

HBX/LBX = x-location of block (upper left corner) HBY/LBX = y-location of block HSX/LSX = x-dimension of block HSY/LSY = y-dimension of block

**Notes:** The GET/PUT buffer maintains information on the size of the block stored in the buffer so that the PutBlk command works more automatically.

If the GET/PUT buffer is not already defined, GetBlk creates it. If the buffer is defined, the data must be equal to or smaller than the original size of the buffer.

<a id="command-gpload"></a>

### GPLoad — GET/PUT Buffer Load

**Function:** Preloads GET/PUT buffers with images that you can move to the screen later, using PutBlk.

If the GET/PUT buffer is not already created, GPLoad creates it.

If the buffer was previously created, the size of the passed data must be equal to or smaller than the original size of the buffer. Otherwise, GPLoad truncates the data to the size of the buffer.

**Code:** `1B 2B`

**Parameters:** GRP BFN STY HSX LSX HSY LSY HBL LBL (Data...)

STY = format HSX/LSX = x-dimension of stored block HSY/LSY = y-dimension of stored block HBL/LBL = number of bytes in data

**Notes:**

- Buffers are maintained in a linked list system.
- Buffers to be used most should be allocated last to minimize the search time in
finding the buffers.
- When loading a Font GET/PUT Buffer, the parameters are as follows:

GRP BFN STY HSX LSX HSY LSY HBL LBL (Data...) GRP = 254 STY = 5 HSX/LSX = x-dimension size of Font 6 or 8 HSY/LSY = y-dimension size of Font 8 HBL/LBL = size of first data (not including this header information)

See the Font command for more information on font data.

<a id="command-kilbuf"></a>

### KilBuf — Kill GET/PUT Buffer

**Function:** Deallocates the buffer specified by the group and buffer number. To deallocate the entire group of buffers, set the buffer number to 0.

**Code:** `1B 2A`

**Parameters:** GRP BFN

**Notes:**

- Ki1Buf returns memory used by the buffer to a free list. When an entire block of memory has been put on the free list, the block is returned to the system.

<a id="command-lset"></a>

### Lset — Logic Set

**Function:** Lets you create special effects by specifying the type of logic used when storing data, which represents an image, to memory. The specified logic code is used by all draw commands until you either choose a new logic or turn off the logic operation. To turn off the logic function, set the logic code to 00.

**Code:** `1B 2F`

**Parameters:** LCN

| LCN | Operation |
| --- | --- |
| 00 | No logic code; store new data on screen |
| 01 | AND new data with data on screen |
| 02 | OR new data with data on screen |
| 03 | XOR new data with data on screen |

**Notes:**

- The following tables summarize logic operations in bit manipulations:

| First operand | Second operand | AND | OR | XOR |
| --- | --- | --- | --- | --- |
| 1 | 1 | 1 | 1 | 0 |
| 1 | 0 | 0 | 1 | 1 |
| 0 | 1 | 0 | 1 | 1 |
| 0 | 0 | 0 | 0 | 0 |

Data items are represented as palette register numbers in memory. Since logic is performed on the palette register number and not the colors in the registers, you should choose colors for palette registers carefully so that you obtain the desired results. You may want to choose the colors for the palette registers so that LSet appears to and, or, and xor the colors rather than the register numbers. For example:

| Palette register | Color | Alternative order |
| --- | --- | --- |
| 0 | White | Black |
| 1 | Blue | Blue |
| 2 | Black | Green |
| 3 | Green | White |

<a id="command-owend"></a>

### OWEnd — Overlay Window End

**Function:** Ends a current overlay window. OWEnd closes the overlay window and deallocates memory used by the window. If you opened the window with a save switch value of hexadecimal 01, OS-9 restores the area under the window. If you did not, OS-9 does not restore the area and any further output is sent to the next lower overlay window or to the device window, if no overlay window exists.

**Code:** `1B 23`

**Parameters:** None

<a id="command-owset"></a>

### OWSet — Overlay Window Set

**Function:** Use OWSet to create an overlay window on an existing device window. OS-9 reconfigures current device window paths to use a new area of the screen as the current logical device window.

**Code:** `1B 22`

**Parameters:** SVS CPX CPY SZX SZY PRN1 PRN2

SVS = save switch 00 = Do not save area overlayed 01 = Save area overlayed and restore at close PRN1 = background palette register PRN2 = foreground palette register

**Notes:**

- If you set SVS to zero, any writes to the new overlay window destroy the area under the window. You might want to set SVS to zero if your system is already using most of its available memory. You might also set SVS to zero whenever it takes relatively little time to redraw the area under the overlay window once it is closed.
- If you have ample memory, specify SVS as 1. Doing this causes the system to save the area under the new overlay window. The system restores the area when you terminate the new overlay window. (See OWEnd.)

The size of the overlay window is specified in standard characters. Use the same resolution (number of characters) as the device window that will reside beneath the overlay window. Have your program determine the original size of the device window at startup (using the SS.ScSiz GETSTAT call), if the device window does not cover the entire screen. See the OS-9 Level Two Technical Reference manual for information on the SS.ScSiz GETSTAT call.

Overlay windows can be created on top of other overlay windows; however, you can only write to the top most window. Overlay windows are "stacked" on top of each other logically. To get back down to a given overlay, you must close (OWEnd) any overlay windows that reside on top of the desired overlay window.

Stacked overlay windows do not need to reside directly on top of underlying overlay windows. However, all overlay windows must reside within the boundaries of the underlying device window.

<a id="command-palette"></a>

### Palette — Change Palette

**Function:** Lets you change the color associated with each of the 16 palette registers.

**Code:** `1B 31`

**Parameters:** PRN CTN

**Notes:**

- Changing a palette register value causes all areas of the screen using that palette register to change to the new color. In addition, if the border is set to that palette register, the border color also changes. See the Border command for more information.
- Colors are made up by setting the red, green, and blue bits in the color byte which is inserted in
the palette register. The bits are laid out as follows:

| Bit | Color |
| --- | --- |
| 0 | Blue low |
| 1 | Green low |
| 2 | Red low |
| 3 | Blue high |
| 4 | Green high |
| 5 | Red high |
| 6 | Unused |
| 7 | Unused |

By using six bits for color (2 each for red, green and blue) there is a possibility of 64 from which to choose. Some of the colors are defined as shown:

| Color | Binary | Hexadecimal | Description |
| --- | --- | --- | --- |
| White | 00111111 | $3F | All color bits set |
| Black | 00000000 | $00 | No color bits set |
| Standard blue | 00001001 | $09 | Both blue bits set |
| Standard green | 00010010 | $12 | Both green bits set |
| Standard red | 00100100 | $24 | Both red bits set |

**Note:** These colors are for RGB monitors. The composite monitors use a different color coding and do not directly match pure RGB colors. To get composite color from the RGB colors, the system uses conversion tables. The colors were assigned to match the RGB colors as close as possible. There are, however, a wider range of composite colors, so the colors without direct matches were assigned to the closest possible match. The white, black, standard green, and standard orange are the same in both RGB and composite.

<a id="command-propsw"></a>

### PropSw — Proportional Switch

**Function:** Enables and disables the automatic proportional spacing of characters. Normally, characters are not proportionally spaced.

**Code:** `1B 3F`

**Parameters:** BSW

BSW = switch 00 = off (Default) 01 = on

**Notes:**

- Any standard software font used in a graphics screen can be proportionally spaced.
- Proportional spacing is not supported on hardware text screens.

<a id="command-pset"></a>

### Pset — Pattern Set

**Function:** Selects a preloaded GET/PUT buffer as a pattern RAM array. This pattern is used with all draw commands until you either change the pattern or turn it off by passing a parameter of 00 as GRP (Group Number).

**Code:** `1B 2E`

**Parameters:** GRP BFN

**Notes:**

- The pattern array is a 32 x 8 pixel representation of graphics memory. The color mode defines
the number of bits per pixel and pixels per byte. So, be sure to take the current color mode into
consideration when creating a pattern array.
- The GET/PUT buffer can be of any size, but only the number of bytes as described by the
following table are used:

| Color mode | Size of pattern array | Bits per pixel |
| --- | --- | --- |
| 2 | 4 bytes × 8 = 32 bytes | 1 |
| 4 | 8 bytes × 8 = 64 bytes | 2 |
| 16 | 16 bytes × 8 = 128 bytes | 4 |

The buffer must contain at least the number of bytes required by the current color mode. If the buffer is larger than required, the extra bytes are ignored. To turn off patterning, set GRP to 00.

The following example creates a two color pattern of vertical lines. A two color pattern is made up of 1’s and 0’s. The diagram below shows the bit set pattern (note that one pixel is equal to one bit):

```text
10101010101010101010101010101010
10101010101010101010101010101010
10101010101010101010101010101010
10101010101010101010101010101010
10101010101010101010101010101010
10101010101010101010101010101010
10101010101010101010101010101010
10101010101010101010101010101010
```

When the binary for the 2x8 pixel data is compressed into byte data, notice that each row consists of four bytes of data. The pattern now looks like this:

```text
$55 $55 $55 $55
$55 $55 $55 $55
$55 $55 $55 $55
$55 $55 $55 $55
$55 $55 $55 $55
$55 $55 $55 $55
$55 $55 $55 $55
$55 $55 $55 $55
```

`$55 = 01010101`.

To load the pattern in the system, use the GPLoad command. To load this particular pattern into Group 2 and Buffer 1, the command would be:

```text
Display 1b 2b 02 01 00 20 00 08 00 20 55 55 … 55
|  |  |     |     |     | \________/
|  |  |     |     |     |  32 times
|  |  |     |     |     number of bytes (32)
|  |  |     |     y size of pattern (8)
|  |  |     x size of pattern (32)
|  |  buffer number
|  group number
```

**GPLoad command**

When making a pattern using four colors, a pixel is made up of two bits instead of one. This means that the pattern consists of 64 bytes instead of 32. The diagram below shows the bit set pattern for the same vertical pattern using 4 colors:

```text
1100110011001100110011001100110011001100110011001100110011001100
1100110011001100110011001100110011001100110011001100110011001100
1100110011001100110011001100110011001100110011001100110011001100
1100110011001100110011001100110011001100110011001100110011001100
1100110011001100110011001100110011001100110011001100110011001100
1100110011001100110011001100110011001100110011001100110011001100
1100110011001100110011001100110011001100110011001100110011001100
1100110011001100110011001100110011001100110011001100110011001100
```

When the binary for the 4x8 pixel data is compressed into byte data, notice that each row consists of 8 bytes of data. The pattern now looks like this:

```text
$CC $CC $CC $CC $CC $CC $CC $CC
$CC $CC $CC $CC $CC $CC $CC $CC
$CC $CC $CC $CC $CC $CC $CC $CC
$CC $CC $CC $CC $CC $CC $CC $CC
$CC $CC $CC $CC $CC $CC $CC $CC
$CC $CC $CC $CC $CC $CC $CC $CC
$CC $CC $CC $CC $CC $CC $CC $CC
$CC $CC $CC $CC $CC $CC $CC $CC
```

`$CC = 11001100`.

To load the pattern in the system, use the GPLoad command as described for the 2 color example, but specify $40 (64) bytes instead of $20 (32).

When making a pattern using 16 colors, a pixel is made up of four bits instead of one. This means that the pattern consists of 128 bytes. Each line in the bit pattern would look like this:

```text
11110000…(repeat pattern for 16 total sets)…11110000
```

When the binary for the 8x8 pixel data is compressed into byte data, the pattern is a series of $F0.

To load the pattern in the system, use the GPLoad command and specify $80 (128) bytes as the size.

<a id="command-putblk"></a>

### PutBlk — Put Block

**Function:** Moves a GET/PUT buffer, previously copied from the screen or loaded with GPLoad, to an area of the screen.

**Code:** `1B 2D`

**Parameters:** GRP BFN HBX LBX HBY LBY

HBX/LBX = x-location of block (upper left corner) HBY/LBY = y-location of block

**Notes:**

- The dimensions of the block were saved in the GET/PUT buffer when you created it. OS-9 uses these dimensions when restoring the buffer.

The screen type conversion is automatically handled by the PutBlk routine in the driver.

GET/PUT buffers cannot be scaled. The image will be clipped if it does not fit within the window.

<a id="command-scalesw"></a>

### ScaleSw — Scale Switch

**Function:** Disables and enables automatic scaling. Normally, automatic scaling is enabled. When scaling is enabled, coordinates refer to a relative location in a window that is proportionate to the size of the window. When scaling is disabled, coordinates passed to a command will be the actual coordinates for that type of screen relative to the origin of the window.

**Code:** `1B 35`

**Parameters:** BSW

BSW = switch 00=off 01 = on (Default)

**Notes:**

- A useful application of disabled scaling is the arrangement of references
between a figure and text.
- All coordinates are relative to the window's origin (0,0).

The valid coordinate ranges with scaling disabled are:

- y = 0 to (size of y − 1)
- x = 0 to (size of x − 1)

*The historical transcription omits the coordinate ranges for scaling enabled.*

<a id="command-select"></a>

### Select — Window Select

**Function:** Causes the current process's window to become the active (display) window. You can select a different window by using the form: d i 5 p 1 ay 1 B 21 > lw number where number is the desired window number. If the process that executes the select is running on the current interactive (input/display) window, the selected window becomes the interactive window, and the other window becomes passive.

**Code:** `1B 21`

**Parameters:** None

**Notes:**

- The keyboard is attached to the process's selected window through the use of the CLEAR key. This lets you input data from the keyboard to different windows by using the CLEAR key to select the window. All display windows that occupy the same screen are also displayed.
- The device window which owns the keyboard is the current interactive window. The interactive window is always the window being displayed. Only one process may receive input from the keyboard at a time. Many processes may be changing the output information on their own windows; however, you can only see the information that is displayed on the interactive window and any other window on the same screen as the interactive window.

<a id="command-tcharsw"></a>

### TCharSW — Transparent Character Switch

**Function:** Defines the character mode to be used when putting characters on the graphics screens. In the default mode (transparent off), the system uses block characters that draw the entire foreground and background for that cell. When in transparent mode, the only pixels that are changed are the ones where the character actually has pixels set in its font. When transparent mode is off, all pixels in the character block are set: foreground or font pixels in the foreground color and others in the background color.

**Code:** `1B 3C`

**Parameters:** BSW

BSW = switch 00 = off (Default) 01 = on

<a id="chapter-4"></a>

## Chapter 4: Drawing commands

[Back to contents](#contents)

### Drawing Commands

All drawing commands relate to an invisible point of reference on the screen called the draw pointer. Originally, the draw pointer is at position 0,0. You can change the position by using the SetDPtr and RSetDPtr commands described in this chapter. In addition, some draw commands automatically update the draw pointer.

For example, the LineM command draws a line from the current draw pointer position to the specified end coordinates and moves the draw pointer to those end coordinates. The Line command draws a line but does not move the pointer. Also, note that all draw commands are affected by the pattern and logic commands described in Chapter 3.

Do not confuse the draw pointer with the graphics cursor. The graphics cursor is the graphic representation of the mouse/joystick position on the screen.

In this chapter, commands that use relative coordinates (offsets) are listed with their counterparts that use absolute coordinates. For example, RSetDPtr is listed under SetDPtr.

<a id="command-arc3p"></a>

### Arc3P — Draw Arc

**Function:** Draws an arc with its midpoint at the current draw pointer position. You specify the curve by both the X and Y dimensions, as you do an ellipse. In this way, you can draw either elliptical or circular arcs. The arc is clipped by a line defined by the (XO1,Y01) - (X02,Y02) coordinates. These coordinates are signed 16 bit values and are relative to the center of the ellipse. The draw pointer remains in its original position.

**Code:** `1B 52`

**Parameters:** HBRx LBRx HBRy LBRy HX01 LX01 HY01 LY01 HX02 LX02 HY02 LY02

**Notes:**

- The resulting arc depends on the order in which you specify the line coordinates. Arc3P first draws the line from Point 1 to Point 2 and then draws the ellipse in a clockwise direction.
- The coordinates of the screen are as follows:
-Y
+Y

<a id="command-bar"></a>

### Bar — Draw Bar

**Function:** Draws and fills a rectangle that is defined by the diagonal line from the current draw pointer position to the specified position. The box is drawn in the current foreground color. The draw pointer returns to its original location.

**Code:** `1B 4A`

**Parameters:** HBX LBX HBY LBY

<a id="command-rbar"></a>

### Rbar — Relative Draw Bar

**Function:** Draws and fills a rectangle that is defined by the diagonal line from the current draw pointer position to the point specified by the offsets. The box is drawn in the current foreground color. The draw pointer returns to its original location. This is a relative command.

**Code:** `1B 4B`

**Parameters:** HBXo LBXo HBYo LBYo

<a id="command-box"></a>

### BOX — Draw Box

**Function:** Draws a rectangle that is defined by the diagonal line from the current draw pointer position to the specified position. The box is drawn in the current foreground color. The draw pointer returns to its original location.

**Code:** `1B 48`

**Parameters:** HBX LBX HBY LBY

<a id="command-rbox"></a>

### RBOX — Relative Draw Box

**Function:** Draws a rectangle that is defined by the diagonal line from the current draw pointer position to the point specified by the offsets. The box is drawn in the current foreground color. The draw pointer returns to its original location. This is a relative command.

**Code:** `1B 49`

**Parameters:** HBXo LBXo HBYo LBYo

<a id="command-circle"></a>

### Circle — Draw Circle

**Function:** Draws a circle of the specified radius with the center of the circle at the current draw pointer position. The circle is drawn in the current foreground color. The draw pointer remains in its original location.

**Code:** `1B 50`

**Parameters:** HBR LBR

<a id="command-ellipse"></a>

### Ellipse — Draw Ellipse

**Function:** Draws an ellipse with its center at the current draw pointer position. The X value specifies the horizontal radius, and the Y value specifies the vertical radius. The ellipse is drawn in the current foreground color. The draw pointer remains in its original location. This is a relative command.

**Code:** `1B 51`

**Parameters:** HBRx LBRx HBRy LBRy

<a id="command-ffill"></a>

### FFill — Flood Fill

**Function:** Fills the area where the background is the same color as the draw pointer. Filling starts at the current draw pointer position, using the current foreground color. The draw pointer returns to its original location. This is a relative command.

**Code:** `1B 4F`

**Parameters:** None

<a id="command-line"></a>

### Line — Draw Line

**Function:** Draws a line from the current draw pointer position to the specified point, using the current foreground color. The draw pointer returns to its original location.

**Code:** `1B 44`

**Parameters:** HBX LBX HBY LBY

<a id="command-rline"></a>

### RLine — Relative Draw Line

**Function:** Draws a line from the current draw pointer position to the point specified by the x,y offsets, using the current foreground color. The draw pointer returns to its original location. This is a relative command.

**Code:** `1B 45`

**Parameters:** HBXo LBXo HBYo LBYo

<a id="command-linem"></a>

### LineM — Draw Line and Move

**Function:** Draws a line from the current draw pointer position to the specified point, using the current foreground color. The draw pointer stays at the new location.

**Code:** `1B 46`

**Parameters:** HBX LBX HBY LBY

<a id="command-rlinem"></a>

### RLineM — Relative Draw Line and Move

**Function:** Draws a line from the current draw pointer position to the point specified by the offsets, using the current fore ground color. The draw pointer stays at the new location. This is a relative command.

**Code:** `1B 47`

**Parameters:** HBXo LBXo HBYo LBYo

<a id="command-point"></a>

### Point — Draw Point

**Function:** Draws a pixel at the specified coordinates, using the current foreground color.

**Code:** `1B 42`

**Parameters:** HBX LBX HBY LBY

<a id="command-rpoint"></a>

### RPoint — Relative Draw Point

**Function:** Draws a pixel at the location specified by the offsets, using the current foreground color. This is a relative command.

**Code:** `1B 43`

**Parameters:** HBXo LBXo HBYo LBYo

<a id="command-putgc"></a>

### PutGC — Put Graphics Cursor

**Function:** Puts and displays the graphics cursor at the specified location. The coordinates passed to this command are not window relative. The horizontal range is 0 to 639. The vertical range is 0 to 191. The default position is 0,0.

This command is useful for applications running under GrfInt so that you can display a graphics cursor under WindInt even if you don't want mouse control of the cursor.

**Code:** `1B 4E`

**Parameters:** HBX LBX HBY LBY

<a id="command-setdptr"></a>

### SetDPtr — Set Draw Pointer

**Function:** Sets the draw pointer to the specified coordinates. The new draw pointer position is used as the beginning point in the next draw command if other coordinates are not specified.

**Code:** `1B 40`

**Parameters:** HBX LBX HBY LBY

<a id="command-rsetdptr"></a>

### RSetDPtr — Relative Set Draw Pointer

**Function:** Sets the draw pointer to the point specified by the offsets. The new draw pointer position is used as the beginning point in the next draw command if other coordinates are not specified. This is a relative command.

**Code:** `1B 41`

**Parameters:** HBXo LBXo HBYo LBYo

<a id="chapter-5"></a>

## Chapter 5: Text commands

[Back to contents](#contents)

### Text Commands

The text commands let you control the cursor's position and movement and also the way text prints on the display. These commands can be used on either text or graphics windows. The text commands are:

| Code (hexadecimal) | Description |
| --- | --- |
| `01` | Homes the cursor. |
| `02 x y` | Positions cursor to x,y. Specify coordinates as (x + $20) and (y + $20). |
| `03` | Erases the current line. |
| `04` | Erases from the current character to the end of the line. |
| `05 20` | Turns off the cursor. |
| `05 21` | Turns on the cursor. |
| `06` | Moves the cursor right one character. |
| `07` | Rings the bell. |
| `08` | Moves the cursor left one character. |
| `09` | Moves the cursor up one line. |
| `0A` | Moves the cursor down one line. |
| `0B` | Erases from the current character to the end of the screen. |
| `0C` | Erases the entire screen and homes the cursor. |
| `0D` | Sends a carriage return. |
| `1F 20` | Turns on reverse video. |
| `1F 21` | Turns off reverse video. |
| `1F 22` | Turns on underlining. |
| `1F 23` | Turns off underlining. |
| `1F 24` | Turns on blinking.¹ |
| `1F 25` | Turns off blinking.¹ |
| `1F 30` | Inserts a line at the current cursor position. |
| `1F 31` | Deletes the current line. |
| `1B 3C BSW` | See TCharSw in Chapter 3.² |
| `1B 3D BSW` | See BoldSw in Chapter 3.² |
| `1B 3F BSW` | See PropSw in Chapter 3.² |

1. Blink is not supported for text on graphics screens.
2. These characteristics are supported for text on graphics screens only.
