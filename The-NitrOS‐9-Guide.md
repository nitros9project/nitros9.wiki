# Welcome to NitrOS-9!
The foundation of any modern computer system is the operating system, a software package that interfaces to the computer's hardware, and provides a consistent interface for applications to access devices and services. Its responsibilities include performing input and output operations on behalf of programs, managing memory usage, and coordinating the scheduling of processes.

NitrOS-9 is an operating system for 6809-based computers. It brings order to the chaos of multiple devices, managing memory, and routing application service requests. While it's inspired by UNIX and has similar features, NitrOS-9 is an operating system with its own design principles and philosophy.

Here are some of the advanced NitrOS-9 features you'll learn about:

* Multi-user and multi-tasking
* Extensive support for structured, modular programming
* Device-independent interrupt-driven input/output system
* Fast, random access, multi-level directory file system
* Expandable and adaptable design

If you don't know what some of these thing mean yet, don't worry. As you explore NitrOS-9 you'll soon learn how they enhance the capability of your 6809-based computer, and make it so much easier to use in almost any application.

NitrOS-9 has many commands and functions. The best way to become an NitrOS-9 expert is to study this manual carefully, section-by-section, and take time to try out each command or function. Because many functions affect others, you'll find this resource extensively cross-referenced so you can skip ahead to help you understand a new topic. Taking the time to study will certainly increase your knowledge and enjoyment of NitrOS-9.

But if you can't wait, at least read the next section, scan the command descriptions in later chapters, and have fun experimenting!

# Basic interactive functions
## Running commands and basic shell operation

The shell is a the part of NitrOS-9 that accepts commands from your keyboard. It was designed to provide a convenient, flexible, and easy-to-use interface between you and the powerful functions of the operating system. The shell is automatically entered after NitrOS-9 is started up. You can tell when the shell is waiting for input because it displays the shell prompt. This prompt indicates that the shell is active and awaiting a command from your keyboard. It makes no difference whether you use upper-case letters, lower-case letters, or a combination of both because NitrOS-9 matches letters of either case.

The command line always begins with a name of a program which can be the name of a:

* machine language program on disk
* machine language program already in memory
* executable program compiled by a high-level language such as Basic09, Pascal, Cobol, etc.
* procedure file

If you're a beginner, you will almost always use the first case, which causes the program to be automatically loaded from the CMDS directory and run.

When processing the command line, the shell searches for a program having the name specified in the following sequence:
If the program named is already in memory, it is run.

The _execution directory_, usually CMDS, is searched. If a file having the name given is found, it is loaded and run.
The user's _data directory_ is searched. If a file having the name given is found, it is processed as a _procedure file_ which means that the file is assumed to contain one or more command lines which are processed by the shell in the same manner as if they had manually typed in one by one.

Mention is made above of the data directory and the execution directory. At all times each user is associated with two file directories. A more detailed explanation of directories is presented later. The execution directory (usually CMDS) includes files which are executable programs.

The name given in the command line may be optionally followed by one or more _parameters_ which are passed to the program called by the shell.

For example, in the command line:

`list file1`

the program name is `list`, and the parameter passed to it is `file1`.

A command line may also include one or more _modifiers_ which are specifications used by the shell to alter the program's standard input/output files or memory assignments.

## Sending output to the printer

Normally, most commands and programs display output on the video display. The output of these programs can alternatively be printed by specifying output redirection on the command line. This is done by including the following modifier to at the end of any command line:

`>/p`

The `>` character tells the shell to redirect output to the printer using the printer port, which has the device name `/p`. For example, to redirect the output of the dir command to the printer, enter:

`dir >/p`

The `xmode` command can be used to set the printer port's operating mode such as auto line feed, etc. For example, to examine the printer's current settings, type:

`xmode /p`

To change any of these type `mode` followed by the new value. For example, to set the printer port for automatic line feeds at the end of every line, enter:

`xmode /p lf=1`

## Shell command line parameters

