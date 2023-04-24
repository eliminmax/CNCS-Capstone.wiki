# Reflections (on my Capstone, Primarily (But not Exclusively))

## Tiny Clear Elf

```
 ___________________________________________
/    _|_o._      _                   _  __  \
|     |_|| |\/__| |___ __ _ _ _  ___| |/ _| |
|   /\      // _| / -_) _` | '_|/ -_) |  _| |
| <(oo)>     \__|_\___\__,_|_|  \___|_|_|   |
\___________________________________________/
```

While working on this capstone, I learned a great deal about the way binaries and processes work, and the foundations of modern computing technology. Going in, I knew how to program with high-level languages, and was fairly good at it, but I had no real understanding of how the hardware, operating system, and interpreter all came together to make a python script work.

I could probably explain it, if asked, but I did not have an intuitive *understanding* of it.

The two projects I worked on, Tiny Clear Elf and EvilTCC, were quite different, but together, they helped me to cement a clear, intuitive sense of how many modern technologies work, in a deeper, close-to-the-metal sense.

For Tiny Clear Elf, I created 8 different binaries for 9 different CPU architectures, each of which called 2 different Linux system calls - `write` and `exit`. All 8 were made in a minimal, Vim-inspired text editor known as `hed`.

While working on it, I learned about the basic structure of 9 different CPU architectures from 5 different families, endianness, the system call interface, the ELF binary format, and the way the Linux kernel maps a binary into memory before executing it.

I also learned to use some tools from the Radare2 reverse-engineering and debugging toolkit, such as `rasm2`, a simple dis/assembler; `rabin2`, a command-line tool for extracting information about binary files; and `r2`, an interactive binary analyzer and debugger.

I also made some small improvements to the tools I've mentioned - nothing major, just some changes to the installation tools. For `hed`, I modified the Makefile to install binaries to `/usr/local/bin` rather than `/usr/bin`, and I modified `r2env`, a tool to manage Radare2 installations, to use GitHub's API to determine available releases, rather than use a hard-coded list that was often out-of-date. Both of these changes have been merged into the upstream projects.

## EvilTCC

```
┌──────────────────────────────────────────────────┐
│ ▄▄▄▄▄▄          ▀    ▀▀█   ▄▄▄▄▄▄▄   ▄▄▄    ▄▄▄  │
│ █      ▄   ▄  ▄▄▄      █      █    ▄▀   ▀ ▄▀   ▀ │
│ █▄▄▄▄▄ ▀▄ ▄▀    █      █      █    █      █      │
│ █       █▄█     █      █      █    █      █      │
│ █▄▄▄▄▄   █    ▄▄█▄▄    ▀▄▄    █     ▀▄▄▄▀  ▀▄▄▄▀ │
└──────────────────────────────────────────────────┘
Backdooring compilers and hacking Nano since 2023
```
My other project, EvilTCC, was a rather different beast. I had not done any significant work in C before this project, and I did not have a clear understanding of the way C handles memory or file I/O.

I wrote a lot about what I learned for this project, and how I implemented it, and the challenges I faced, in a semi-comedic\* informal write-up. That write-up is currently in a public Github Gist, available [here](https://gist.github.com/eliminmax/1f83b22d19e23f5ac1f05a2dbc7d671e) at time of writing, though I may take down that Gist and upload my write-up to my personal site. I will update the Gist with a link to its new home should that happen.

In that write-up, I discuss some of the particular mistakes I made when planning out the implementation of TCC, and the way I addressed them.

While not part of this capstone, building a Linux From Scratch system, and tweaking it to suit my workflow, starting in early mid-fall of 2022 and continuing until mid-January 2023, helped me develop an understanding of the structure of a Unix-like system, and I'd argue that, when taken alongside my Tiny Clear Elf and EvilTCC projects, it forms a set of projects that have helped my to truly understand how a Unix-like system works, and why it was designed that way. While I personally find that to be interesting enough to be worth it for the knowledge and understanding alone, I also believe that it can help make me far more effective at the kind of work I would like to do - namely, Linux system administration with a focus on security.

\* for my strange sense of humor, at least.

## What I'd do differently

> 6 hours of debugging can save you 5 minutes of reading documentation

The oldest iteration of that quote that I could find within a brief 15 minutes of search was [this tweet](https://twitter.com/jcsrb/status/1392459191353286656), but it does a great job explaining the issues I ran into.

For Tiny Clear Elf, while I made extensive reference to the documentation for the ELF format and the Linux system call interface, I did not spend nearly enough time with the documentation for the individual CPU architectures, preferring to jump right in.

Even then, the approach I took was not very well planned - I tried to understand the ELF header, the program header table, and the machine code, in that order, but I should have started with the machine code, as it is the only one of the three that can be understood in isolation. I should have started with MIPS, the last family of architectures I worked on, rather than x86_64, as it was the easiest to understand, and helped me to understand the previous architectures better, between its more straightforward design and its well-written, well-organized documentation.

While I did not know what I did not know, I was aware that MIPS was a preferred architecture for teaching the concepts involved in assembly, due to its relative simplicity.

As for EvilTCC, I should have read the *Reflections on Trusting Trust* paper a bit more closely. I knew Thompson had discussed quines before unveiling his compiler hack concept, but managed to overlook the part where he indicated that having a quine capable of including extra code beyond the code it uses was a prerequisite to pulling off the attack, and missed the logical connection between quines and self-perpetuating compiler backdoors.

I quickly realized the need for quine-like functionality while planning out my approach to implementing EvilTCC. While the real challenge was actually implementing it, not realizing that it was needed, while I was rereading the paper while preparing to present EvilTCC, I realized I could have avoided some of the effort I'd spent planning the logical structure of it.

In that case, I am actually somewhat glad that I missed it, as I think that the challenge of it was part of the fun.

All in all, the hardest part of the Tiny Clear Elf project was that a single messed-up byte would cause the program to fail, almost always with a memory access violation (i.e. a segmentation fault). I've come to **hate** seeing the phrase `Segmentation fault` in the terminal window, as it can be so painful to track down what is causing it.

The hardest part of the EvilTCC project, on the other hand, was understanding the way data is accessed from memory in C - I had read about it, mostly in the context of what other languages, particularly Rust, do to avoid the issues that it can cause, but without hands-on experience with it, I did not appreciate what I was reading there. Given that when I program, it is often just Python or shell scripts that use existing tools to do the actual work, I do not typically need to worry about that. Working with C has led me to appreciate Rust a lot more, but has also led me to appreciate C and the design of Unix-like systems a lot more.

With that in mind, what would I do differently? Not much. There were things I could have gone about in a much smarter way in hindsight, but it's the kind of hindsight that I would not have gotten had I done things the "correct" way. If I'd read and followed advice saying to do things a certain way, simply because it's the "correct" way, I would not have had the chance to develop the understanding I have of how things work, and why they work that way. That applies to this project, but also to a great many other things. While I've made mistakes, and I have done things that I regret, doing things the "wrong" way is not one of them. There's a certain thrill to reaching the moment in which things *click* - to realizing **why** things are as they are, and understanding **why** the "right" way is actually the right way, or, occasionally, realizing that the "right" way is not the right way, either in some edge case, or in general.

This has gotten rather abstract, hasn't it? I suppose that it would be "right" to end this with a solid conclusion, but as I think I've established, I am not always the type to do things the "right" way. Besides, to bring a reflection like this to a "conclusion" would mean that the project is "over". In some sense, it is. I've achieved my goals for the Tiny Clear Elf and EvilTCC projects, and I am almost done with this chapter of my academic career. But I am not going to stop learning - I will never stop pursuing the thrill of reaching an understanding of the technology I use, and of truly understanding, at an instinctual level, how the technology that drives the modern world works. I will never stop trying to further my knowledge. I will never stop doing things the "wrong" way (so long as I am the only one who will be left to clean up if things blow up in my face.)

Wait, that is a halfway decent conclusion after all, if a little self-indulgent and very self-referential. Wait, I've just ruined it by taking the self-indulgent self-reference too far. Oh well.
