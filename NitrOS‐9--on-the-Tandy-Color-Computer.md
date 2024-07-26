# Getting started

To use NitrOS-9 Level 1, you'll need the following:

* TRS-80/Tandy Color Computer or Color Computer 2 with 64K of RAM
* disk drive with controller cartridge

To use NitrOS-9 Level 2, you'll need the following:

* Tandy Color Computer 3 with 128K of RAM (512K recommended)
* disk drive with controller cartridge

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
type \"Y\". If you have two disk drives, place the blank disk in drive
one and type:

    format /d1

With the blank disk inserted, type \"Y\", then ENTER. This initiates
the formatting process. IF THE CORRECT DEVICE NAME (/d1) IS NOT
DISPLAYED: TYPE N RIGHT NOW and start over, OR YOU MAY ERASE your system
disk.

When prompted for a disk name, type any letter, then press ENTER. The
name you give isn't important. If you have only one drive, replace the
system disk after `format` finishes. If any errors occur, try again.
Backup disks can't have any errors. You're now ready to run
`backup.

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

Answer \"Y\" for yes again, and the backup process begins.

`backup` has two phases: the first phase copies everything
from drive zero to drive one, and checks for read errors while reading
from the master. The second phase is the verify pass; it ensures
everything is copied onto the new disk correctly. If any errors occur
during the first (copy) pass, it indicates a problem with the master
disk or its drive. If errors occur during the second (verify) pass, it
indicates a problem with the new disk, and you shoudl run `backup`
again. If `backup` repeatedly fails on the second pass, reformat the
disk and try `backup` again. If the process fails again, the disk is
physically defective.

After making the backup disk, turn the Color Computer off and restart
the system with the copy. If it works, store it in a safe place in case
you need it later. Always have a backup copy of your system disk and all
other important disks.