Parameters are generally used to either specify file name(s) or to select options to be used by the program specified in the command line given to the shell. Parameters are separated from the command name and from each other by space characters (hence parameters and options cannot themselves include spaces). Each command program supplied with NitrOS-9 has an individual description in the last section of this manual which describe the correct usage of the parameters of each command.

For example, the list program is used to display the contents of a text file on your display. It is necessary to tell to the list program which file it is to be displayed, therefore, the name of the desired file is given as a parameter in the command line. For example, to list the file called startup (the system initialization procedure file), you enter the command line:

`list startup`

Some commands have two parameters. For example, the copy command is used to make an exact copy of a file. It requires two parameters: The name of the file to be copied and the name of the file which is to be the copy, for example:

`copy startup newstartup`

Other commands have parameters which select options. For example:

`dir`

shows the names of the files in the user's data directory. Normally it simply lists the file names only, but if the "-e" (for entire) option is given, it will also give complete statistics for each file such as the date and time created, size, security codes, etc. To do so enter:

`dir -e`

The dir command also can accept a file name as a parameter which specifies a directory file other than the (default) data directory. For example, to list file names in the directory sys , type:

`dir sys`

It is also possible to specify both a directory name parameter and the -e option, such as:

`dir sys -e`

giving file names and complete statistics.

# Using the keyboard and video display

NitrOS-9 has many features to expand the capability of the keyboard and video display. The video display has screen pause, upper/lower case, and graphics functions. The keyboard can generate all ASCII characters and has a type-ahead feature that permits you to enter data before requested by a program (except if the disk is running because interrupts are temporarily disabled). The appendeix contains a list of the characters and codes that can be generated from the keyboard. The keyboard/video display can be used as a file known by the name `/term`.

## Video display functions

To force all output to be uppercase:

tmode upc=1

The screen pause feature stops programs after 16 lines have been displayed. Output continues if you hit any key. Normally, this feature is on. You can turn it on like this:

`tmode pau=1`

Or turn it off:

`tmode pau=0`

The display system also has a complete set of commands to emulate commercial data terminals, plus a complete set of graphics commands. These are described in detail in the appendix.

## Keyboard shift and control functions

Two keys are used in combination with other keys to change their meaning. The shift key selects between upper case and lower case letters or punctuation, and the CLEAR key can be used to generate control characters.

The keyboard has a shift lock function similar to a typewriter's, which is normally locked. The keyboard's shift lock may be reversed by depressing the control key and 0 keys simultaneously. The shift lock only affects the letter (A-Z) keys. When the keyboard is locked, these keys generate upper case letters, and lower case only if the shift key is depressed. When the keyboard is unlocked, the reverse is true: lower case letters are generated unless the shift key is depressed at the same time as a letter key.

## Control key functions

There are a number of useful control functions you can generate from the keyboard. Many of these functions use control keys which you generate by simultaneously depressing the CLEAR key plus some other key. For example, to generate the character for CONTROL D press the CLEAR and D keys at the same time.

### CTRL-A

Repeat previous input line. The last line entered will be redisplayed but not processed, with the cursor positioned at the end of the line. You may hit return to enter the line, or edit the line by backspacing, typing over characters to correct them, and entering control A again to redisplay the edited line.

### CTRL-D

Redisplay present input on next line.

### CTRL-W

Display Wait - This will temporarily halt output to the display so the screen can be read before the data scrolls off. Output is resumed when any other key is hit.

### CAPS Lock (or CTRL-0 on the CoCo)
Shift lock. Reverses present shift lock state.

### CTRL-E (or BREAK on the CoCo)
Program abort - Stops the current running program

### CTRL-C (or SHIFT-BREAK on the CoCo)
Interrupt - Reactivates Shell while keeping program running as background task.

### CONTROL-BREAK (ESCAPE)

End-of-File - This key is used to send an end-of-file to programs that read input from the terminal in place of a disk or tape file. It must be the first character on the line in order for it to be recognized.

### CTRL-H (or the Left Arrow key)
Backspace - erase previous character

### CTRL-X (or the Shift key + Left Arrow key)
Line Delete - erases the entire current line.
