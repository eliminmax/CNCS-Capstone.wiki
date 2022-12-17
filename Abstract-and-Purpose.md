# ABSTRACT

Computers run the modern world. From smartphones to servers to embedded devices, they take many forms, and can be used in diverse ways. They are also unimaginably complex, and typically, even the most tech-savvy computer users will have several layers of abstraction between them and the details of their computers' operations - from GUIs and scripting languages, down to the world of terminals and their modern emulators, and beyond, so much abstracted away. While this enables much more user-friendly operation of computers, it requires those users to trust that the tools and abstractions that they use are faithfully acting out their orders. This capstone will explore one of the most foundational layers in the tower of abstraction of modern computing - the way source code becomes executables, and how those executables are loaded and interpreted as instructions. It will also explore how the trust can be betrayed, and computers can be made to betray their users.

## Problem/Research Statement

Linux systems are everywhere - with a majority of the smartphone market captured by Android, and an overwhelming majority of internet servers and much of its critical infrastructure, all running the on systems built around the Linux kernel. The way that native programs are structured on Linux, FreeBSD, and many other systems use the Executable and Linking Format - or ELF, file structure to instruct the operating system kernel where in the file to find the machine-readable code, text data, external dependencies, and more. Human-readable source code is translated into machine code and stored in the ELF format (or any of countless other formats) by a compiler. How do compilers take something like the classic hello world program, which simply writes "Hello, world!" (hence the name), and translate it into something machines understand, and why is the machine-readable code sometimes more than 12,000 times larger than the source code? From a more sinister angle, how can that be weaponized?


## Purpose Statement

The purpose of this project is to develop an understanding of the ELF file format, the behavior of compilers, signs of anomalies that could indicate that a binary might be malicious, and develop an implementation of the so-called "Trusting Trust" attack described by Ken Thompson, the original creator of Unix, in which a compiler "miscompiles" specific code to add in malicious functionality not in the source code.

This will also give the researcher the opportunity to look into the differences between different CPU instruction set architectures, and the way executables for one instruction set can be run on hardware that implements a different, incompatible instruction set.
