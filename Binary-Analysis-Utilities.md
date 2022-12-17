# Binary Analysis Utilities


This is a list of binary analysis utilities I looked at for Design Project 2, and my notes about them


## GNU Binutils

`objdump` is not able to disassemble my tiny clear elf:


command:
```sh
objdump --disassemble-all /usr/local/bin/clear
```

output:
```

/usr/local/bin/clear:     file format elf64-x86-64

```

So insightful.

Clearly not sufficient for my purposes if it can't disassemble my tiny clear elf.



## LLVM 

There are 3 versions of LLVM in Debian Bullseye's main repository, each of which comes with its own version of `objdump`. Unfortunately, they all have input that is quite similar to the GNU Binutils `objdump`:

command:
```sh
llvm-objdump-9 --disassemble-all /usr/local/bin/clear
```

output:
```

/usr/local/bin/clear:	file format ELF64-x86-64

```

command:
```sh
llvm-objdump-11 --disassemble-all /usr/local/bin/clear
```

output:
```

/usr/local/bin/clear:	file format elf64-x86-64

```


command:
```sh
llvm-objdump-13 --disassemble-all /usr/local/bin/clear
```

output:
```

/usr/local/bin/clear:	file format elf64-x86-64
```
11153032
The only differences between the different versions' output are the capitalization of the file format identifier and the amount of whitespace

I don't think that any of them are all that great for my purposes. `readelf` could offer potentially useful info, but I'd rather not try to come up with an ad hoc custom parser. It seems like there's a proposed patch for `llvm-readelf` that would add just that, but it's not yet merged.


## jsonelf

The attempt to find a way to get a version of `readelf` with JSON output brought me to `jsonelf`, which aims to be just that.

I was excited for all of 5 minutes, but the I found a few issues:

* It comes with Makefile that is hard-coded to install it to `${DESTDIR}/usr/bin/jsonelf`, which is not great
* It segfaults when examining several of the malware samples
   * Granted, this seems to happen when either the entry point is malformed, or is at a byte index larger than the size of the file itself, but that still means it's not suited for analyzing malicious, possibly anomalous binaries.

## Netwide Disassembler

I was considering using this disassembler in tandem with jsonelf to disassemble the binary, but it difficult to get it to work on just the executable segments of an ELF file, it was difficult to use in scripts for bulk analysis, and I don't have a great grasp on assembly - I can barely stumble through an assembly hello world (or tiny clear elf), but 


## Radare2

I forget how I first learned about this one, but it started out as a hex editor and a binary debugger, but was massively rewritten to be a full-fledged reverse-engineering toolkit. It's a bit confusing to use, but very robust.

I did not want to use it because I can't make sense of everything going on with it, but it comes with `rabin2`, which is like `readelf` on steroids. `rabin2` also supports JSON output if given the `-j` flag.

It also comes with `rasm2`, which is and advanced dis/assembler

# References

[LLVM patch: Add JSON output skeleton to llvm-readelf](https://reviews.llvm.org/D111658)
[`man llvm-objdump`](https://manpages.org/llvm-objdump)
[`man ndisasm`](https://manpages.org/ndisasm)
[`man objdump`](https://manpages.org/objdump)
[`man rabin2`](https://manpages.org/rabin2)
[`man rasm2`](https://manpages.org/rasm2)
[tiny clear elf notes](https://github.com/eliminmax/tiny-clear-elf/blob/main/docs/Notes.md)

