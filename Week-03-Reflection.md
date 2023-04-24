# Capstone Reflection - Week 03

This week, I worked on 2 things - I replaced one of the instructions in the i386 and amd64 Tiny Clear Elf implementations - it had been a 5-byte `mov` instruction to set a register to 0 (`edi` for the 64-bit version, and `ebx` for the 32-bit one) with an instruction to `xor` the register against its own contents, which would set it to 0 no matter what, but was a 2-byte instruction, shaving 3 bytes off of each of the two. This required me to update other things within the file - specifically, the offset of the content to print, and the size of the segment in memory and in the file. The change was fairly smooth.

The far bigger challenge was creating the `ppc64el` and `s390x` implementations. These 2 architectures, while originating under very different circumstances, are currently almost exclusively used within IBM mainframes.

IBM's documentation was great, but finding it was challenging.

## ppc64el

This was a challenge, because of an assumption I had made based on working with the x86 and arm families before this.

In x86-family instruction sets, the simplest way to set the contents of a register to a specific value is with the `mov` instruction, and, while ARM is a bit more complex, it still uses the `mov` instruction and a few variations of it to set a register to a specific value.

I was trying to find the equivalent instruction for PowerPC systems, but could not. It turns out that the approach to setting a value is completely different.

Much like Arm systems, I had to set the registers in multiple stages - first, set the lower bits by adding their intended value to 0 with the `addi` (Add Immediate) instruction, then set their higher bits with `addis` (Add Immediate Shifted).

In all but one case, the values I loaded fit entirely within the lower bits, but when I had to set the memory address of the data to print, which was `0x1009c`, I had to first set the lower bits to `0x9c`, then set the higher bits to `0x1`. The instructions for that were `9c008038` and `0100843c`, which has the mnemonics `addi r4, 0x9c` and `addis r4, r4, 1` respectively.

Once I figured that out, it was smooth sailing.

## s390x

`s390x` had a few quirks. Like PowerPC, its instruction for setting registers was not called `mov`, but now that I knew to be prepared for that, it was a non-issue. It was the only big-endian architecture I targeted, but that was not a big deal.

Normally, the way the system call interface works is that an instruction is run that transitions a process into kernel mode. The kernel then reads the syscall number from one register, and the arguments for the syscall from another list of registers, before executing the system call, setting a register to the return value of the syscall, and transitioning back.

The specific instruction to transition, the number/s associated with a given syscall, and the registers used all depend on the architecture - the `syscall(2)` man page from the Linux man-pages project details all of that.

That man page has an interesting note about the `s390` and `s390x` architectures. Normally, the syscall instruction for those architectures would be `0a00` (mnemonic `svc 0`), but the man page mentions that if the syscall number is less than 256, you can pass it directly as the second byte of the instruction. The `s390x` numbers for the write and exit syscalls are 4 and 1 respectively, so I was able to shave off a few bytes.

All in all, this one was a breeze.
