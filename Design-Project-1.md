# Design Project 1

## Deliverable Statement

Create minimal implementation of the `clear` command that does the following: clears the terminal, including the scrollback, using xterm escape sequences, exits cleanly, contains a properly-formatted ELF file header, and fits in less than 256 bytes.

## Objectives

1. Create a pair of valid, functional ELF (Executable and Linkable Format) programs with the following properties:
 * [x] use Linux syscalls to print an escape sequence that clears the terminal window and scrollback to standard output
 * [x] made using nothing but a basic hex editor, a handful of man pages, and online documentation and demonstrations.

One should be in the x86_64/amd64 instruction set, and the other should be in the i386 instruction set.

2. [x] Document the meaning/purpose of every individual byte within each of the two executables.

3. [x] Document the Linux syscall interface and the CPU registers it uses.

## References

[Personal Notes on the Tiny Clear Elf project](https://github.com/eliminmax/tiny-clear-elf/blob/main/docs/Notes.md)

[amd64 tiny-clear-elf](https://github.com/eliminmax/tiny-clear-elf/tree/main/amd64)

[i386 tiny-clear-elf](https://github.com/eliminmax/tiny-clear-elf/tree/main/i386)

