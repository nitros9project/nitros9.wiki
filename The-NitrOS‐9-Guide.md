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

<p style="margin: 0.0px 0.0px 8.0px 0.0px; font: 20.0px Helvetica; color: #0f374e">The NitrOS-9 file system</p>
<p style="margin: 0.0px 0.0px 9.0px 0.0px; font: 16.0px Helvetica; color: #0f374e">Introduction to the unified input/output system</p>
<p style="margin: 0.0px 0.0px 9.0px 0.0px; font: 12.0px Helvetica; color: #000000">NitrOS-9 has a unified input/output system in which data transfers to ALL I/O devices are performed in almost exactly the same manner, regardless of the particular hardware devices involved. It may seem that the different operational characteristics of the I/O devices might make this difficult. After all, line printers and disk drives behave much differently. However, these differences can mostly be overcome by defining a set of standardized <i>logical functions</i> for all devices and by making all I/O devices conform to these conventions, using software routines to eliminate hardware dependencies wherever possible. This produces a much simpler and more versatile input/output system.</p>
<p style="margin: 0.0px 0.0px 9.0px 0.0px; font: 12.0px Helvetica; color: #000000">NitrOS-9's unified I/O system is based upon logical entities called "I/O paths". Paths are analogous to "software I/O channels" which can be routed from a program to a mass-storage file, any other I/O device, or even another program. Another way to say the same thing is that paths are files, and all I/O devices behave as files.</p>
<p style="margin: 0.0px 0.0px 9.0px 0.0px; font: 12.0px Helvetica; color: #000000">Data transferred through paths may be processed by NitrOS-9 to conform to the hardware requirements of the specific I/O device involved. Data transfers can be either bidirectional (read/write) or unidirectional (read only or write only), depending on the device and/or how the path was established.</p>
<p style="margin: 0.0px 0.0px 9.0px 0.0px; font: 12.0px Helvetica; color: #000000">Data transferred through a path is considered to be a stream of 8-bit binary bytes that have no specific type or value: what the data actually represents depends on how it is used by each program. This is important because it means that NitrOS-9 does not require data to have any special format or meaning.</p>
<p style="margin: 0.0px 0.0px 9.0px 0.0px; font: 12.0px Helvetica; color: #000000">Some of the advantages of the unified I/O system are:</p>
<ul style="list-style-type: disc">
<li style="margin: 0.0px 0.0px 10.0px 0.0px; font: 12.0px Helvetica; color: #000000"><span style="font: 12.0px Symbol"></span>Programs will operate correctly regardless of the particular I/O devices selected and used when the program is actually executed.</li>
<li style="margin: 0.0px 0.0px 10.0px 0.0px; font: 12.0px Helvetica; color: #000000"><span style="font: 12.0px Symbol"></span>Programs are highly portable from one computer to another, even when the computers have different kinds of I/O devices.</li>
<li style="margin: 0.0px 0.0px 10.0px 0.0px; font: 12.0px Helvetica; color: #000000"><span style="font: 12.0px Symbol"></span>I/O can be redirected to alternate files or devices when the program is run, without having to alter the program.</li>
<li style="margin: 0.0px 0.0px 10.0px 0.0px; font: 12.0px Helvetica; color: #000000"><span style="font: 12.0px Symbol"></span>New or special device driver routines can easily be created and installed by the user.</li>
</ul>
<p style="margin: 0.0px 0.0px 9.0px 0.0px; font: 16.0px Helvetica; color: #0f374e">Pathlists: how paths are named</p>
<p style="margin: 0.0px 0.0px 9.0px 0.0px; font: 12.0px Helvetica; color: #000000">Whenever a path is established (or "opened"), NitrOS-9 must be given a description of the "routing" of the path. This description is given in the form of a character string called a "pathlist". It specifies a particular mass-storage file, directory file, or any other I/O device. NitrOS-9 "pathlists" are similar to "filenames" used by other operating systems.</p>
<p style="margin: 0.0px 0.0px 9.0px 0.0px; font: 12.0px Helvetica; color: #000000">The name "pathlist" is used instead of "pathname" or "filename" because in many cases it is a list consisting of more than one name to specify a particular I/O device or file. In order to convey all the information required, a pathlist may include a device name, one or more directory file names and a data file name. Each name within a pathlist is separated by slash "/" characters.</p>
<p style="margin: 0.0px 0.0px 9.0px 0.0px; font: 12.0px Helvetica; color: #000000">Names are used to describe three kinds of things:</p>
<ul style="list-style-type: disc">
<li style="margin: 0.0px 0.0px 10.0px 0.0px; font: 12.0px Helvetica; color: #000000"><span style="font: 12.0px Symbol"></span>Names of Physical I/O Devices</li>
<li style="margin: 0.0px 0.0px 10.0px 0.0px; font: 12.0px Helvetica; color: #000000"><span style="font: 12.0px Symbol"></span>Names of Regular Files</li>
<li style="margin: 0.0px 0.0px 10.0px 0.0px; font: 12.0px Helvetica; color: #000000"><span style="font: 12.0px Symbol"></span>Names of Directory Files</li>
</ul>
<p style="margin: 0.0px 0.0px 9.0px 0.0px; font: 12.0px Helvetica; color: #000000">Names can have one to 29 characters, all of which are used for matching. They may be composed of any combination of the following characters:</p>
<p style="margin: 0.0px 0.0px 9.0px 0.0px; font: 12.0px Helvetica; color: #000000">uppercase letters: A - Z</p>
<p style="margin: 0.0px 0.0px 9.0px 0.0px; font: 12.0px Helvetica; color: #000000">lowercase letters: a - z</p>
<p style="margin: 0.0px 0.0px 9.0px 0.0px; font: 12.0px Helvetica; color: #000000">decimal digits: 0 - 9</p>
<p style="margin: 0.0px 0.0px 9.0px 0.0px; font: 12.0px Helvetica; color: #000000">underscore: _</p>
<p style="margin: 0.0px 0.0px 9.0px 0.0px; font: 12.0px Helvetica; color: #000000">period: . (cannot be the first character)</p>
<p style="margin: 0.0px 0.0px 9.0px 0.0px; font: 12.0px Helvetica; color: #000000">Here are examples of <i>legal</i> names:</p>

