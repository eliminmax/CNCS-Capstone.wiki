# Deliverable 1

The aim of this sprint was to complete the "Tiny Clear Elf" binaries for the non-x86 architectures officially supported by Debian Bullseye. These binaries are minimal binaries made in a minimal environment, with the goal of getting them down to the bare minimum size needed to do 2 things: write a 10-byte control sequence to the standard output to clear the terminal window and scroll back buffer, and exit with exit code zero.

## Deliverable Statement

Implement tiny-clear-elf binaries for the 6 or 7\* remaining architectures planned. tiny-clear-elf binaries are defined as follows:

* ELF executables with properly-structured ELF header and Phdr, but no section header, made in the vi-like hed hex editor
* less than 256 bytes, assuming that's possible within the constraints of the architecture, otherwise as small as possible.
* only makes 2 Linux syscalls, one of which writes "`␛[H␛[J␛3J`" to STDOUT, and the other exiting with error code 0. No extra functionality, and no parsing of arguments

## Objectives

\* armhf and armel are technically the same architecture, but armhf can take advantage built-in support for hardware floating point calculations, which not all arm processors have. Debian has separate repository architectures for the two, and I took my list of architectures to target from the list of architectures that the current stable release supports. The same binary will be used for both in this project, because I don't see how the `write` and `exit` syscalls would need to deal with floats.

* [x] Kickoff meeting
* [x] Week 1 work
  * [x] armel/armhf implementation
  * [x] aarch64 implementation
* [x] Week 2 work
  * [x] ppc64el implementation
  * [x] s390x implementation
* [x] Week 3 work
  * [x] mips64el implementation
  * [x] mipsel implementation
* [x] Demo
  * [x] run binaries with QEMU and binfmt_misc

## References

https://github.com/eliminmax/CNCS-Capstone/wiki/Resources-and-References#tiny-clear-elf

## Project Board

https://github.com/users/eliminmax/projects/3?pane=issue&itemId=16572130

## Documentation

The following are per-executable READMEs that extensively document the functionality of every single byte.

* [amd64](https://github.com/eliminmax/tiny-clear-elf/blob/main/amd64/README.md)
* [arm64](https://github.com/eliminmax/tiny-clear-elf/blob/main/arm64/README.md)
* [armel](https://github.com/eliminmax/tiny-clear-elf/blob/main/armel/README.md)/[armhf](https://github.com/eliminmax/tiny-clear-elf/blob/main/armhf/README.md)
* [i386](https://github.com/eliminmax/tiny-clear-elf/blob/main/i386/README.md)
* [mips64el](https://github.com/eliminmax/tiny-clear-elf/blob/main/mips64el/README.md)
* [mipsel](https://github.com/eliminmax/tiny-clear-elf/blob/main/mipsel/README.md)
* [ppc64el](https://github.com/eliminmax/tiny-clear-elf/blob/main/ppc64el/README.md)
* [s390x](https://github.com/eliminmax/tiny-clear-elf/blob/main/s390x/README.md)


The following are notes I wrote as I was working - their quality and accuracy is not guaranteed:
[Notes on MIPS architecture family](https://github.com/eliminmax/tiny-clear-elf/blob/main/docs/arches/MIPS.md)
[Notes on the ELF file format](https://github.com/eliminmax/tiny-clear-elf/blob/main/docs/ELF.md)
[Linux Syscall ABI](https://github.com/eliminmax/tiny-clear-elf/blob/main/docs/Linux-Syscall-ABI.md)
[Initial Notes](https://github.com/eliminmax/tiny-clear-elf/blob/main/docs/Notes.md)
