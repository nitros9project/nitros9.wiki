# NitrOS-9 on the Tandy Color Computer

Floppy-disk startup and backup instructions for the Color Computer family, followed by the classic VDG display reference.

[Documentation home](Home) · [User guide](The-NitrOS‐9-User-Guide) · [CoCo 3 windowing system](The-NitrOS‐9-Windowing-System)

## Contents

- [Getting started](#getting-started)
- [Starting the system](#starting-the-system)
- [Startup troubleshooting](#if-you-have-problems-starting-nitros-9)
- [Making a backup](#making-a-backup-of-the-system-disk)
- [VDG display functions](#vdg-display-system-functions)
- [Alpha mode](#alpha-mode-display)
- [Graphics mode](#graphics-mode-display)
- [Get Status commands](#get-status-commands)
- [Display code summary](#display-codes)

## Getting started

These instructions cover booting from a floppy disk. Other storage and boot methods have their own setup requirements.

| System | Computer | Memory | Storage for this guide |
| --- | --- | --- | --- |
| Level 1 | TRS-80/Tandy Color Computer or Color Computer 2 | 64K | Disk drive and controller cartridge |
| Level 2 | Tandy Color Computer 3 | 128K minimum; 512K recommended | Disk drive and controller cartridge |

NitrOS-9 is also ready to use the following optional equipment that you
may have now or may obtain in the future:

* additional floppy disk drives
* SCSI or IDE hard drives
* printers and modems
* additional serial ports
* joysticks and mice
* other NitrOS-9 compatible languages and software

### Starting the system

To start up NitrOS-9 from a floppy drive, follow these steps:

1. Turn the Color Computer and disk drive(s) on. You should see the
    usual BASIC greeting message on the screen.
2. Insert the NitrOS-9 System Disk in drive zero and close the door.
3. Type `DOS`. After a few seconds of disk activity a screen appears
    with the words `NITROS9 BOOT`.
4. NitrOS-9 begins the loading process, which involves a number of
    seconds of disk activity. When the system startup finishes, a
    message followed by the shell prompt appears.

### If you have problems starting NitrOS-9

* If BASIC gives an error message after you type `DOS`, remove the
    disk, turn the computer off and on, then try again. If this
    repeatedly fails, your NitrOS-9 diskette may be corrupt.
* Did you remember to turn the disk drive power switch on?
* Does your Color Computer meet the minimum RAM requirements?
* If your Color Computer doesn't seem to understand `DOS`, your
    controller has DOS 1.0 and you'll need to upgrade to DOS 1.1.
* If the `NITROS9 BOOT` message appears but nothing else happens, you
    may have a corrupted system disk.

## Making a backup of the system disk

[Back to contents](#contents)

Before getting too much more involved in further experimentation, now is
the time to make one or more exact copies of your system disk. Making a
backup involves two steps: formatting a blank disk and running a backup
program.

### Formatting blank disks

Before starting the actual backup procedure (or any fresh diskette is
used for any purpose), you must initialize the backup disk using
`format`.

If you have only one disk drive, you must be careful not to accidentally
FORMAT your system disk. Type:

    format /d0

When you see the message

    COLOR COMPUTER FORMATTER
    Formatting drive /d0
    y (yes) or n (no)
    Ready?

immediately remove your system disk and insert a blank disk *before* you
type "Y". If you have two disk drives, place the blank disk in drive
one and type:

    format /d1

With the blank disk inserted, type "Y", then ENTER. This initiates
the formatting process. IF THE CORRECT DEVICE NAME (/d1) IS NOT
DISPLAYED: TYPE N RIGHT NOW and start over, OR YOU MAY ERASE your system
disk.

When prompted for a disk name, type any letter, then press ENTER. The
name you give isn't important. If you have only one drive, replace the
system disk after `format` finishes. If any errors occur, try again.
Backup disks can't have any errors. You're now ready to run
`backup`.

It takes several minutes for `format` to run. During its second phase,
the hexadecimal number of each track appear while checking for bad
sectors. If any are found, an error message for each bad sector appears.

### Running the backup program

`backup` makes an exact duplicate of a disk. You can use
this command even if you only have one disk drive.

If you have one drive, type

    backup /d0 #32k

`backup` prompts you to alternately insert the source disk (the system
disk) and the destination disk (the formatted disk).

If you have two drives, type

    backup #32K

`backup` responds with

    Ready to backup from /d0 to /d1?

Now enter Y for yes. It then asks:

    X is being scratched
    Ok ?:

Answer "Y" for yes again, and the backup process begins.

`backup` has two phases: the first phase copies everything
from drive zero to drive one, and checks for read errors while reading
from the master. The second phase is the verify pass; it ensures
everything is copied onto the new disk correctly. If any errors occur
during the first (copy) pass, it indicates a problem with the master
disk or its drive. If errors occur during the second (verify) pass, it
indicates a problem with the new disk, and you should run `backup`
again. If `backup` repeatedly fails on the second pass, reformat the
disk and try `backup` again. If the process fails again, the disk is
physically defective.

After making the backup disk, turn the Color Computer off and restart
the system with the copy. If it works, store it in a safe place in case
you need it later. Always have a backup copy of your system disk and all
other important disks.

## VDG Display System Functions

This section describes the classic Color Computer VDG interface. For CoCo 3 device windows, overlay windows, and graphics commands, use the [Windowing System guide](The-NitrOS‐9-Windowing-System).

[Back to contents](#contents)

### The Video Display Generator

NitrOS-9 allows the VDG display to be used in alphanumeric, semigraphic,
and graphics modes. There are many built-in functions to control the
display, which are activated by use of various ASCII control characters.
Thus, these functions are available for use by software written in any
language using standard output statements (such as `PRINT` in BASIC).
The Color Computer's Basic09 language has a Graphics Interface Module
that can automatically generate these codes using Basic09 RUN
statements.

The display system has two display modes: Alphanumeric ("Alpha") mode
and Graphics mode. The Alphanumeric mode also includes "semigraphic"
box-graphics. The Color Computer's display system uses a separate
memory area for each display mode so operations on the Alpha display do
not affect the Graphics display, and vice versa. Either display can be
selected under software control.

8-bit characters sent to the display system are interpreted according to
their numerical value, as shown in the chart below.

| Character Range (Hex)        | Mode/Used For                              |
| ---------------------------- | -------------------------------------------|
|  00 - 0E                     | Alpha Mode - cursor and screen control.    |
|  0F - 1B                     | Graphics Mode - drawing and screen control.|
|  1C - 20                     | Not used.                                  |
|  20 - 5F                     | Alpha Mode - upper case characters.        |
|  60 - 7F                     | Alpha Mode - lower case characters.        |
|  80 - FF                     | Alpha Mode - Semigraphic patterns.         |

The graphics and alphanumeric functions are handled by the OS-9 device
driver module called `CCIO`.

### Alpha Mode Display

This is the standard operational mode. It's used to display
alphanumeric characters and semigraphic box graphics, and simulates the
operation of a typical computer terminal with functions for scrolling,
cursor positioning, clear screen, line delete, and others.

Each 8-bit character is assumed to be an ASCII character and is
displayed if its high order bit (sign bit) is cleared. Lower case
letters are displayed in reverse video. If the high order bit of the
character is set it's assumed to be a "Semigraphic 6" graphics box.
See the Color Computer manual for an explanation of semigraphics
functions.

| Control code (decimal) | Name/function                                       |
| -------------- | -----------------------------------------------------|
|  01            | HOME - return cursor to upper left hand corner of screen. |
|  02            | CURSOR XY - move cursor to character X of line Y. The binary value minus 32 of the two characters following the control character are used as the X and Y coordinates. For example, to position the cursor at character 5 of line 10, you must give X=37 and Y=42. |
|  03            | ERASE LINE - erases all characters on the cursor's line. |
|  06            | CURSOR RIGHT - move cursor right one character position. |
|  08            | CURSOR LEFT - move cursor left one character position. |
|  09            | CURSOR UP - move cursor up one line. |
|  10            | CURSOR DOWN (linefeed) move cursor down one line. |
|  12            | CLEAR SCREEN - erase entire screen and home cursor. |
|  13            | RETURN - return cursor to leftmost character of line. |
|  14            | DISPLAY ALPHA - switch screen from graphic mode to alpha numeric mode. |

*Alpha mode command codes (decimal).*

### Graphics Mode Display

This mode is used to display high-resolution 2- or 4-color graphics, and
it includes commands to: set color; plot and erase individual points;
draw and erase lines; position the graphics cursor; and draw circles.

The DISPLAY GRAPHICS command must be executed before any other graphics
mode command is used. It causes the graphics screen to be displayed and
sets a current display format and color. The first time the DISPLAY
GRAPHICS command is given, a 6144 byte display memory is allocated by
OS-9, so there must be at least this much continuous free memory
available (`mfree` can be used to check free memory).
This memory is retained until the END GRAPHICS command is given, even if
the program that initiated Graphics mode finishes, so it is important that
the END GRAPHICS command be used to give up the display memory when
Graphics mode is no longer needed.

Graphics mode supports two basic formats: Two-Color which has 256
horizontal by 192 vertical points (G6R mode); and Four Color which has
128 horizontal by 192 vertical points (G6C mode). Two color sets are
available in either mode. Regardless of the resolution of the format
selected, all Graphics mode commands use a 256 by 192 point coordinate
system. The X and Y coordinates are always positive numbers which assume
that point 0,0 is the lower lefthand corner of the screen.

Many commands use the invisible Graphics Cursor to reduce the
amount of output required to generate graphics. This cursor can be
explicitly set to any point using the SET GRAPHICS CURSOR command. Also,
all other commands that include X,Y coordinates (such as SET POINT) move
the graphics cursor to the specified position.

#### Graphics mode selection

| Code | Format |
| --- | --- |
| 00 | 256 × 192 two-color graphics |
| 01 | 128 × 192 four-color graphics |

#### Color set and foreground color selection

Codes in this table are decimal. A dash indicates a blank entry in the original table.

| Color set | Code | Two-color background | Two-color foreground | Four-color background | Four-color foreground |
| --- | --- | --- | --- | --- | --- |
| 1 | 00 | Black | Black | Green | Green |
| 1 | 01 | Black | Green | Green | Yellow |
| 1 | 02 | — | — | Green | Blue |
| 1 | 03 | — | — | Green | Red |
| 2 | 04 | Black | Black | Buff | Buff |
| 2 | 05 | Black | Buff | Buff | Cyan |
| 2 | 06 | — | — | Buff | Magenta |
| 2 | 07 | — | — | Buff | Orange |
| 3* | 08 | Black | Black | — | — |
| 3* | 09 | Black | Dark green | — | — |
| 3* | 10 | Black | Medium green | — | — |
| 3* | 11 | Black | Light green | — | — |
| 4* | 12 | Black | Black | — | — |
| 4* | 13 | Black | Green | — | — |
| 4* | 14 | Black | Red | — | — |
| 4* | 15 | Black | Buff | — | — |

\* Color sets 3 and 4 are unavailable on PAL video systems (European models). They work only with NTSC models (U.S., Canada, Japan).

#### Graphics mode control commands

| Control code (decimal) | Name/function |
| --- | --- |
| 15 | DISPLAY GRAPHICS - switches screen to graphics mode. This command must be given before any other graphics commands are used. The first time this command is given, a 6K byte display buffer is assigned. If 6K of contiguous memory is not available an error is returned. This command is followed by two characters which specify the graphics mode and current color/color set, respectively. |
| 16 | PRESET SCREEN - presets entire screen to color code passed in next character. |
| 17 | SET COLOR - selects foreground color (and color set) passed in next character, but does not change graphics mode. |
| 18 | QUIT GRAPHICS - disables graphics mode and returns the 6K byte graphics memory area to OS-9 for other use, and switches to alpha mode. |
| 19 | ERASE GRAPHICS - erases all points to background color and homes graphics cursor to the desired position. |
| 20 | HOME GRAPHICS CURSOR - moves graphics cursor to coordinates 0,0 (lower left hand corner). |
| 21 | SET GRAPHICS CURSOR - moves graphics cursor to given coordinates X,Y. The binary value of the two characters that immediately follow are used as the X and Y values, respectively. |
| 22 | DRAW LINE - draws a line of the current foreground color from the current graphics cursor position to the given X,Y coordinates. The binary value of the two characters that immediately follow are used as the X and Y values, respectively. The graphics cursor is moved to the end point of the line. |
| 23 | ERASE LINE - same as DRAW LINE except the line is drawn in the current background color, thus erasing the line. |
| 24 | SET POINT - sets the pixel-at point X,Y to the current foreground color. The binary value of the two characters that immediately follow are used as the x and Y values, respectively. The graphics cursor is moved to the point Set. |
| 25 | ERASE POINT - same as DRAW POINT except the point is drawn in the current background color, thus erasing the point. |
| 26 | DRAW CIRCLE - draws a circle of the current foreground color with its center at the current graphics cursor position using a radius R which is obtained using the binary value of the next character. The graphics cursor position is not affected by this command. |

### Get Status Commands

The Color Computer I/O driver includes OS-9 Get Status commands that
return the display status and joystick values, respectively. These are
accessible via the Basic09 Graphics Interface Module, or by the assembly
language system calls listed below:

#### Get display status

```asm
lda #1         ; Path number
ldb #SS.DStat  ; Getstat code $12
os9 I$GSTT     ; Call OS-9
```

| Direction | Register | Value |
| --- | --- | --- |
| Passed | — | No additional parameters |
| Returns | X | Address of graphics display memory |
| Returns | Y | Graphics cursor address: x in MSB, y in LSB |
| Returns | A | Color code of pixel at cursor address |

#### Get joystick values

```asm
lda #1       ; Path number
ldb #SS.Joy  ; Getstat code $13
os9 I$GSTT   ; Call OS-9
```

| Direction | Register | Value |
| --- | --- | --- |
| Passed | X | 0 for right joystick; 1 for left joystick |
| Returns | X | Selected joystick x value (0–63) |
| Returns | Y | Selected joystick y value (0–63) |
| Returns | A | $FF if fire button is on; $00 if off |

### Display codes

These control codes are **decimal**, matching the alpha and graphics command tables above. Character ranges in the VDG overview are hexadecimal.

| First byte (decimal) | Second byte | Third byte | Function |
| --- | --- | --- | --- |
| 00 | — | — | Null |
| 01 | — | — | Home alpha cursor |
| 02 | Column + 32 | Row + 32 | Position alpha cursor |
| 03 | — | — | Erase line |
| 06 | — | — | Cursor right |
| 08 | — | — | Cursor left |
| 09 | — | — | Cursor up |
| 10 | — | — | Cursor down |
| 12 | — | — | Clear screen |
| 13 | — | — | Carriage return |
| 14 | — | — | Select alpha mode |
| 15 | Mode | Color code | Select graphics mode |
| 16 | Color code | — | Preset screen |
| 17 | Color code | — | Select color |
| 18 | — | — | Quit graphics mode |
| 19 | — | — | Erase screen |
| 20 | — | — | Home graphics cursor |
| 21 | X coordinate | Y coordinate | Move graphics cursor |
| 22 | X coordinate | Y coordinate | Draw line to X/Y |
| 23 | X coordinate | Y coordinate | Erase line to X/Y |
| 24 | X coordinate | Y coordinate | Set point at X/Y |
| 25 | X coordinate | Y coordinate | Clear point at X/Y |
| 26 | Radius | — | Draw circle |

[Back to contents](#contents)
