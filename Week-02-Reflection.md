# Week 02 Reflection

This week, I worked on the 32 and 64 bit ARM implementations of the tiny clear elf.

I had some trouble figuring out how to load a value into a register, as the architecture uses fixed-size 4-byte instructions, and it requires using 2 different instructions to set a register to a 32-bit value - one to set the lower bits, and one to set the higher bits. It also is a different process on 32-bit vs 64-bit Arm systems, which made figuring it out a bit more complex, but I managed.

I tackled the 64-bit version first, and it took some effort. It was, in some sense, simple, and other than the issue I mentioned above, all of the issues were due to mistakes I made when entering it byte-by-byte - it's easy for me to mistype a byte as `01` instead of `10`, for instance, and not notice it for far too long. Almost any issue will cause a segmentation fault when working at this level, and actually finding the issue can be like finding a hay-colored needle in a stack of needle-sized hay, to torture a metaphor.

Next, I attempted to create the `armel` version, and I did so by adapting the machine code in the `arm64` version, which was a mistake, as the 2 architectures are too different to be able to do that. After starting fresh, no noteworthy issues came up.

Technically, the `armhf` architecture is just the `armel` architecture extended with a floating point unit, but they are 2 different architectures according to Debian, and I'm using Debian's officially supported architecture list as the basis for my list of targets. Because of that, creating the `armhf` build was as simple as running `cp armel/clear armhf/`.

Working on this helped me to better understand the difference between RISC and CISC architectures, thanks to the contrast between these and the x86 family I'd tackled previously.
