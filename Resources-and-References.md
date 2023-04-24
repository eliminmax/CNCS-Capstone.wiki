# Resources and References

This document contains an annotated list of tools and resources I used throughout the capstone project.

## Tiny Clear Elf

* [A Whirlwind Tutorial on Creating Really Teensy ELF Executables for Linux](https://www.muppetlabs.com/~breadbox/software/tiny/teensy.html)
  * A major help in getting started with my understanding of the structure of a minimal ELF executable
* [Github Gist: fnky/ANSI.md](https://gist.github.com/fnky/458719343aabd01cfb17a3a4f7296797)
  * Information about ANSI escape sequences that I used to develop the `\e[H\e[J\e[3J` sequence used across terminals
* [Debian Wiki: SupportedArchitectures](https://wiki.debian.org/SupportedArchitectures)
  * Information about the available Debian ports
* [Debian Wiki: ArchitectureSpecificsMemo](https://wiki.debian.org/ArchitectureSpecificsMemo)
  * Information about the various architectures officially or unofficially supported by Debian
* [Marcin Juszkiewicz's Syscall Table](https://marcin.juszkiewicz.com.pl/download/tables/syscalls.html)
  The numbers associated with each Linux system call on "several" architectures.

### Documentation on specific architectures

* [MIPS Assembly (WikiBooks)](https://en.m.wikibooks.org/wiki/MIPS_Assembly)
* [OSDev Wiki - CPU Registers x86-64](https://wiki.osdev.org/CPU_Registers_x86-64)
* [MIPS64 instruction set guide](https://s3-eu-west-1.amazonaws.com/downloads-mips/documents/MD00087-2B-MIPS64BIS-AFP-6.06.pdf)
* [IBM z/Architecture Reference Summary](https://www.ibm.com/support/pages/sites/default/files/2021-05/SA22-7871-10.pdf)
* [PowerISA](https://ibm.ent.box.com/s/1hzcwkwf8rbju5h9iyf44wm94amnlcrv)
* [ARM Assembly By example](https://armasm.com/docs/)
* [Instruction Set Assembly Guide for Armv7 and earlier Arm architectures Reference Guide](https://developer.arm.com/documentation/100076/0200/a32-t32-instruction-set-reference/a32-and-t32-instructions/)

### Man pages

I made extensive use of the information found in a few man pages, which, on my Debian laptop installation, are provided by either the `manpages` and `manpages-dev` packages

#### from `manpages`

* [ELF(5)](https://manpages.debian.org/bullseye/manpages/elf.5.en.html)

#### from `manpages-dev`

* [_EXIT(2)](https://manpages.debian.org/bullseye/manpages-dev/_Exit.2.en.html)
* [WRITE(2)](https://manpages.debian.org/bullseye/manpages-dev/write.2.en.html)
* [SYSCALLS(2)](https://manpages.debian.org/bullseye/manpages-dev/syscalls.2.en.html)
* [SYSCALL(2)](https://manpages.debian.org/bullseye/manpages-dev/syscall.2.en.html)

### StackOverflow Answers

I found the following StackOverflow answers helpful in the Tiny Clear Elf project

* [user786653's answer to the question "How to generate plain binaries like nasm -f bin with the GNU GAS assembler?"](https://stackoverflow.com/a/6829145)
* [user Ciro Santilli OurBigBook.com's answer to "How to compile an assembly file to a raw binary (like DOS .com) format with GNU assembler (as)?"](https://stackoverflow.com/a/32237064)
* [Andreas Fester's answer to the questions "Recieving (sic) 32-bit registers from 64-bit nasm code"](https://stackoverflow.com/a/26505463)
* [user DieDummheitInPerson's answer to the question "What is the smallest x86_64 Hello World ELF binary?"](https://stackoverflow.com/a/72943538)

<details><summary>Note about DieDummheitInPerson' answer</summary>
Upon reviewing my notes, resources, and work, I noticed a striking similarity between DieDummheitInPerson's Hello World program and my amd64 Tiny Clear Elf executable, which I feel I should acknowledge.

I'd used DieDummheitInPerson's program to test my understanding of the structure of an ELF file, by documenting every individual byte's purpose within my notes (specifically, [here](https://github.com/eliminmax/tiny-clear-elf/blob/main/docs/Notes.md#bringing-it-all-together---real-world-example)).

It is clear that I was rather familiar with that program after doing that, and by looking at the timestamps of the individual Git commits, I had looked into it in depth before completing the amd64 Tiny Clear Elf, at minimum.

The reason for the similarities is the similar program goals - both printing a terminal control sequence to clear the screen and printing `Hello, world!\n\0` would just involve a `write` syscall to write to STDOUT, followed by an `exit` syscall.

Both I and DieDummheitInPerson had the file loaded into memory at address `0x010000`. Quick testing with the memory addresses `0x000000`, `0x010000`, `0x020000`, and so on, through address `0x0f0000`, confirms my recollection that using memory address `0x000000` results in a segmentation fault, and given that all of the addresses offsets that either program deals with are less than 1 byte in size, having the lower 2 bytes of the initial address has a kind of logic to it - you have the offset, followed by a null byte, followed by the initial memory address (due to little-endianness), so it makes the math simpler. The registers are loaded in a fairly logical order - the syscall number, then the syscall arguments, in that order. The remaining similarities are because of the initial memory offset, or the structure of an ELF file.

That said, I'm writing this 6 months out, and it's possible that, after attempting to use a different memory address and hitting a segmentation fault, I just used the same address as an example I knew would work, because I knew that it would work, and did not fully understand how virtual address mapping works.

I later used the initial offset `0x010000` for the other 64-bit executables, and `0x020000` for the 32-bit ones. I do not remember my reasoning for not using the same address for the 32-bit executables - it would have worked.
</details>

### Miscellaneous Tools

In addition to utilizing the resources mentioned above, I made extensive use of the following tools for this project:

* [hed](https://github.com/fr0zn/hed) - a "vim like hex editor" 
* [radare2](https://github.com/radareorg/radare2) - a "UNIX-like reverse engineering framework and command-line toolset"

## EvilTCC

* [Reflections on Trusting Trust](https://www.cs.cmu.edu/~rdriley/487/papers/Thompson_1984_ReflectionsonTrustingTrust.pdf)
  * The paper based on the lecture that first brought the concept of a malicious compiler into somewhat public conciousness.
* [Tiny C Compiler Reference Documentation § 8 Developer's guide](https://bellard.org/tcc/tcc-doc.html#devel)
  * Discusses the internal structure of the Tiny C Compiler, and helped me understand enough of the codebase to implement EvilTCC
* [The Development of the C Language](https://www.bell-labs.com/usr/dmr/www/chist.html)
  * A personal reflection on the history and context of the origins of C, written by Dennis "dmr" Richie himself - provided a great deal of 
* [cplusplus.com: Forum: Unix/Linux Programming: a program that prints itself](https://cplusplus.com/forum/unices/14588/#msg71682)
  * A forum post by user 'chrisname', presenting the source code for a quine program and attributing it to Wikipedia. The code in question is no longer present on the current version of the page, but is present in the page as it existed at the time of the forum post - see [here](https://en.wikipedia.org/w/index.php?title=Quine_%28computing%29&oldid=303691283#C) for the then-current revision's relevant section.
* [(Video) Reflections on Trusting Trust - Computerphile](https://youtu.be/SJ7lOus1FzQ)
  * A video in which Professor David Brailsford, an early adopter of Unix in the UK, and regular contributor to the Computerphile Youtube channel, discusses the Trusting Trust lecture - it was what first brought it to my attention.
