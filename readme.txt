                             FNT BUILDER

                 Mugen font compiler by Popov Evgeniy Alekseyevich

                              Version 2.5.4

The program description.

This program lets you create a font for the MUGEN game engine.
This program takes 3 command-line arguments: a graphic file, a text file, and the font file.

Exit codes.

0: The operation was successfully completed.
1: The input file name is empty.
2: The output file name is empty.
3: Can't open the input file.
4: Can't create the output file.
5: Can't close the output file correctly.
6: Can't get the file size!
7: Can't rewind the file!
8: The file is too big.
9: Can't read data!
10: Can't write data!
11: Can't allocate memory.
12: The command-line arguments are invalid!

License.

This program is distributed under the GNU GENERAL PUBLIC LICENSE (version 2 or later) terms.

The supported operating system list.

This program can be built under one of the following operating systems:

Unix-like system.
Haiku.
Microsoft Windows 2000 or higher.

The source code.

The code was compiled under Open Watcom.
But you can compile it with any modern C compiler.
The source code can be compiled for a wide range of operating systems, but you need to create a makefile or a build script by yourself.
I provide only two things: the binary file for Windows and the makefile for Linux.

Install and uninstall under Linux.

Follow these steps:

1. Extract the content of the source code archive.
2. Open a terminal and go to the source code directory.
3.
Run as root to install: make install
Run as root to uninstall: make uninstall

Version history.

1.0: The initial version.
1.1: The small changes in the source code. The program was recompiled under Open Watcom.
1.2-1.9: The small changes in the source code.
2.0: The source code has been improved. Linux support has been added.
2.0.1-2.0.2: The small changes in source code.
2.0.2.0.1: The documentation has been updated.
2.0.3-2.0.5: The small changes.
2.0.5.1: The makefile has been updated.
2.0.6: The small changes.
2.0.7-2.0.8: The small bug has been fixed.
2.0.9-2.1: The small changes.
2.1.0.1-2.1.0.2: The makefile has been updated.
2.2-2.2.2: The small changes.
2.2.3: Visual C++ support has been improved.
2.2.3.1: The documentation has been updated.
2.2.4: The small changes.
2.2.4.1-2.2.4.2: The documentation has been updated.
2.2.5: The source code was recompiled under Tiny C Compiler.
2.2.5.1: The makefile has been updated.
2.2.6: The small changes.
2.2.6.1: The documentation has been updated.
2.2.7: The small changes.
2.2.7.1: The documentation has been updated.
2.2.8: The compilation process has been improved.
2.2.9-2.3.2: The small changes.
2.3.3: The code portability has been improved.
2.3.4: The small bug has been fixed.
2.3.5-2.3.7: The small changes.
2.3.8: The small bug has been fixed.
2.3.9-2.4.2: The small changes.
2.4.3: The file processing has been improved.
2.4.4: The small changes.
2.4.5: The small bug has been fixed.
2.4.6-2.4.7: The small changes.
2.4.8: The small bug has been fixed.
2.4.9-2.5: The file processing has been improved.
2.5.1-2.5.2: The small changes.
2.5.2.1: The documentation has been updated.
2.5.3: The file processing has been improved.
2.5.4: The small changes.