raw.data.2 | projectreview.backup
-- | --
reconciliation.report | X042953
RJJones | 22search.bin


<p style="margin: 0.0px 0.0px 4.0px 0.0px; font: 20.0px Helvetica; color: #0f374e">Key Definitions With Hexadecimal Values</p>
<p style="margin: 0.0px 0.0px 10.0px 0.0px; font: 11.0px Courier; color: #000000">NORM<span class="Apple-converted-space">&nbsp; </span>SHFT <span class="Apple-converted-space">&nbsp; </span>CTRL <span class="Apple-converted-space">&nbsp; &nbsp; </span>NORM<span class="Apple-converted-space">&nbsp; </span>SHFT <span class="Apple-converted-space">&nbsp; </span>CTRL <span class="Apple-converted-space">&nbsp; &nbsp; </span>NORM<span class="Apple-converted-space">&nbsp; </span>SHFT <span class="Apple-converted-space">&nbsp; </span>CTRL<span style="font: 12.0px Helvetica"><br>
</span>----<span class="Apple-converted-space">&nbsp; </span>----<span class="Apple-converted-space">&nbsp; </span>------<span class="Apple-converted-space">&nbsp; &nbsp; </span>----<span class="Apple-converted-space">&nbsp; </span>----<span class="Apple-converted-space">&nbsp; </span>------<span class="Apple-converted-space">&nbsp; &nbsp; </span>----<span class="Apple-converted-space">&nbsp; </span>----<span class="Apple-converted-space">&nbsp; </span>------<span style="font: 12.0px Helvetica"><br>
</span>0 30<span class="Apple-converted-space">&nbsp; </span>0 30<span class="Apple-converted-space">&nbsp; &nbsp; &nbsp; </span>--<span class="Apple-converted-space">&nbsp; &nbsp; </span>@ 40<span class="Apple-converted-space">&nbsp; </span>' 60<span class="Apple-converted-space">&nbsp; </span>NUL 00<span class="Apple-converted-space">&nbsp; &nbsp; </span>P 50<span class="Apple-converted-space">&nbsp; </span>p 70<span class="Apple-converted-space">&nbsp; </span>DLE 10<span style="font: 12.0px Helvetica"><br>
</span>1 31<span class="Apple-converted-space">&nbsp; </span>1 21<span class="Apple-converted-space">&nbsp; </span>| <span class="Apple-converted-space">&nbsp; </span>7C<span class="Apple-converted-space">&nbsp; &nbsp; </span>A 41<span class="Apple-converted-space">&nbsp; </span>a 61<span class="Apple-converted-space">&nbsp; </span>SOH 01<span class="Apple-converted-space">&nbsp; &nbsp; </span>Q 51<span class="Apple-converted-space">&nbsp; </span>q 71<span class="Apple-converted-space">&nbsp; </span>DC1 11<span style="font: 12.0px Helvetica"><br>
</span>2 32<span class="Apple-converted-space">&nbsp; </span>" 22<span class="Apple-converted-space">&nbsp; &nbsp; &nbsp; </span>00<span class="Apple-converted-space">&nbsp; &nbsp; </span>B 42<span class="Apple-converted-space">&nbsp; </span>b 62<span class="Apple-converted-space">&nbsp; </span>STX 02<span class="Apple-converted-space">&nbsp; &nbsp; </span>R 52<span class="Apple-converted-space">&nbsp; </span>r 72<span class="Apple-converted-space">&nbsp; </span>DC2 12<span style="font: 12.0px Helvetica"><br>
</span>3 33<span class="Apple-converted-space">&nbsp; </span># 23<span class="Apple-converted-space">&nbsp; </span>- <span class="Apple-converted-space">&nbsp; </span>7E<span class="Apple-converted-space">&nbsp; &nbsp; </span>C 43<span class="Apple-converted-space">&nbsp; </span>c 63<span class="Apple-converted-space">&nbsp; </span>ETX O3<span class="Apple-converted-space">&nbsp; &nbsp; </span>S 53<span class="Apple-converted-space">&nbsp; </span>s 73<span class="Apple-converted-space">&nbsp; </span>DC3 13<span style="font: 12.0px Helvetica"><br>
</span>4 34<span class="Apple-converted-space">&nbsp; </span>$ 24<span class="Apple-converted-space">&nbsp; &nbsp; &nbsp; </span>00<span class="Apple-converted-space">&nbsp; &nbsp; </span>0 44<span class="Apple-converted-space">&nbsp; </span>d 64<span class="Apple-converted-space">&nbsp; </span>EOT 04<span class="Apple-converted-space">&nbsp; &nbsp; </span>T 54<span class="Apple-converted-space">&nbsp; </span>t 74<span class="Apple-converted-space">&nbsp; </span>DC4 14<span style="font: 12.0px Helvetica"><br>
</span>5 35<span class="Apple-converted-space">&nbsp; </span>% 25<span class="Apple-converted-space">&nbsp; &nbsp; &nbsp; </span>00<span class="Apple-converted-space">&nbsp; &nbsp; </span>E 45<span class="Apple-converted-space">&nbsp; </span>e 65<span class="Apple-converted-space">&nbsp; </span>END O5<span class="Apple-converted-space">&nbsp; &nbsp; </span>U 55<span class="Apple-converted-space">&nbsp; </span>u 75<span class="Apple-converted-space">&nbsp; </span>NAK 15<span style="font: 12.0px Helvetica"><br>
</span>6 36<span class="Apple-converted-space">&nbsp; </span>&amp; 26<span class="Apple-converted-space">&nbsp; &nbsp; &nbsp; </span>00<span class="Apple-converted-space">&nbsp; &nbsp; </span>F 46<span class="Apple-converted-space">&nbsp; </span>f 66<span class="Apple-converted-space">&nbsp; </span>ACK 06<span class="Apple-converted-space">&nbsp; &nbsp; </span>V 56<span class="Apple-converted-space">&nbsp; </span>V 76<span class="Apple-converted-space">&nbsp; </span>SYN 16<span style="font: 12.0px Helvetica"><br>
</span>7 37<span class="Apple-converted-space">&nbsp; </span>' 27<span class="Apple-converted-space">&nbsp; &nbsp; &nbsp; </span>5E<span class="Apple-converted-space">&nbsp; &nbsp; </span>G 47<span class="Apple-converted-space">&nbsp; </span>g 67<span class="Apple-converted-space">&nbsp; </span>BEL O7<span class="Apple-converted-space">&nbsp; &nbsp; </span>W 57<span class="Apple-converted-space">&nbsp; </span>w 77<span class="Apple-converted-space">&nbsp; </span>ETB 17<span style="font: 12.0px Helvetica"><br>
</span>8 38<span class="Apple-converted-space">&nbsp; </span>( 28<span class="Apple-converted-space">&nbsp; </span>[ <span class="Apple-converted-space">&nbsp; </span>5B<span class="Apple-converted-space">&nbsp; &nbsp; </span>H 48<span class="Apple-converted-space">&nbsp; </span>h 68<span class="Apple-converted-space">&nbsp; </span>BSP 08<span class="Apple-converted-space">&nbsp; &nbsp; </span>X 58<span class="Apple-converted-space">&nbsp; </span>x 78<span class="Apple-converted-space">&nbsp; </span>CAN 18<span style="font: 12.0px Helvetica"><br>
</span>9 39<span class="Apple-converted-space">&nbsp; </span>) 29<span class="Apple-converted-space">&nbsp; </span>] <span class="Apple-converted-space">&nbsp; </span>5D<span class="Apple-converted-space">&nbsp; &nbsp; </span>I 49<span class="Apple-converted-space">&nbsp; </span>i 69<span class="Apple-converted-space">&nbsp; </span>HT<span class="Apple-converted-space">&nbsp; </span>O9<span class="Apple-converted-space">&nbsp; &nbsp; </span>Y 59<span class="Apple-converted-space">&nbsp; </span>y 79<span class="Apple-converted-space">&nbsp; </span>EM<span class="Apple-converted-space">&nbsp; </span>19<span style="font: 12.0px Helvetica"><br>
</span>: 3A<span class="Apple-converted-space">&nbsp; </span>* 2A<span class="Apple-converted-space">&nbsp; &nbsp; &nbsp; </span>00<span class="Apple-converted-space">&nbsp; &nbsp; </span>J 4A<span class="Apple-converted-space">&nbsp; </span>j 6A<span class="Apple-converted-space">&nbsp; </span>LF<span class="Apple-converted-space">&nbsp; </span>CA<span class="Apple-converted-space">&nbsp; &nbsp; </span>Z 5A<span class="Apple-converted-space">&nbsp; </span>z 7A<span class="Apple-converted-space">&nbsp; </span>SUM 1A<span style="font: 12.0px Helvetica"><br>
</span>; 3B<span class="Apple-converted-space">&nbsp; </span>+ 2B<span class="Apple-converted-space">&nbsp; &nbsp; &nbsp; </span>00<span class="Apple-converted-space">&nbsp; &nbsp; </span>K 4B<span class="Apple-converted-space">&nbsp; </span>k 6B<span class="Apple-converted-space">&nbsp; </span>VT<span class="Apple-converted-space">&nbsp; </span>OB<span style="font: 12.0px Helvetica"><br>
</span>, 2C<span class="Apple-converted-space">&nbsp; </span>&lt; 3C<span class="Apple-converted-space">&nbsp; </span>{ <span class="Apple-converted-space">&nbsp; </span>7B<span class="Apple-converted-space">&nbsp; &nbsp; </span>L 4C<span class="Apple-converted-space">&nbsp; </span>l 6C<span class="Apple-converted-space">&nbsp; </span>FF<span class="Apple-converted-space">&nbsp; </span>0C<span style="font: 12.0px Helvetica"><br>
</span>- 2D<span class="Apple-converted-space">&nbsp; </span>= 3D<span class="Apple-converted-space">&nbsp; </span>- <span class="Apple-converted-space">&nbsp; </span>5F<span class="Apple-converted-space">&nbsp; &nbsp; </span>M 4D<span class="Apple-converted-space">&nbsp; </span>m 6D<span class="Apple-converted-space">&nbsp; </span>CR<span class="Apple-converted-space">&nbsp; </span>00<span style="font: 12.0px Helvetica"><br>
</span>. 2E<span class="Apple-converted-space">&nbsp; </span>&gt; 3E<span class="Apple-converted-space">&nbsp; </span>} <span class="Apple-converted-space">&nbsp; </span>7D<span class="Apple-converted-space">&nbsp; &nbsp; </span>N 4E<span class="Apple-converted-space">&nbsp; </span>n 6E<span class="Apple-converted-space">&nbsp; </span>CO<span class="Apple-converted-space">&nbsp; </span>CE<span style="font: 12.0px Helvetica"><br>
</span>/ 2F<span class="Apple-converted-space">&nbsp; </span>? 3F<span class="Apple-converted-space">&nbsp; </span>\ <span class="Apple-converted-space">&nbsp; </span>5C<span class="Apple-converted-space">&nbsp; &nbsp; </span>O 4F<span class="Apple-converted-space">&nbsp; </span>o 6F<span class="Apple-converted-space">&nbsp; </span>CI<span class="Apple-converted-space">&nbsp; </span>OF<span style="font: 12.0px Helvetica"><br>
<br>
<br>
</span><span class="Apple-converted-space">&nbsp; &nbsp; &nbsp; &nbsp; </span>FUNCTION KEYS<span style="font: 12.0px Helvetica"><br>
<br>
</span><span class="Apple-converted-space">&nbsp; &nbsp; &nbsp; &nbsp; </span>NORM<span class="Apple-converted-space">&nbsp; </span>SHFT<span class="Apple-converted-space">&nbsp; </span>CTRL<span style="font: 12.0px Helvetica"><br>
</span><span class="Apple-converted-space">&nbsp; &nbsp; &nbsp; &nbsp; </span>----<span class="Apple-converted-space">&nbsp; </span>----<span class="Apple-converted-space">&nbsp; </span>----<span style="font: 12.0px Helvetica"><br>
</span><span class="Apple-converted-space">&nbsp;</span>BREAK <span class="Apple-converted-space">&nbsp; </span>05<span class="Apple-converted-space">&nbsp; &nbsp; </span>03<span class="Apple-converted-space">&nbsp; &nbsp; </span>1B<span style="font: 12.0px Helvetica"><br>
</span><span class="Apple-converted-space">&nbsp;</span>ENTER <span class="Apple-converted-space">&nbsp; </span>0D<span class="Apple-converted-space">&nbsp; &nbsp; </span>0D<span class="Apple-converted-space">&nbsp; &nbsp; </span>0D<span style="font: 12.0px Helvetica"><br>
</span><span class="Apple-converted-space">&nbsp;</span>SPACE <span class="Apple-converted-space">&nbsp; </span>20<span class="Apple-converted-space">&nbsp; &nbsp; </span>20<span class="Apple-converted-space">&nbsp; &nbsp; </span>20<span style="font: 12.0px Helvetica"><br>
</span><span class="Apple-converted-space">&nbsp; </span>&lt;- <span class="Apple-converted-space">&nbsp; &nbsp; </span>08<span class="Apple-converted-space">&nbsp; &nbsp; </span>18<span class="Apple-converted-space">&nbsp; &nbsp; </span>10<span style="font: 12.0px Helvetica"><br>
</span><span class="Apple-converted-space">&nbsp; </span>-&gt; <span class="Apple-converted-space">&nbsp; &nbsp; </span>09<span class="Apple-converted-space">&nbsp; &nbsp; </span>19<span class="Apple-converted-space">&nbsp; &nbsp; </span>11<span style="font: 12.0px Helvetica"><br>
</span><span class="Apple-converted-space">&nbsp; </span>v<span class="Apple-converted-space">&nbsp; &nbsp; &nbsp; </span>0A<span class="Apple-converted-space">&nbsp; &nbsp; </span>1A<span class="Apple-converted-space">&nbsp; &nbsp; </span>12<span style="font: 12.0px Helvetica"><br>
</span><span class="Apple-converted-space">&nbsp; </span>^<span class="Apple-converted-space">&nbsp; &nbsp; &nbsp; </span>0C<span class="Apple-converted-space">&nbsp; &nbsp; </span>1C<span class="Apple-converted-space">&nbsp; &nbsp; </span>13</p>