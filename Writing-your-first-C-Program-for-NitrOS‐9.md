[Documentation home](https://github.com/nitros9project/nitros9/wiki) · [User Guide](https://github.com/nitros9project/nitros9/wiki/The-NitrOS%E2%80%909-User-Guide)

Build a small C program on your host computer, put it on an OS-9 disk image, and run it on a NitrOS-9 machine.

This walkthrough uses **CMOC** on macOS and **DriveWire** to transfer the program. The original setup was a Foenix F256 Jr or F256K with a 6809 CPU and NitrOS-9 already installed. Other NitrOS-9 systems can use the same compile-and-copy workflow with their own disk-transfer setup.

**The result:**

```text
Hello, NitrOS-9!
```

[Requirements](#requirements) · [Write the program](#write-the-program) · [Compile](#compile-for-os-9) · [Create a disk image](#create-a-disk-image) · [Run it](#run-it-on-nitros-9) · [Troubleshooting](#troubleshooting)

## Requirements

### Hardware and connections

- A host computer to compile the program and run a DriveWire server. These instructions use macOS.
- A machine already running NitrOS-9, with a working DriveWire connection and a suitable device descriptor in its boot configuration.
- The cable or adapter required by your target. The original Foenix setup used a USB-to-serial adapter.

### Host tools

| Tool | What it does |
| :--- | :--- |
| [CMOC](http://sarrazip.com/dev/cmoc.html) | Compiles a large subset of C into 6809 machine code. |
| [LWTOOLS](https://www.lwtools.ca/) | Supplies `lwasm` and `lwlink`, used by CMOC to assemble and link the program. |
| [ToolShed](https://github.com/nitros9project/toolshed) | Supplies the `os9` utility for creating and editing OS-9 disk images. |
| [DriveWire server](https://github.com/DrPitre/DriveWire) | Presents a disk image on the host as a disk device to the NitrOS-9 machine. |

Install the tools using their own installation instructions and make sure their executables are on your shell's `PATH`. Building the command-line tools on macOS requires the appropriate development tools. If you build the macOS DriveWire application from source, use the Xcode project and requirements in the [Swift implementation](https://github.com/DrPitre/DriveWire/tree/main/swift); a particular Xcode version is not a requirement of the C program itself.

Check the host tools in **macOS Terminal**:

```sh
cmoc --version
command -v cmoc lwasm lwlink os9
```

Each tool name should resolve to an installed executable. Keep the DriveWire server available for the transfer step below.

## Write the program

Create a working directory, then save this as **`hello.c`** in that directory:

```c
#include <cmoc.h>

int main(void)
{
    printf("Hello, NitrOS-9!\n");
    return 0;
}
```

`<cmoc.h>` provides the declarations used by CMOC's standard runtime. `printf()` writes the message, and returning zero indicates successful completion.

## Compile for OS-9

In **macOS Terminal**, change to the directory containing `hello.c` and run:

```sh
cmoc --os9 -ohello hello.c
```

- `--os9` selects OS-9 output rather than a Disk BASIC program.
- `-ohello` names the executable module **`hello`**.
- `hello.c` is the input source file.

The resulting `hello` file is a 6809 OS-9 program module. It runs under NitrOS-9, not directly in the macOS shell.

Inspect its module header with ToolShed:

```sh
os9 ident hello
```

The identification should describe a program module containing 6809 object code and report a good module CRC. Exact sizes and edition values depend on the compiler version.

## Create a disk image

Still in **macOS Terminal**, create a new 80-track, double-sided disk image and copy the executable into its root directory:

```sh
os9 format -q -t80 -ds -dd hello.dsk
os9 copy hello hello.dsk,hello
os9 attr -q -e -pe hello.dsk,hello
os9 dir hello.dsk,
```

The listing should include **`hello`**.

ToolShed uses a comma to separate the host image filename from the path inside it: `hello.dsk,hello` means the file `hello` in the image `hello.dsk`. The `-e` and `-pe` attributes give the program owner and public execute permission.

Copy the executable as binary data, as above. Text-conversion options are for text files, not OS-9 modules.

## Run it on NitrOS-9

1. Open your DriveWire server on the host.
2. Mount `hello.dsk` in the server's drive slot corresponding to the device you will use on NitrOS-9.
3. Connect the target using its configured cable or adapter and boot NitrOS-9.
4. At the **NitrOS-9 shell prompt**, list the disk and run the program.

The original Foenix configuration used **`/x0`**:

```text
dir /x0
/x0/hello
```

Replace `/x0` with the device name configured on your machine. The server's drive slot and the target's device descriptor must refer to the same virtual disk.

You should see:

```text
Hello, NitrOS-9!
```

The shell prompt returns after the program exits. Edit the message in `hello.c`, compile again, and copy the new `hello` module to try another build.

## Troubleshooting

| Symptom | What to check |
| :--- | :--- |
| `cmoc`, `lwasm`, `lwlink`, or `os9` is not found | Confirm installation and `PATH` with `command -v`. |
| The output is a Disk BASIC file | Include `--os9` in the compiler command. |
| `dir /x0` fails | Confirm the server is running, the image is mounted in the right slot, and the target has the correct connection and device descriptor. Your device may have another name. |
| The disk lists correctly but `hello` is missing | Confirm the host-side `os9 copy` succeeded and that the server is presenting the same image you edited. |
| The module will not execute | Check its execute attributes with `os9 attr hello.dsk,hello` and inspect it with `os9 ident hello.dsk,hello`. Recopy it without text conversion if its CRC is invalid. |
| Recopying an existing `hello` fails | ToolShed's `os9 copy -r hello hello.dsk,hello` replaces that file. Reapply the execute attributes after replacement. |

## Next steps

- Continue with the [NitrOS-9 User Guide](https://github.com/nitros9project/nitros9/wiki/The-NitrOS%E2%80%909-User-Guide).
- Explore [nitros9-c-libs](https://github.com/nitros9project/nitros9-c-libs) for additional C library and OS-9 interfaces.
- Read the [System Programmers Guide](https://github.com/nitros9project/nitros9/wiki/The-NitrOS%E2%80%909-System-Programmers-Guide) when you are ready to use system services.

This guide covers a DriveWire host setup. FujiNet-specific connection and hosting instructions are outside this walkthrough.

---

Based on the original Foenix/macOS walkthrough by Andrew Diller.
