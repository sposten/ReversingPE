# The "Pro Enough" Guide to Reverse Engineering

**By Sam Posten, ProEnough LLC** · [proenough.com](https://proenough.com) · Edition 1.0 (December 2026) · Free under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

Welcome! If you're a student or a new engineer, you've probably watched someone open a mystery program in a tool full of hex addresses, click around for twenty minutes, and announce, "Okay, it's checking the license against a hash of your username." It looks like wizardry. It isn't. It's a set of habits and tools that anyone who can read a little C can learn.

Reverse engineering (RE) is the art of working backward from a finished thing to how it works. For software, that "finished thing" is usually a compiled binary: the `.exe`, the app bundle, the firmware blob, the suspicious attachment. The source code is gone, the comments are gone, the variable names are usually gone. What's left is machine code and data. Your job is to rebuild enough understanding from it to answer a question: *Is this malware? Where's the bug? What file format does this write? Why does it crash on my machine?*

You don't need to read raw hex in your sleep or know all 1,500-odd x86 instructions. You need to be **Pro Enough**: able to triage a binary, find the interesting code, read the decompiler's output critically, confirm your theory by running the program under a debugger, and write down what you learned so the next person (often future you) doesn't start from zero. That's what this guide builds, using **Ghidra**, the free and open-source reversing suite from the NSA, as the main workbench, plus **ReVa**, an extension that lets an AI assistant drive Ghidra alongside you.

The guide moves in six parts. Part 1 sets the ground rules (law, ethics, and a safe lab). Part 2 explains how source code becomes a binary, with just enough assembly to read what compilers produce. Part 3 is the toolbelt: quick triage tools, then Ghidra in depth. Part 4 covers running code under debuggers and tracers, other tools worth knowing, and what hostile binaries do to resist you. Part 5 is AI-assisted reversing with ReVa. Part 6 ties it all together: you'll write your own small "crackme" in C, strip it, and reverse it end to end, by hand and with AI help, then finish with a troubleshooting playbook.

*Last updated: December 2026. Tool versions move fast in this field (Ghidra ships several releases a year and AI integrations change monthly), so double-check version numbers, menu names and install commands against each project's own page.*

---

## Part 1: Ground Rules and Your Lab

### 1. What Reverse Engineering Is (and the 90-Second History)

#### Why it matters
Every program you run is a black box until you choose to open it. Reverse engineering is how security teams learn what a piece of malware does, how researchers find vulnerabilities before criminals do, how a museum keeps a 1990s game running when the company that made it is long gone, and how you figure out why a closed-source library is eating your memory. It's also just plain fun: it's a puzzle where the prize is understanding.

#### The idea
Think of a compiled program as a cake. The recipe (source code) has helpful names: "add two eggs, fold in flour." The baked cake has none of that. Reverse engineering is tasting the cake, poking it, maybe baking a few test cakes, until you can write down a recipe that produces the same result. You'll rarely recover the *original* recipe word for word, and you don't need to. You need a recipe that's correct enough to answer your question.

Software RE comes in two flavors that you'll always use together:

- **Static analysis:** reading the binary without running it. You disassemble machine code into assembly, let a decompiler turn that into C-like pseudocode, and follow references between functions and data.
- **Dynamic analysis:** running the binary (in a safe place) and watching it: breakpoints in a debugger, system call traces, memory inspection.

Static tells you what *could* happen; dynamic tells you what *does* happen on a particular run. Good reversers bounce between them constantly.

```mermaid
flowchart TD
    A["Question (what do I need to know?)"] --> B["Triage (file, strings, hashes)"]
    B --> C["Static analysis (Ghidra)"]
    C --> D["Hypothesis"]
    D --> E["Dynamic check (debugger, tracer)"]
    E --> F{"Confirmed?"}
    F -- "No" --> C
    F -- "Yes" --> G["Annotate and write it down"]
    G --> A
```

That loop is the whole job. Everything else in this guide is a better tool for one of those boxes.

#### The 90-second history
1. **1940s–70s: everything was "reversing."** Early programmers worked in machine code and assembly, so reading other people's binaries was just reading code. Disassemblers were among the first developer tools.
2. **1980s: cracking and compatibility.** Home computers brought copy protection, and copy protection brought crackers who removed it. At the same time, companies reverse engineered BIOS firmware to build "IBM-compatible" PCs, using "clean room" teams: one group documented behavior, a separate group that never saw the original code wrote a new implementation.
3. **1990s: the courts weigh in, the tools grow up.** U.S. cases such as *Sega v. Accolade* (1992) found that disassembling code to achieve interoperability could be fair use. Ilfak Guilfanov released **IDA**, the Interactive Disassembler, which became the industry standard for two decades. In 1998 the U.S. passed the **DMCA**, adding rules about bypassing copy protection (more in Section 2).
4. **2000s: decompilers and the security boom.** Hex-Rays shipped a commercial decompiler for IDA in 2007. Malware analysis became a profession, and capture-the-flag (CTF) contests turned reversing into a sport.
5. **2019: Ghidra goes public.** The NSA released Ghidra, its in-house reversing suite, as free and open-source software at the RSA Conference. Suddenly every student had a professional-grade decompiler. Binary Ninja, radare2, rizin and Cutter grew alongside it.
6. **2025–26: AI joins the bench.** The Model Context Protocol (MCP) gave AI assistants a standard way to call tools, and projects like **ReVa** and **GhidraMCP** let a model read decompiled code, rename functions and leave comments inside Ghidra while you watch.

> **Try It Yourself (3 mins):** Pick any small program on your Linux machine, say `/bin/true`, and look at it three ways: `file /bin/true` (what is it?), `strings /bin/true | head -20` (what text is inside?), and `ls -l /bin/true` (how big?). You just did your first triage. If you're on macOS, `file /usr/bin/true` works too.

---

### 2. Ethics and the Law: Stay on the Right Side of the Line

#### Why it matters
The same skills that find a vulnerability can be used to exploit it, and the same skills that document a file format can be used to pirate the software that writes it. The law cares a great deal about *what* you reverse, *why*, and *what you do with the result*. A few minutes here keeps a hobby from turning into a legal problem.

> [!IMPORTANT]
> **This is general education, not legal advice.** Laws differ by country and change over time. If you're doing RE for work, for a product, or on anything you don't own, talk to your employer's legal team or a lawyer first.

#### The rules this guide follows
1. **Only analyze binaries you own or have explicit permission to analyze.** Programs you wrote, open-source software, CTF challenges, crackmes published for practice, malware samples from research repositories (in an isolated lab), and software your employer or a client has authorized in writing. "I bought it" is not always the same as "I'm allowed to reverse it" (see EULAs below).
2. **Analyze malware only in isolated virtual machines** with no access to your real network, files or accounts (Section 28 shows how).
3. **Don't distribute cracks, keygens or bypasses for real commercial software.** In this guide you'll write a keygen for a crackme *you* built. That's the line.
4. **Report what you find responsibly** (below).

#### Licenses and EULAs
Most commercial software comes with an End User License Agreement (EULA) that you accept on install. Many EULAs include a clause that forbids reverse engineering, decompiling or disassembling. Whether such a clause is enforceable depends on where you live: some jurisdictions protect certain reversing regardless of contract (the EU Software Directive, for example, allows decompilation in narrow cases needed for interoperability), while U.S. courts have often enforced these contract terms. The practical takeaway: read the license, and if it says "no reverse engineering," don't assume you can ignore it.

Open-source licenses are the opposite case. If the source is published, you can usually just read it, and reversing the compiled build (to check it matches the source, say) is generally fine.

#### The DMCA and anti-circumvention
In the U.S., **Section 1201 of the Digital Millennium Copyright Act (DMCA)** makes it illegal to circumvent a "technological protection measure" that controls access to a copyrighted work, and to traffic in tools that do so. Copy protection, license checks and encryption of game assets can all count. Note that this is separate from copyright infringement: you can violate §1201 without copying anything.

There are exceptions, in two layers:

- **Built into the statute:** narrow exemptions for things like reverse engineering to achieve interoperability of independently created programs, encryption research and security testing, each with conditions.
- **Granted by rulemaking:** every three years the U.S. Copyright Office runs a review and grants temporary exemptions. In recent cycles these have included **good-faith security research** on lawfully acquired devices and software, under conditions such as doing it in a controlled setting that doesn't harm others and not breaking other laws. The details and wording change each cycle, so look up the current rules on the Copyright Office's site before relying on them.

Other countries have their own versions (the EU Copyright Directive, for example). Separately, **computer misuse laws** such as the U.S. Computer Fraud and Abuse Act (CFAA) and the U.K. Computer Misuse Act cover *accessing systems* without authorization. Reversing a binary on your own laptop is one thing; using what you learn to break into someone else's server is a crime almost everywhere.

#### Responsible disclosure
If you find a vulnerability in software you're allowed to test:

1. **Look for the vendor's process.** Many have a `security.txt` file (at `https://example.com/.well-known/security.txt`), a security page, or a bug bounty program with rules you must follow.
2. **Report privately** with clear reproduction steps, affected versions, and impact. Don't include more exploit than needed to prove the issue.
3. **Give them time to fix it.** A common norm is around 90 days before public disclosure, adjusted by agreement.
4. **If the vendor doesn't respond,** coordinators such as CERT/CC can help.
5. **Publish after a fix**, crediting the vendor's cooperation. A CVE (Common Vulnerabilities and Exposures) ID gives the bug a public name.

> [!CAUTION]
> **Permission is written, specific and current.** "My friend said it's fine" isn't permission. "Analyze build 4.2 of our app, on your test laptop, until the end of the quarter," signed by someone with authority, is.

> **Try It Yourself (5 mins):** Open the license file of a program you use (on Linux, many live under `/usr/share/doc/<package>/copyright`; on Windows, check the installer's EULA text). Search it for "reverse," "decompile" or "disassemble." Note what it says. Then find the `security.txt` of a large tech company you use by visiting `/.well-known/security.txt` on their domain.

---

### 3. What Reverse Engineering Is Actually For

#### Why it matters
"Hacking" is the only use most people imagine. In practice, the people paid to reverse engineer are mostly defenders, maintainers and researchers. Knowing the real jobs helps you pick what to practice.

#### The main uses

| Use | What you're trying to learn | Typical tools |
| :--- | :--- | :--- |
| **Malware analysis** | What does this sample do? How does it persist, talk home, spread? What indicators can defenders block? | Ghidra/IDA, a sandbox VM, x64dbg, network capture |
| **Vulnerability research** | Where does untrusted input reach dangerous code? Is a patch complete? | Ghidra, debuggers, fuzzers, diffing (Version Tracking, BinDiff) |
| **Patch diffing** | What exactly did a security update change? | Version Tracking, BinDiff, Diaphora |
| **Interoperability** | How does this file format or network protocol work so my program can talk to it? | Ghidra, Wireshark, hex editors |
| **Recovering lost source** | The source for an internal tool is gone; we need to fix or port it | Ghidra decompiler, careful retyping |
| **Debugging closed code** | Why does this vendor library crash or leak? | Debuggers, `strace`, Frida |
| **CTFs and crackmes** | Learn the craft through puzzles designed to be reversed | Everything in this guide |
| **Curiosity and preservation** | How did this old game do that effect? How does my smart plug work? | Ghidra, emulators |

#### A day in the life
A malware analyst gets a suspicious attachment from the email gateway. In twenty minutes she hashes it, checks whether it's known, sees from `strings` that it's packed, unpacks it in a sandbox VM, opens the result in Ghidra, finds the configuration decryption routine, writes a small script to decrypt the config, and hands the defenders a list of command-and-control domains to block. She never "understood the whole program." She answered three questions well. That's pro enough.

A vulnerability researcher spends a week in one parser function of an image library, retyping structs until the decompiler output reads like real code, then spots that a length field is trusted before a copy. She confirms it in a debugger, writes a minimal crashing input, and reports it.

> [!TIP]
> **Start with a question, not a binary.** "What does this do?" is too big. "What does it do with the file I give it?" or "Where does it check the license?" is a question you can answer in an afternoon.

> **Try It Yourself (2 mins):** Write down one question you'd like to answer about a program you use, phrased so you'd know when you're done. Keep it. By Part 6 you'll have the tools to try.

---

### 4. Building a Safe Reversing Lab

#### Why it matters
You'll be running programs you don't fully understand. Even benign crackmes can do surprising things, and malware is designed to do harmful things. A lab gives you a place where mistakes are cheap: snapshot, break, roll back.

#### The idea
Your host computer is your house. The lab is a garage workshop with a fire door. You do messy work in the garage (a virtual machine, or VM), and you can always restore the garage to its clean state from a snapshot. *(For how VMs work under the hood, the Pro Enough Guide to VMs, Docker & Kubernetes goes deeper.)*

#### A good starter setup
- **Hypervisor:** VirtualBox (free, every OS), VMware Workstation Pro or Fusion (now free), UTM on Apple Silicon Macs, or KVM/virt-manager on Linux.
- **Linux analysis VM:** Ubuntu 24.04 LTS or newer, x86-64. This is where you'll do most of this guide.
- **Optional Windows VM:** for Windows binaries and x64dbg (Section 25). Microsoft offers time-limited evaluation images of Windows.
- **Snapshots:** take one right after setup ("clean"), and restore it whenever you're done with anything sketchy.

> [!NOTE]
> **On an Apple Silicon Mac?** Your VMs will be ARM64 Linux by default. Everything in Parts 2–6 still works, but the binaries you compile will be ARM64 (Section 10 covers it). To follow the x86-64 examples exactly, either use a cloud x86-64 VM or install the cross-compiler (`sudo apt install gcc-x86-64-linux-gnu`) and analyze statically. Ghidra itself runs natively on macOS.

#### Install the basic tools (Ubuntu)
```bash
sudo apt update
sudo apt install -y build-essential gdb binutils file ltrace strace \
                    python3 python3-pip python3-venv git curl unzip
gcc --version && gdb --version | head -1
```

`build-essential` gives you `gcc`, `make` and the C library headers; `binutils` gives you `objdump`, `readelf`, `nm` and `strings`. You'll add Ghidra in Section 15 and pwndbg in Section 24.

#### Lab rules for when it gets serious
For CTFs and your own crackmes, a normal VM is fine. For real malware, Section 28 adds the stricter rules: no shared folders, no clipboard sharing, host-only or no networking, and a dedicated analysis distribution like REMnux or FLARE-VM.

> **Try It Yourself (10 mins):** Create an Ubuntu VM, install the packages above, then take a snapshot named `clean-tools`. Now do something destructive inside the VM (`sudo rm -rf /usr/share/doc`), restore the snapshot, and confirm the folder is back. You now trust your undo button, which is the most important lab skill there is.

---

## Part 2: How Software Becomes a Binary

You can't reverse what you don't understand going forward. This part follows a C program from source file to executable, then teaches just enough about CPUs and assembly to read what the compiler left behind. If you already know C well, skim Section 5 and slow down from Section 7. *(If C itself is new to you, the Pro Enough Guide to C is the companion read.)*

### 5. From Source to Binary: Compiler, Assembler, Linker

#### Why it matters
Every oddity you'll see in a disassembler, from mysterious `_start` functions to calls that bounce through a `.plt` stub, is a fingerprint of the build pipeline. Know the pipeline and those oddities become signposts.

#### The idea: a factory line
Building a C program is a four-station assembly line:

```mermaid
flowchart TD
    A["hello.c (source)"] --> B["Preprocessor (expands #include, #define)"]
    B --> C["Compiler (C to assembly)"]
    C --> D["Assembler (assembly to machine code)"]
    D --> E["hello.o (object file)"]
    E --> F["Linker (joins objects and libraries)"]
    L["libc and other libraries"] --> F
    F --> G["hello (executable)"]
```

1. **Preprocessor:** pastes in header files and expands macros. Output is still C.
2. **Compiler:** translates C into assembly language for one CPU architecture. This is where optimization happens and where most of the "shape" you'll later reverse is decided.
3. **Assembler:** turns assembly text into binary machine code in an **object file** (`.o`). Calls to functions in other files are left as blanks with notes ("relocations") saying what should go there.
4. **Linker:** stitches object files and libraries together, fills in the blanks, adds startup code, and writes the final executable in a format the operating system understands (ELF on Linux, PE on Windows, Mach-O on macOS).

You can stop the line at each station and look:

```bash
mkdir -p ~/re-lab && cd ~/re-lab
cat > hello.c <<'SRC'
#include <stdio.h>
int main(void) {
    puts("Hello, reverser!");
    return 0;
}
SRC

gcc -E hello.c -o hello.i     # preprocessed C (hundreds of lines from stdio.h)
gcc -S hello.c -o hello.s     # assembly text
gcc -c hello.c -o hello.o     # object file (machine code, unlinked)
gcc hello.o -o hello          # link into an executable
./hello
```

Open `hello.s` in any editor. You'll see your string in a `.rodata` (read-only data) section, a label called `main`, and a `call puts@PLT`. That `@PLT` is the linker's handiwork for calling into a shared library, which Section 11 explains.

#### Static vs. dynamic linking
By default, `gcc` links **dynamically**: your executable contains only *your* code plus a note saying "I need `libc.so.6`." The operating system's dynamic loader finds the library at run time. That's why `ls -l hello` shows a file of roughly 16 KB, not megabytes.

Link **statically** (`gcc -static hello.c -o hello-static`) and the needed library code is copied in. The file balloons to hundreds of KB, and every libc function you didn't write now sits in the binary with no name once stripped. Statically linked, stripped binaries are a classic reversing headache (Section 38 has tips), and they're common in embedded firmware and in malware that wants to run anywhere.

#### `main` isn't where it starts
The linker adds C runtime startup code. On Linux, the OS jumps to `_start`, which sets up the stack and calls `__libc_start_main`, passing it the address of `main`. When symbols are stripped, that call is how you'll find `main` (Section 33).

> **Try It Yourself (5 mins):** In `~/re-lab`, run the four commands above, then compare `ls -l hello hello.o` and `gcc -static hello.c -o hello-static && ls -l hello-static`. Run `file` on all three. Note which ones say "dynamically linked" and which say "statically linked."

---

### 6. Optimization Levels, Debug Symbols and Stripping

#### Why it matters
The same source can compile into wildly different machine code depending on two choices: how hard the compiler optimizes, and whether it keeps names. Those choices decide whether a binary takes you ten minutes or ten hours.

#### Optimization levels
| Flag | What the compiler does | What you'll see when reversing |
| :--- | :--- | :--- |
| `-O0` | Almost nothing. Every variable lives on the stack. | Long, literal code. Easy to map back to source. Default for many debug builds. |
| `-O1` | Basic cleanups. Keeps values in registers. | Shorter, still readable. |
| `-O2` | Most "safe" optimizations, including inlining small functions. | Functions disappear into their callers; arithmetic gets clever. Typical for release builds. |
| `-O3` | `-O2` plus aggressive loop transformations and vectorization. | Loops unrolled, SIMD instructions (`xmm`/`ymm` registers) everywhere. |
| `-Os` / `-Oz` | Optimize for size. | Compact code, fewer unrolled loops. Common in firmware and mobile. |

Here's a real taste. The crackme you'll build in Part 6 computes `h = (h * 31) ^ c` in a loop. At `-O0`, clang for x86-64 emits a multiply instruction you'd expect:

```nasm
imul    eax, dword ptr [rbp - 0xc], 0x1f    ; eax = h * 31
```

At `-O2`, the helper function is gone (inlined into `main`) and the multiply became a shift and a subtract, because `h*31 == (h<<5) - h` and shifts are cheap:

```nasm
mov     esi, eax
shl     esi, 0x5        ; esi = h << 5   (h * 32)
sub     esi, eax        ; esi = h*32 - h (h * 31)
```

Recognizing these **compiler idioms** is a big part of reading optimized code. Others you'll meet: `xor eax, eax` to set zero, `lea` used for arithmetic, and division by a constant turned into a multiply by a "magic number."

#### Debug symbols and symbol tables
There are two different kinds of "names" a binary can carry:

- **The symbol table:** names of functions and global variables (`main`, `check_license`), used by the linker. Present by default unless you strip.
- **Debug information:** produced by `-g`. On Linux and macOS this is **DWARF**: types, struct layouts, local variable names, and line numbers. On Windows it lives in a separate **PDB** (Program Database) file.

Ghidra reads both, and when it finds DWARF or a PDB, the decompiler output can look nearly like the original source.

#### Stripping
`strip` removes the symbol table and debug info. Release builds are often stripped to save space and slow down people like you.

```bash
gcc -O0 -g hello.c -o hello-debug
cp hello-debug hello-stripped && strip hello-stripped
ls -l hello-debug hello-stripped
nm hello-debug | grep ' T '        # T = function in the text (code) section
nm hello-stripped                  # "no symbols"
nm -D hello-stripped               # but dynamic symbols survive
```
```text
$ nm -D hello-stripped        # (trimmed; a few more weak symbols appear)
                 w __cxa_finalize@GLIBC_2.2.5
                 w __gmon_start__
                 U __libc_start_main@GLIBC_2.34
                 U puts@GLIBC_2.2.5
```

That last command is the important lesson: **stripping can't remove the names of functions imported from shared libraries**, because the loader needs them at run time. So even a stripped binary tells you it calls `puts`, `strcmp`, `socket` or `CreateFileW`. Imports are often your first big clue.

> [!TIP]
> **Build your practice binaries both ways.** Keep an unstripped `-g` copy next to the stripped one. When you're stuck, peek at the answer key, then figure out how you could have known.

> **Try It Yourself (5 mins):** Compile `hello.c` with `-O0 -g` and again with `-O2 -s` (`-s` strips at link time). Compare sizes, `nm` output and `file` output. `file` will say "with debug_info, not stripped" for one and "stripped" for the other.

---

### 7. CPU Basics: Registers, Memory and the Fetch-Execute Loop

#### Why it matters
Assembly only looks intimidating until you realize a CPU is doing the same small handful of things over and over. Learn the model and every instruction is just a variation.

#### The idea: a chef with a tiny counter
Picture a chef (the CPU) with a tiny countertop that holds about sixteen bowls (**registers**) and a huge pantry down the hall (**memory**, your RAM). The chef can only cook with what's on the counter, so the work is a rhythm: fetch ingredients from the pantry into bowls, combine bowls, put results back in the pantry. A recipe card (the **instruction pointer**) says which step is next.

That rhythm is the **fetch-decode-execute loop**:

1. **Fetch** the instruction at the address in the instruction pointer (`rip` on x86-64, `pc` on ARM).
2. **Decode** it: what operation, which registers or memory?
3. **Execute** it, updating registers, memory and status flags.
4. Move the instruction pointer to the next instruction, unless the instruction was a jump or call that set it somewhere else.

#### Key terms you'll use daily
- **Register:** a tiny, very fast storage slot inside the CPU, 64 bits wide on modern desktop chips.
- **Memory address:** a number naming one byte of memory. On 64-bit systems addresses look like `0x7ffd5e2c1a40` or `0x00101169`.
- **Word sizes:** a **byte** is 8 bits; x86 calls 16 bits a *word*, 32 bits a *dword* (double word) and 64 bits a *qword* (quad word). ARM calls 32 bits a word. Disassemblers print sizes like `dword ptr [rax]` to say "the 4 bytes at the address in `rax`."
- **Endianness:** x86-64 and (in practice) ARM64 are **little-endian**: the least significant byte is stored first. The 32-bit number `0x12345678` sits in memory as bytes `78 56 34 12`. This trips up everyone the first time they read a hex dump.
- **Instruction set architecture (ISA):** the "language" a CPU family speaks. x86-64 (Intel and AMD PCs) and ARM64/AArch64 (phones, Apple Silicon Macs, many servers) are the two you'll see most. MIPS, RISC-V, PowerPC and others show up in routers and embedded gear.
- **CISC vs. RISC:** x86-64 is CISC (Complex Instruction Set Computer): variable-length instructions from 1 to 15 bytes, many of which can read memory directly. ARM64 is RISC (Reduced Instruction Set Computer): every instruction is exactly 4 bytes, and only load/store instructions touch memory.

#### Virtual memory in one paragraph
Each process gets its own private address space. The program sees addresses like `0x555555555000`, and the CPU and OS translate them to physical RAM behind the scenes. This is why a debugger can show you a pointer that means nothing in another process, and why **ASLR** (Address Space Layout Randomization) can move a program to a different base address on every run. Ghidra shows addresses relative to an assumed **image base** (often `0x00100000` for Linux PIE binaries), which won't match what you see in a debugger. Section 24 shows how to line them up.

> **Try It Yourself (3 mins):** See endianness with your own eyes:
> ```bash
> printf '\x78\x56\x34\x12' > le.bin
> xxd le.bin                                              # 78 56 34 12
> python3 -c "print(hex(int.from_bytes(open('le.bin','rb').read(),'little')))"
> ```
> The bytes read "backwards," and Python's `'little'` turns them into `0x12345678`.

---

### 8. x86-64 Assembly Essentials

#### Why it matters
The decompiler will do most of your reading, but it guesses. When its output looks wrong (and it will), the assembly is the ground truth. You need to read it well enough to check the decompiler's work, not well enough to write an operating system.

#### Registers
x86-64 has sixteen general-purpose 64-bit registers. For historical reasons, you can address smaller pieces of each:

| 64-bit | 32-bit | 16-bit | 8-bit | Common role |
| :--- | :--- | :--- | :--- | :--- |
| `rax` | `eax` | `ax` | `al` | Return value; arithmetic |
| `rbx` | `ebx` | `bx` | `bl` | Callee-saved general use |
| `rcx` | `ecx` | `cx` | `cl` | 4th arg (System V), 1st arg (Windows); shift counts |
| `rdx` | `edx` | `dx` | `dl` | 3rd arg (SysV), 2nd arg (Windows) |
| `rsi` | `esi` | `si` | `sil` | 2nd arg (SysV) |
| `rdi` | `edi` | `di` | `dil` | 1st arg (SysV) |
| `rbp` | `ebp` | `bp` | `bpl` | Frame pointer (when used) |
| `rsp` | `esp` | `sp` | `spl` | Stack pointer |
| `r8`–`r15` | `r8d`–`r15d` | `r8w`–`r15w` | `r8b`–`r15b` | Extra args and general use |

Plus `rip` (instruction pointer), `rflags` (status flags) and the SIMD registers `xmm0`–`xmm15` (128-bit; `ymm`/`zmm` are wider versions) used for floating point and vector math.

One rule that confuses beginners: **writing a 32-bit register zeroes the upper 32 bits** of the 64-bit register. `mov eax, 1` sets all of `rax` to 1. Writing 8- or 16-bit pieces does *not* clear the rest.

#### Two syntaxes
The same instruction can be printed two ways:

| | Intel syntax | AT&T syntax |
| :--- | :--- | :--- |
| Order | `mov dest, src` | `mov src, dest` |
| Example | `mov eax, dword ptr [rbp-0xc]` | `movl -0xc(%rbp), %eax` |
| Used by | Ghidra, IDA, x64dbg, Windows docs | GNU `objdump` and `gdb` defaults |

This guide uses Intel syntax. Make the GNU tools match with `objdump -M intel` and `set disassembly-flavor intel` in `gdb` (pwndbg and GEF already default to Intel).

#### The instructions you'll see 90% of the time
| Instruction | Meaning | Note |
| :--- | :--- | :--- |
| `mov a, b` | `a = b` | Copies; `[ ]` means "memory at this address" |
| `movzx` / `movsx` | Copy smaller value, zero- or sign-extend | `movzx eax, byte ptr [rcx]` loads an unsigned byte |
| `lea a, [expr]` | `a = address computed by expr` | No memory access; often used for math: `lea eax, [rdi+rdi*2]` is `eax = rdi*3` |
| `add`/`sub`/`imul` | Arithmetic | `imul` is signed multiply |
| `and`/`or`/`xor`/`not` | Bitwise logic | `xor eax, eax` is the idiom for `eax = 0` |
| `shl`/`shr`/`sar` | Shift left / logical right / arithmetic right | Multiply or divide by powers of two |
| `cmp a, b` | Compute `a - b`, set flags, discard result | Always followed by a conditional jump or `set`/`cmov` |
| `test a, b` | Compute `a & b`, set flags, discard | `test eax, eax` checks for zero |
| `jmp target` | Unconditional jump | |
| `je`/`jne`, `jl`/`jg`, `jb`/`ja` … | Conditional jumps | `l`/`g` = signed; `b`/`a` (below/above) = unsigned |
| `sete al`, `cmovne` … | Set byte or move only if condition | Branch-free versions of `if` |
| `call f` / `ret` | Call function / return | `call` pushes the return address |
| `push` / `pop` | Stack operations | Section 9 |
| `nop` | Do nothing | Padding and alignment |

#### Flags
`cmp` and `test` (and most arithmetic) set bits in `rflags` that conditional jumps read:

- **ZF (Zero Flag):** result was zero. `je` ("jump if equal") is really "jump if ZF set."
- **SF (Sign Flag):** result was negative.
- **CF (Carry Flag):** unsigned overflow/borrow. Unsigned comparisons (`jb`, `ja`) use it.
- **OF (Overflow Flag):** signed overflow. Signed comparisons (`jl`, `jg`) use SF and OF.

So `cmp eax, 2` then `jle somewhere` reads: "if `eax <= 2` (signed), go to `somewhere`." When the compiler picks `jb`/`jae` instead of `jl`/`jge`, it's telling you the values are **unsigned**, which is a free type hint.

#### Reading a real function
Here's `hash_name` from the Part 6 crackme, compiled by clang with `-O0` for x86-64 (gcc's output differs in details but has the same shape; the `loop:` and `done:` labels are added for readability):

```c
static uint32_t hash_name(const char *s) {
    uint32_t h = 0x1337;
    while (*s) { h = (h * 31) ^ (uint8_t)*s; s++; }
    return h;
}
```
```nasm
push  rbp
mov   rbp, rsp
mov   qword ptr [rbp - 0x8], rdi       ; s (1st argument) saved to the stack
mov   dword ptr [rbp - 0xc], 0x1337    ; h = 0x1337
loop:
mov   rax, qword ptr [rbp - 0x8]
cmp   byte ptr [rax], 0x0              ; *s == 0 ?
je    done                             ;   yes: leave the loop
imul  eax, dword ptr [rbp - 0xc], 0x1f ; eax = h * 31
mov   rcx, qword ptr [rbp - 0x8]
movzx ecx, byte ptr [rcx]              ; ecx = (unsigned char)*s
xor   eax, ecx                         ; eax ^= *s
mov   dword ptr [rbp - 0xc], eax       ; h = eax
mov   rax, qword ptr [rbp - 0x8]
add   rax, 0x1                         ; s++
mov   qword ptr [rbp - 0x8], rax
jmp   loop
done:
mov   eax, dword ptr [rbp - 0xc]       ; return h (in eax)
pop   rbp
ret
```

Read it top to bottom with the comments and you can see the C. That's the skill.

> **Try It Yourself (10 mins):** Write a tiny function such as `int add3(int a, int b, int c) { return a + b + c; }`, compile with `gcc -O0 -c f.c` and `gcc -O2 -c f.c -o f2.o`, then compare `objdump -d -M intel f.o` with `objdump -d -M intel f2.o`. Find where each argument arrives and where the result goes. For instant side-by-side comparisons across compilers, try **Compiler Explorer** (`godbolt.org`).

---

### 9. The Stack and Calling Conventions

#### Why it matters
Functions are the unit of reversing: you'll name them, type them and summarize them one at a time. To do that you have to know where a function's arguments come from, where its local variables live, and where its result goes. That's the job of the stack and the calling convention.

#### The stack: a pile of cafeteria trays
The **stack** is a region of memory each thread uses as scratch space. Like a pile of trays, you add to and remove from the top. Two quirks:

- On x86-64 (and ARM64), the stack **grows downward**: pushing makes `rsp` smaller.
- `push x` means "`rsp -= 8`, then store `x` at `[rsp]`." `pop x` is the reverse.

When a function is called:

1. `call f` pushes the **return address** (the instruction after the call) and jumps to `f`.
2. The **prologue** sets up a **stack frame**: `push rbp; mov rbp, rsp; sub rsp, 0x20` saves the caller's frame pointer, points `rbp` at the new frame, and reserves 32 bytes for locals.
3. The body uses locals at negative offsets from `rbp` (`[rbp-0x8]`, `[rbp-0xc]` …).
4. The **epilogue** undoes it (`leave` or `mov rsp, rbp; pop rbp`), and `ret` pops the return address into `rip`.

```mermaid
flowchart TD
    A["Higher addresses: caller's frame"] --> B["Return address (pushed by call)"]
    B --> C["Saved rbp (pushed by prologue), rbp points here"]
    C --> D["Stack canary (if enabled)"]
    D --> E["Local variables: rbp-0x8, rbp-0xc, ..."]
    E --> F["rsp: top of stack (lower addresses)"]
```

Optimized code often skips the frame pointer and addresses locals relative to `rsp` instead. Ghidra handles both and names locals like `local_10` (meaning "at offset -0x10 from the frame base").

**Stack canaries** are a defense you'll see constantly: the prologue copies a secret random value next to the return address (on Linux, read from `fs:0x28`), and the epilogue checks it hasn't changed before returning, calling `__stack_chk_fail` if it has. When you see that pattern, it's protection against buffer overflows, not part of the program's logic.

#### Calling conventions: who puts what where
A **calling convention** is the contract between caller and callee: which registers carry arguments, where the return value goes, and which registers a function must preserve. Two dominate x86-64:

| | System V AMD64 ABI (Linux, macOS, BSD) | Microsoft x64 (Windows) |
| :--- | :--- | :--- |
| Integer/pointer args | `rdi`, `rsi`, `rdx`, `rcx`, `r8`, `r9`, then stack | `rcx`, `rdx`, `r8`, `r9`, then stack |
| Floating-point args | `xmm0`–`xmm7` | `xmm0`–`xmm3` (sharing slots with the integer args) |
| Return value | `rax` (and `rdx` for 128-bit); `xmm0` for floats | `rax`; `xmm0` for floats |
| Callee must preserve | `rbx`, `rbp`, `r12`–`r15` | `rbx`, `rbp`, `rdi`, `rsi`, `r12`–`r15`, `xmm6`–`xmm15` |
| Special stack rules | 16-byte aligned at `call`; 128-byte "red zone" below `rsp` usable by leaf functions | 16-byte aligned; caller reserves 32 bytes of "shadow space" for the first four args |

A memory trick for System V: **"Di Si Dx Cx 8 9"** ("Diane's silk dress costs \$89").

So in Linux code, when you see `mov edi, 0x10; call malloc`, you know it's `malloc(16)`. In Windows code, the same call loads `ecx` instead. When the decompiler shows a function with the wrong number of parameters, a mismatched calling convention is the usual cause, and fixing the function signature (Section 18) fixes it.

> [!NOTE]
> **32-bit code is different.** Older 32-bit x86 programs pass arguments mostly on the stack, with several conventions (`cdecl`, `stdcall`, `fastcall`, `thiscall`). Ghidra knows them all; you just need to pick the right one when it guesses wrong.

> **Try It Yourself (10 mins):** Compile `int six(int a,int b,int c,int d,int e,int f,int g){return a+b+c+d+e+f+g;}` with `gcc -O1 -c six.c` and disassemble it. Six arguments arrive in registers; find where the seventh (`g`) is read from the stack (`[rsp+0x8]`, just above the return address).

---

### 10. ARM64 Essentials

#### Why it matters
Your phone, Apple Silicon Macs, a growing share of cloud servers (AWS Graviton and friends), and huge amounts of embedded gear run ARM64, also called **AArch64**. If you reverse mobile apps, firmware or Mac software, you'll read it daily. The good news: it's more regular than x86-64.

#### The quick tour
- **Registers:** 31 general-purpose 64-bit registers `x0`–`x30`. Their lower 32 bits are `w0`–`w30` (writing a `w` register zeroes the top half, same as x86-64). `xzr`/`wzr` always read as zero. `sp` is the stack pointer and `pc` the program counter.
- **Special roles:** `x29` is the frame pointer (FP), `x30` is the **link register** (LR) that holds the return address. ARM doesn't push the return address on a call; `bl` ("branch with link") puts it in `x30`.
- **Calling convention (AAPCS64):** arguments in `x0`–`x7` (floats in `v0`–`v7`), return value in `x0`. `x19`–`x28` are callee-saved. Apple's platforms follow it with small differences (for example, variadic arguments like `printf`'s go on the stack, and `x18` is reserved).
- **Fixed-width instructions:** every instruction is 4 bytes, so a disassembler never gets "out of sync."
- **Load/store architecture:** only `ldr`/`str` (and pairs `ldp`/`stp`) touch memory; arithmetic works on registers only.

| ARM64 | Meaning | x86-64 rough equivalent |
| :--- | :--- | :--- |
| `mov x0, x1` | `x0 = x1` | `mov rax, rbx` |
| `ldr w8, [x9, #0x10]` | load 32 bits from `x9+0x10` | `mov r8d, [r9+0x10]` |
| `ldrb w9, [x9]` | load one byte, zero-extended | `movzx` |
| `str x0, [sp, #8]` | store to memory | `mov [rsp+8], rax` |
| `stp x29, x30, [sp, #-0x20]!` | push FP and LR (pre-decrement `sp`) | `push rbp` + saved return address |
| `add`, `sub`, `mul`, `eor`, `and`, `orr` | arithmetic and logic (`eor` is XOR) | same names, mostly |
| `cmp w8, #2` / `b.gt label` | compare, branch if greater | `cmp` / `jg` |
| `cbz w8, label` | branch if register is zero | `test` + `je` |
| `bl func` / `ret` | call / return via `x30` | `call` / `ret` |
| `adrp x0, page` + `add x0, x0, #off` | build an address in two steps | `lea rax, [rip+...]` |
| `mov w8, #0xffee` + `movk w8, #0xc0, lsl #16` | build a 32-bit constant 16 bits at a time | `mov eax, 0xc0ffee` |

That last row matters for searching: a constant like `0xC0FFEE` may never appear as one value in ARM64 code, because it's assembled from two 16-bit halves.

Here's the same `hash_name` loop from Section 8, compiled by clang at `-O0` for ARM64 (as on an Apple Silicon Mac):

```nasm
mov   w8, #0x1337
str   w8, [sp, #0x4]        ; h = 0x1337
loop:
ldr   x8, [sp, #0x8]        ; x8 = s
ldrb  w8, [x8]              ; w8 = *s
cbz   w8, done              ; if (*s == 0) break
ldr   w8, [sp, #0x4]
mov   w9, #0x1f
mul   w8, w8, w9            ; h * 31
ldr   x9, [sp, #0x8]
ldrb  w9, [x9]
eor   w8, w8, w9            ; ^ *s
str   w8, [sp, #0x4]
ldr   x8, [sp, #0x8]
add   x8, x8, #0x1          ; s++
str   x8, [sp, #0x8]
b     loop
```

Same algorithm, same shape, different spelling. Ghidra's decompiler output for both will be nearly identical, which is exactly why decompilers are so valuable across architectures.

> **Try It Yourself (5 mins):** On any Linux machine, install the cross compiler (`sudo apt install gcc-aarch64-linux-gnu`) and compile `six.c` from Section 9 with `aarch64-linux-gnu-gcc -O1 -c six.c`. Disassemble with `aarch64-linux-gnu-objdump -d six.o`. Notice that unlike x86-64, all seven arguments fit in registers `w0`–`w6` with **no** stack load, because AAPCS64 has eight argument registers (`w0`–`w7`). Now add two more parameters (`int h, int i`) and recompile to see the ninth argument (`i`) load from `[sp]`. (On an Apple Silicon Mac, `clang -O1 -c six.c && objdump -d six.o` does it natively.)

---

### 11. Executable Formats: ELF, PE and Mach-O

#### Why it matters
Before any instruction runs, the operating system reads the file's headers to learn where the code is, what libraries it needs and where to start. Those same headers are a free map for you: they name the sections, list the imports, and tell Ghidra which loader and CPU to use.

#### The idea: a shipping manifest
An executable is a crate with a manifest taped to the front. The manifest says what's inside (code, constants, writable data), where each piece should be placed in memory, which other crates (libraries) must be delivered alongside, and which door to open first (the **entry point**). The three major manifests differ in detail, not in spirit.

| Concept | ELF (Linux, Android, most Unix, firmware) | PE (Windows `.exe`, `.dll`, `.sys`) | Mach-O (macOS, iOS) |
| :--- | :--- | :--- | :--- |
| Magic bytes | `7f 45 4c 46` ("\x7fELF") | `4d 5a` ("MZ"), then "PE\0\0" | `cf fa ed fe` (64-bit) or `ca fe ba be` (universal) |
| Code | `.text` | `.text` | `__TEXT,__text` |
| Read-only data, strings | `.rodata` | `.rdata` | `__TEXT,__cstring`, `__TEXT,__const` |
| Writable data | `.data`, `.bss` (zeroed) | `.data` | `__DATA,__data`, `__DATA,__bss` |
| Imports | `.dynsym`, `.dynstr`, `.plt`, `.got` | Import Directory and Import Address Table (IAT) | `__DATA_CONST,__got`, stubs, dyld info in `__LINKEDIT` |
| Exports | `.dynsym` | Export Directory | export trie in `__LINKEDIT` |
| Load layout | program headers (segments) | section table + `ImageBase` | load commands (`LC_SEGMENT_64` …) |
| Dynamic loader | `ld-linux-x86-64.so.2` | Windows loader (`ntdll.dll`) | `dyld` |
| Debug info | DWARF in `.debug_*` sections | separate `.pdb` file | DWARF in a separate `.dSYM` bundle |

A few format-specific notes worth knowing:

- **ELF** has two views: *sections* (for linkers and tools like Ghidra) and *segments* (for the loader). A stripped or deliberately mangled ELF can have no section headers at all and still run fine.
- **PE** files start with a tiny MS-DOS header and stub (the famous "This program cannot be run in DOS mode") before the real PE header. Addresses inside PE files are usually **RVAs** (Relative Virtual Addresses), offsets from the `ImageBase`. Resources like icons and version info live in `.rsrc`.
- **Mach-O** binaries are often **universal** ("fat"): one file holding both x86-64 and ARM64 slices. Ghidra asks which slice to load. Apple binaries are also code-signed; modifying one invalidates the signature.

#### Dynamic linking: the PLT and GOT
How does your code call `puts` when it doesn't know where libc will be loaded? On Linux, through two tables:

- The **PLT** (Procedure Linkage Table) is a set of tiny stub functions in your binary, one per imported function.
- The **GOT** (Global Offset Table) is a table of pointers the dynamic loader fills in with real library addresses.

```mermaid
sequenceDiagram
    participant M as main
    participant P as "puts@plt (stub)"
    participant G as "GOT entry for puts"
    participant L as "libc puts"
    M->>P: call puts@plt
    P->>G: jmp [GOT slot]
    G-->>P: address filled in by the loader
    P->>L: jump to the real puts
    L-->>M: return
```

Modern Linux distributions usually bind everything at startup ("full RELRO" makes the GOT read-only afterward), but the stub-and-table shape is the same. In Ghidra, you'll see calls to a thunk function named `puts` in the `.plt` section that points at an external `puts` in libc. Windows does the same thing with the **IAT**: `call qword ptr [__imp_CreateFileW]`.

#### PIE and ASLR
Most modern executables are **PIE** (Position-Independent Executables): their code works at any base address, so ASLR can load them somewhere random each run. `file` reports "pie executable" for these. Ghidra loads them at a default base (often `0x00100000`); your debugger will show something like `0x555555554000` with ASLR disabled under gdb, or a random base otherwise. Same code, shifted.

> **Try It Yourself (5 mins):** Look at the manifest of your `hello` binary:
> ```bash
> readelf -h hello | head -20         # ELF header: type, machine, entry point
> readelf -S -W hello | head -40      # section table
> readelf -d hello | grep NEEDED      # libraries it needs
> xxd hello | head -1                 # the magic bytes 7f45 4c46
> ```
> Find the entry point address, the `.text` and `.rodata` sections, and `libc.so.6` in the list.

---

### 12. How High-Level Code Looks in Assembly

#### Why it matters
Compilers are creatures of habit. An `if`, a `for` loop or a `switch` produces recognizable patterns, and once you've seen each one, you'll spot them in any disassembly, even without a decompiler. This section is your field guide. (The listings are real clang output for x86-64 with light optimization, `-O1`; addresses and labels trimmed.)

#### `if` / `else`
```c
int classify(int x) { if (x > 10) return 1; else return 2; }
```
Expect a `cmp` followed by a conditional jump that skips the "then" block. Often, especially when optimized, the branch disappears entirely:
```nasm
xor   eax, eax
cmp   edi, 0xb        ; compare x with 11
setl  al              ; al = (x < 11) ? 1 : 0
inc   eax             ; 1 + that = 2 if x <= 10, else 1
ret
```
Clever: no jump at all. The decompiler will usually rebuild this as `return (x < 11) + 1;`, which is correct but not how a human would write it. Part of reversing is rewriting such lines back into intent.

#### Loops
A loop is a **backward jump**: code that jumps to a lower address. Here's `for (i = 0; i < n; i++) s += a[i];`:
```nasm
test  esi, esi
jle   empty                 ; if (n <= 0) return 0
mov   ecx, esi
xor   edx, edx              ; i = 0
xor   eax, eax              ; s = 0
top:
add   eax, dword ptr [rdi + 4*rdx]   ; s += a[i]   (4 = sizeof(int))
inc   rdx                            ; i++
cmp   rcx, rdx
jne   top                            ; loop back
ret
```
Note the **array access pattern** `[base + index*scale]`, where the scale is the element size: 1 for `char`, 4 for `int`, 8 for pointers and `long`. When you see `[rdi + 8*rax]`, think "array of 8-byte things."

#### `switch` and jump tables
A `switch` with several dense cases often becomes a **jump table**: an array of addresses (or offsets), indexed by the case value.
```nasm
cmp   edi, 0x4
ja    default                    ; out of range 0..4 -> default
mov   ecx, edi                   ; copy and zero-extend index to 64-bit rcx
lea   rdx, [rip + table]         ; address of the jump table
movsxd rcx, dword ptr [rdx + 4*rcx]   ; load the offset for this case
add   rcx, rdx
jmp   rcx                        ; indirect jump into the right case
```
The bounds check (`cmp`/`ja`) tells you how many cases there are. On Linux x86-64 ELF, compilers typically place the table in `.rodata`; on other targets (such as macOS Mach-O or ARM), the table sits inline as *data* inside the code section, where a naive linear disassembler like `objdump` tries to decode it as instructions and prints garbage like `loope` and `<unknown>`. Ghidra usually recognizes the table and rebuilds a clean `switch`. When it doesn't, you'll see a warning like "Could not recover jumptable" (Section 39 covers the fix).

#### Structs
A struct is just a base pointer plus fixed offsets:
```c
struct point { int x; int y; long id; };
long getid(struct point *p) { return p->id + p->y; }
```
```nasm
movsxd rax, dword ptr [rdi + 0x4]    ; p->y   (offset 4, int, sign-extended)
add    rax, qword ptr [rdi + 0x8]    ; p->id  (offset 8, 8 bytes)
ret
```
When the same register is used with several different small offsets (`+0x4`, `+0x8`, `+0x10`), you're looking at a struct. The decompiler, not knowing the type, will print something like `*(long *)(param_1 + 8)`. Teaching Ghidra the struct (Section 19) turns that into `p->id`. This is the single most satisfying move in reversing.

#### Strings
String literals live in read-only data. Code loads their address with a RIP-relative `lea`:
```nasm
lea   rdi, [rip + 0x2e5c]     ; rdi = "usage: keycheck ..."
call  puts
```
Ghidra resolves the address and labels the data `s_usage:_keycheck_...` with the text in a comment. Strings are often the fastest way into a program: find an interesting message, follow its cross-references to the code that uses it (Section 17).

#### Virtual calls and function pointers (C++)
A C++ object with virtual methods starts with a hidden pointer to its **vtable**, a table of function pointers. Calling a virtual method loads the vtable, then calls through a slot:
```cpp
double total(const Shape *s) { return s->area() * 2; }
```
```nasm
mov   rax, qword ptr [rdi]      ; rax = s->vtable
call  qword ptr [rax]           ; call vtable[0], i.e. area()
addsd xmm0, xmm0                ; result * 2 (floating point in xmm0)
```
An indirect `call` through a register or memory is either a virtual call or a function pointer. Finding which function it reaches statically means finding the vtable (often in `.rodata` or `.data.rel.ro`) and counting slots; dynamically, you set a breakpoint and step in. C++ names are also **mangled**: `_Z5totalPK5Shape` is `total(Shape const*)`. Ghidra demangles these automatically; on the command line, `c++filt` does it.

#### Quick pattern table
| You see | It's probably |
| :--- | :--- |
| `cmp` + conditional jump forward | `if` |
| Conditional jump backward | loop |
| `cmp reg, N` + `ja` + `jmp [table + reg*4]` | `switch` with N+1 cases |
| Same register, several fixed offsets | struct access |
| `[base + idx*4]` in a loop | `int` array walk |
| `lea reg, [rip+X]` then `call puts/printf` | string literal argument |
| `mov rax,[rdi]` then `call [rax+N]` | C++ virtual method call (slot N/8) |
| `fs:0x28` load at start, compare at end | stack canary |

> **Try It Yourself (15 mins):** Write a C file with one `if`, one `for` loop, one `switch` with five cases and one struct access, compile it with `gcc -O1 -c`, and match each construct to its assembly with `objdump -d -M intel`. Then compile with `-O0` and notice how much easier (and longer) it gets.

---

## Part 3: The Toolbelt: Triage and Ghidra in Depth

Now the hands-on part. Every binary you meet gets the same treatment: a five-minute **triage** with small command-line tools to answer "what is this and what kind of trouble is it?", then a deep dive in **Ghidra**. This part covers both, with Ghidra getting the lion's share because it's where you'll spend most of your hours.

### 13. Static Triage: `file`, `strings`, Hashes and Detect It Easy

#### Why it matters
Opening a binary straight in a disassembler is like starting a road trip without looking at a map. Five minutes of triage tells you the platform, the compiler, whether it's packed, what libraries and functions it uses, and often what it's *for*. Sometimes triage alone answers your question.

#### The triage checklist
```bash
file sample                    # format, architecture, linking, stripped or not
sha256sum sample               # its fingerprint
ls -l sample                   # size (tiny + few imports can mean packed)
strings -n 8 sample | less     # printable runs of 8+ characters
strings -n 8 -e l sample       # UTF-16LE strings, common in Windows programs
```

- **`file`** reads the magic bytes and headers: `ELF 64-bit LSB pie executable, x86-64, dynamically linked, ... stripped` tells you a lot in one line.
- **Hashes** identify a file exactly. Use SHA-256 for anything you'll share. Before analyzing a suspicious sample, search its hash on a threat-intelligence site like VirusTotal: someone may have done the work already. **Search by hash; don't upload** files that might be confidential, since uploads can become visible to other researchers.
- **`strings`** pulls out human-readable text: error messages, URLs, file paths, format strings (`"%s:%d"`), library names, sometimes passwords. A handful of meaningless strings and very few imports is the classic sign of a **packed** or encrypted binary (Section 27).

#### Detect It Easy
**Detect It Easy (DIE)** is a free, open-source identifier for executables. It recognizes compilers (GCC, MSVC, Go, Rust, Delphi …), linkers, installers, and dozens of packers and protectors, and shows section **entropy** (randomness; packed or encrypted data scores close to 8 bits per byte). It has a GUI (`die`) and a command-line version (`diec`), and runs on Windows, Linux and macOS; download it from its GitHub releases page.

```bash
diec sample           # e.g. "Compiler: GCC ... Packer: UPX(...)"
diec -e sample        # entropy per section
```

#### Two more triage helpers worth knowing
- **`checksec`** (shipped with pwntools as `pwn checksec`) lists exploit mitigations: PIE, stack canary, NX (non-executable stack), RELRO. Mostly a vulnerability-research tool, but handy for knowing what you're looking at.
- **FLOSS and capa** from Mandiant: FLOSS (FLARE Obfuscated String Solver) recovers strings that are built or decoded at run time, and capa flags capabilities ("encrypts data using AES", "creates a service") by matching code patterns. Both are standard in malware triage.

> [!TIP]
> **Keep a notes file from minute one.** A plain `notes.md` next to the sample with the hash, `file` output, interesting strings and your questions saves you from redoing triage next week.

> **Try It Yourself (5 mins):** Triage `/usr/bin/ssh` (or any system binary): `file`, `sha256sum`, `strings -n 10 | grep -i -E 'key|known_hosts' | head`. Write three facts about it in a `notes.md` without opening a disassembler.

---

### 14. Peeking Inside: `readelf`, `objdump`, `nm` and `otool`

#### Why it matters
Before Ghidra, there were (and still are) the classic command-line tools. They're instant, scriptable and available on every build server. You'll use them for quick questions ("does this call `system`?") and when Ghidra's view looks suspicious and you want a second opinion.

#### Linux: GNU binutils
| Question | Command |
| :--- | :--- |
| Header, entry point, architecture | `readelf -h bin` |
| Sections (with sizes and flags) | `readelf -S -W bin` |
| Segments (what the loader maps) | `readelf -l -W bin` |
| Needed libraries | `readelf -d bin \| grep NEEDED` |
| Imported/exported dynamic symbols | `readelf --dyn-syms -W bin` or `nm -D bin` |
| All symbols (unstripped binaries) | `nm -C bin` (`-C` demangles C++) |
| Disassemble code | `objdump -d -M intel bin` |
| Disassemble one function | `objdump -d -M intel --disassemble=main bin` |
| Dump a section as hex | `objdump -s -j .rodata bin` |
| Mixed source + assembly (with `-g`) | `objdump -d -S -M intel bin` |

> [!WARNING]
> **Don't run `ldd` on untrusted binaries.** `ldd` can end up executing the program to find its libraries. Use `readelf -d` or `objdump -p` instead, which only read the file.

`objdump` works on PE files too (`objdump -x program.exe` shows the headers and import tables), which is handy for a quick look at Windows binaries from Linux.

#### macOS: `otool` and friends
| Question | Command |
| :--- | :--- |
| Linked libraries | `otool -L bin` |
| Mach-O header | `otool -hv bin` |
| Load commands | `otool -l bin` |
| Disassemble | `otool -tV bin` or `objdump -d bin` (LLVM's) |
| Symbols | `nm -m bin` |
| Which architectures in a universal binary | `lipo -info bin` |
| Code signature | `codesign -dvv bin` |

#### Reading `objdump` output
```text
0000000000001169 <main>:
    1169:  f3 0f 1e fa        endbr64
    116d:  55                 push   rbp
    116e:  48 89 e5           mov    rbp,rsp
    1171:  48 8d 05 8c 0e 00 00   lea    rax,[rip+0xe8c]   # 2004 <_IO_stdin_used+0x4>
    1178:  48 89 c7           mov    rdi,rax
    117b:  e8 d0 fe ff ff     call   1050 <puts@plt>
```
Left to right: address, raw bytes, instruction. `endbr64` is a control-flow-protection marker (Intel CET) at the start of functions; ignore it. The `lea` loads the address of a string at `0x2004`, and `objdump -s -j .rodata` would show that it's `"Hello, reverser!"`.

The limitation: `objdump` disassembles linearly, top to bottom, and has no idea what's code and what's data, no cross-references, and no decompiler. That's what Ghidra adds.

> **Try It Yourself (5 mins):** Run `objdump -d -M intel --disassemble=main hello` on the `hello` from Section 5. Find the `call` to `puts@plt`, then run `objdump -s -j .rodata hello` and find the string it prints.

---

### 15. Ghidra: Installing It and Your First Project

#### Why it matters
Ghidra is free, open source, runs on Windows, macOS and Linux, understands dozens of CPU architectures, and includes a decompiler that rivals commercial tools. It's the default choice for students and a serious tool for professionals. Time to install it properly.

#### Install
Ghidra is a Java application. As of Ghidra 12.2 (October 2026), it needs **JDK 25** (64-bit); the 12.0 and 12.1 releases needed JDK 21. Check the "Install" section of the release notes for the version you download.

```bash
# 1. A JDK (Ubuntu 24.04 has OpenJDK 25 in the universe repo; Eclipse Temurin from adoptium.net also works)
sudo apt install -y openjdk-25-jdk
java -version

# 2. Download the release zip from github.com/NationalSecurityAgency/ghidra/releases
#    (the file named ghidra_<version>_PUBLIC_<date>.zip, NOT "Source code")
cd ~/Downloads
sha256sum ghidra_12.2_PUBLIC_*.zip      # compare with the SHA-256 on the release page
unzip ghidra_12.2_PUBLIC_*.zip -d ~/tools

# 3. Launch
~/tools/ghidra_12.2_PUBLIC/ghidraRun
```

On Windows, run `ghidraRun.bat`; on macOS, the same `ghidraRun` script (Homebrew users can `brew install --cask ghidra`). To use Python 3 scripts (Section 22), launch with `support/pyghidraRun` instead; it offers to install the `pyghidra` package the first time. Never unzip a new version on top of an old one; unzip side by side and delete the old folder later.

#### The mental model: projects, programs and tools
```mermaid
flowchart TD
    P["Project (a folder of your work)"] --> F1["Program: keycheck"]
    P --> F2["Program: libfoo.so"]
    P --> F3["Program: keycheck_v2"]
    F1 --> CB["CodeBrowser tool (listing, decompiler...)"]
    F1 --> DBG["Debugger tool"]
    F1 --> VT["Version Tracking tool (compare to keycheck_v2)"]
```

- A **project** is a container on disk (a `.gpr` file and a `.rep` folder) holding your imported **programs** and everything you've learned about them: names, types, comments. Your annotations live here, not in the original binary.
- A **tool** is a window that works on a program. The **CodeBrowser** (the dragon icon) is where you'll live.

#### Import and analyze
1. **File → New Project → Non-Shared Project.** Pick a folder like `~/re-projects` and a name like `practice`.
2. **File → Import File** (or drag the binary onto the project window). Ghidra detects the **format** (ELF, PE, Mach-O, raw binary) and the **language** (processor, endianness, size, compiler), for example `x86:LE:64:default` with compiler `gcc`. For normal executables, accept the defaults. For raw firmware dumps you'll have to choose these yourself (Section 39).
3. Ghidra shows an import summary. Read it: it lists libraries it couldn't find and any warnings.
4. Double-click the program to open it in the CodeBrowser. Ghidra asks **"Analyze now?"** Say yes.

#### Auto-analysis options
The analysis dialog lists dozens of **analyzers**. Defaults are good; these are the ones worth understanding:

| Analyzer | What it does | When to change it |
| :--- | :--- | :--- |
| ASCII Strings | Finds and defines strings | Leave on |
| Decompiler Parameter ID | Uses the decompiler to infer parameters and types | On by default for some formats; turn on for better signatures on stripped code (slower) |
| DWARF / PDB | Applies debug info if present | Leave on; point PDB at a symbol file if you have one |
| Demangler GNU / Microsoft | Turns C++ mangled names into readable ones | Leave on |
| Function ID | Recognizes known library functions by hash | Leave on; a huge help on statically linked binaries |
| Non-Returning Functions | Marks functions like `exit` that never return | Leave on; errors here cause "garbage after call" bugs |
| Aggressive Instruction Finder | Hunts for code in unclaimed bytes | Off by default; try it on stripped firmware, but expect false positives |

Analysis takes seconds for a small program and can take many minutes for a large one; the progress bar sits at the bottom right. You can re-run it later with **Analysis → Auto Analyze**, or run a single analyzer with **Analysis → One Shot**.

> [!NOTE]
> **Check the security advisories.** Ghidra's README links to its security advisories. Ghidra parses untrusted input by design, so stay on a current release and treat project files from strangers with the same caution as binaries from strangers.

> **Try It Yourself (10 mins):** Install Ghidra, create a project called `practice`, import `/bin/ls` (copy it to `~/re-lab/` first), and let auto-analysis run. When it finishes, look at the bottom-right status and the **Window → Functions** list. How many functions did Ghidra find?

---

### 16. A Tour of the CodeBrowser

#### Why it matters
The CodeBrowser packs a lot onto one screen. Knowing what each panel is for, and that they're all linked, turns it from overwhelming into a cockpit.

#### The main panels
| Panel | What it shows | Open it from |
| :--- | :--- | :--- |
| **Program Trees** | The binary's sections/segments (`.text`, `.data` …) | Window → Program Trees |
| **Symbol Tree** | Imports, exports, functions, labels, classes, namespaces | Window → Symbol Tree |
| **Listing** | The disassembly: addresses, bytes, instructions, data, comments, cross-reference annotations | Center of the screen |
| **Decompiler** | C-like pseudocode for the current function | Window → Decompiler |
| **Data Type Manager** | All types: built-ins, the program's own, and loaded archives like libc headers | Window → Data Type Manager |
| **Console** | Script output and messages | Window → Console |
| **Function Graph** | The current function as a flowchart of basic blocks | Window → Function Graph |
| **Defined Strings** | Every string Ghidra found | Window → Defined Strings |
| **Function Call Trees** | Who calls this function, and what it calls | Window → Function Call Trees |

All panels are **synchronized**: click a line in the decompiler and the listing jumps to the matching instruction, and vice versa. That link is the heart of the workflow: read in the decompiler, verify in the listing.

#### Reading the Listing
```text
                     undefined FUN_00101189(long param_1)
     undefined         AL:1           <RETURN>
     long              RDI:8          param_1
     undefined4        Stack[-0xc]:4  local_c
                     FUN_00101189                         XREF[1]:  FUN_001011ef:0010124b(c)
00101189 f3 0f 1e fa     ENDBR64
0010118d 55              PUSH       RBP
0010118e 48 89 e5        MOV        RBP,RSP
00101191 48 89 7d e8     MOV        qword ptr [RBP + local_20],RDI
```
- The header shows the function's **signature** as Ghidra currently believes it, plus its parameters and locals with their storage (register or stack offset).
- `XREF[1]: FUN_001011ef:0010124b(c)` means "one reference: a **c**all from address `0010124b` inside `FUN_001011ef`." Double-click it to go there.
- Names like `FUN_00101189` (function), `DAT_00104010` (data), `LAB_001011c4` (code label), `s_Hello_00102004` (string) and `PTR_` (pointer) are Ghidra's placeholders. Replacing them with real names is your main job.

#### Reading the Decompiler
The decompiler rebuilds C from the instructions. It's astonishingly good and **always a guess**. Its quality depends almost entirely on the types and signatures it's been given, which is why so much of this part is about fixing types. Colors and names help: `param_1` is an argument, `local_c` is a stack variable at offset `-0xc`, `uVar1` is a value the decompiler invented for a register (`u` for undefined type, `i` for int, `p` for pointer, `b` for byte/bool, `l` for long, `c` for char).

#### The Function Graph
**Window → Function Graph** draws the current function as boxes (basic blocks: straight-line runs of instructions) joined by arrows (green for "condition true," red for "false," blue for unconditional). Loops show up as arrows pointing back up. It's the fastest way to see the *shape* of a complicated function before reading it.

> [!TIP]
> **Save your layout.** Arrange panels the way you like (decompiler to the right of the listing is popular), then **File → Save Tool**. Ghidra remembers it for every program.

> **Try It Yourself (10 mins):** In your `/bin/ls` project, open **Window → Defined Strings**, filter for `usage`, double-click a result, and follow its XREF to the code that uses it. Open the Decompiler and Function Graph for that function and click between them to see the synchronization.

---

### 17. Navigation and Cross-References

#### Why it matters
Reversing is mostly *moving around*: from a string to the code that prints it, from an import to every function that calls it, from a function to its callers until you reach `main`. Fast navigation is the difference between a fun afternoon and a frustrating one.

#### The idea: references are a web
A **cross-reference (XREF)** records that one location refers to another: code calls a function, reads a global, or loads a string's address. Ghidra builds these during analysis. Follow references **to** something to find who uses it; follow references **from** something to see what it uses.

#### Essential navigation
| Want to | Do this |
| :--- | :--- |
| Go to an address or symbol | Press `G`, type `main`, `0x101189` or `puts` |
| Follow a reference | Double-click the name or address |
| Go back / forward | `Alt+Left` / `Alt+Right` (or the arrow buttons in the toolbar) |
| List all references to the thing under the cursor | Right-click → References → Show References to (`Ctrl+Shift+F`) |
| See callers and callees as a tree | Window → Function Call Trees |
| Highlight every use of a variable or register | Middle-click it (in Listing or Decompiler) |
| Jump to the entry point | Symbol Tree → Exports → `entry` (or `_start`) |

#### Three classic starting moves
1. **Strings in:** find a telling string ("Invalid license", "password", "http://"), show references to it, and land in the code that uses it.
2. **Imports in:** in the Symbol Tree under **Imports**, find an interesting library function (`strcmp`, `memcmp`, `fopen`, `connect`, `CreateFileW`, `CryptDecrypt`), show its references, and look at every caller. Comparison functions next to a "wrong password" string are a classic.
3. **Entry point down:** start at `entry`/`_start`, find the call to `__libc_start_main` (Linux) or the CRT startup that calls `main`/`WinMain` (Windows), and step into `main`.

#### Reference types in the Listing
XREF annotations carry a letter: `(c)` call, `(j)` jump, `(R)` read, `(W)` write, `(*)` pointer/address taken. "Who **writes** this global?" is a different question from "who **reads** it?", and the letters answer it at a glance.

> [!TIP]
> **Bookmark as you go.** `Ctrl+D` adds a bookmark at the cursor with a note. **Window → Bookmarks** lists them all. When you find something interesting but need to keep exploring, bookmark it so you can come back.

> **Try It Yourself (10 mins):** In `/bin/ls`, open the Symbol Tree, expand **Imports**, find `getenv`, and use Show References to see which functions read environment variables. Middle-click a variable in one of them to highlight its uses. Bookmark the most interesting caller.

---

### 18. Making Sense: Renaming, Retyping, Signatures and Comments

#### Why it matters
Raw decompiler output is full of `FUN_00101189(param_1)` and `*(int *)(lVar2 + 0x10)`. Every name and type you add makes the rest of the program clearer, because Ghidra propagates your knowledge to every caller and every use. Annotating isn't busywork; it's how understanding compounds.

#### Rename anything: `L`
Put the cursor on a function, variable, label or parameter (in the Decompiler or Listing) and press **`L`**. Type a meaningful name. Good names state what something *does* or *holds*: `check_license`, `user_name`, `expected_serial`. If you're unsure, say so: `maybe_decrypt_config` is far more useful than `FUN_00104a20`.

#### Retype a variable: `Ctrl+L`
In the Decompiler, put the cursor on a variable and press **`Ctrl+L`** (Retype Variable). Type a C type: `char *`, `uint32_t`, `struct license *`. The decompiler re-renders instantly. Changing `long param_1` to `char *param_1` is often what turns a page of pointer arithmetic into readable code.

#### Fix the function signature
Right-click the function name in the Decompiler → **Edit Function Signature**, and write it like a C prototype:

```c
uint32_t hash_name(char *s)
```

You can also set the **calling convention** here (`__stdcall`, `__fastcall`, `__thiscall` for 32-bit; usually `__cdecl`/default for x86-64) and mark functions **No Return**. Callers update immediately: every `FUN_00101189(lVar1)` becomes `hash_name(user)`.

#### Equates and data types in the Listing
- **`T`** on a data location sets its type (choose `string`, `dword`, a struct…).
- **`E`** on a constant creates an **equate**, a name for a number: turn `0x1f` into `HASH_MULT`, or `2` into `O_RDWR`.
- Right-click a constant in the Decompiler → **Convert** to show it as hex, decimal, char or binary.
- **`D`** disassembles undefined bytes; **`F`** creates a function at the cursor; **`C`** clears code back to raw bytes. These are your tools when analysis missed something.

#### Comments: `;`
Press **`;`** in the Listing for an end-of-line comment, or right-click for **Pre**, **Post**, **Plate** (a box above a function) and **Repeatable** comments (shown wherever the location is referenced). In the Decompiler, right-click → **Comments** → Set Pre Comment. Use plate comments for a one-paragraph function summary; future you will be grateful.

#### A workflow that works
1. Start at a function you understand a little (from a string or import).
2. Rename the obvious things: parameters whose role is clear, locals used as loop counters, calls you recognize.
3. Retype pointers that are clearly strings or structs.
4. Write a one-line plate comment with what the function does.
5. Move to a caller or callee and repeat. Each pass makes the next easier.

> [!NOTE]
> **Undo is your friend.** `Ctrl+Z` undoes renames and retypes. Ghidra also keeps a version history when you save a program (**File → Save**), so don't be afraid to experiment.

> **Try It Yourself (10 mins):** In `/bin/ls`, pick a small function that calls `getenv`. Rename the function based on the environment variable it reads, retype its result to `char *`, and add a plate comment. Then look at its callers: your new name appears there too.

---

### 19. Recovering Structs with the Data Type Manager

#### Why it matters
Real programs pass structs around constantly: a `struct license *`, a connection object, a file header. Until Ghidra knows the layout, every field access is `*(int *)(param_1 + 0x10)` noise. Define the struct once, apply it, and dozens of functions become readable at the same time.

#### The idea: a stencil over memory
A struct type is a stencil you lay over a block of bytes: "bytes 0–15 are `user`, bytes 16–19 are `serial`, byte 20 is `tier`." You infer the stencil from how the code uses offsets (Section 12), then hand it to Ghidra.

#### Way 1: let the decompiler draft it
In the Decompiler, right-click a pointer variable that's used with several offsets → **Auto Create Structure**. Ghidra builds a struct named something like `astruct` with fields such as `field_0x10` sized by how they're accessed, and retypes the variable as a pointer to it. Then open the struct (double-click it in the Data Type Manager) and rename the fields. **Auto Fill in Structure** adds newly discovered fields to an existing struct.

#### Way 2: write it yourself
In the **Data Type Manager**, right-click your program's folder (it has the program's name) → **New → Structure**. The Structure Editor opens: add rows with a data type and name, and watch the offsets. Use `undefined1` fillers for bytes you don't understand yet; don't invent meaning.

#### Way 3: paste C
If you know (or have guessed) the C definition, **File → Parse C Source** lets you feed Ghidra a header. For a quick one-off, the Structure Editor also accepts types typed by name, including other structs and pointers.

```c
struct license {
    char     user[16];   /* 0x00 */
    uint32_t serial;     /* 0x10 */
    uint8_t  tier;       /* 0x14 */
};
```

#### Apply it
- To a **variable or parameter**: `Ctrl+L` in the Decompiler and type `license *`.
- To **data in memory** (a global): select the address in the Listing, press `T`, choose the struct.

The payoff is immediate: `*(uint *)(param_1 + 0x10) == uVar1` becomes `lic->serial == expected`.

#### Type archives
Ghidra ships **data type archives** (`.gdt` files) with standard library and Windows API types. In the Data Type Manager, click the arrow menu → **Open File Archive** to load more. Analysis already applies the common ones, which is why calls like `strncpy(dest, src, n)` get proper parameter names for free.

> [!TIP]
> **Padding is a clue, not a mistake.** If a `uint8_t` is followed by a `uint32_t`, the compiler inserts 3 bytes of padding so the `uint32_t` is 4-byte aligned. Odd-looking gaps in offsets usually mean alignment, and they tell you about field sizes.

> **Try It Yourself (10 mins):** Compile Section 12's `getid` example with `gcc -O1 -c` and import the `.o` into Ghidra. In the decompiler, retype `p` as a struct you create with fields `x`, `y` and `id`. Watch `*(long *)(p + 8)` turn into `p->id`.

---

### 20. Searching: Strings, Scalars and Instruction Patterns

#### Why it matters
Sometimes you know *what* you're looking for (a magic number, an error message, a crypto constant) but not *where* it is. Ghidra's search tools find it in seconds across the whole program.

#### The Search menu
| Search | Use it for | Example |
| :--- | :--- | :--- |
| **Search → For Strings** | Strings analysis missed, with minimum length and encoding options | Finding UTF-16 strings in a Windows binary |
| **Window → Defined Strings** | Strings already found; has a live filter | `password`, `http`, `%s` |
| **Search → For Scalars** | Constants used as instruction operands | `0x67452301` (MD5/SHA-1 init), `0xEDB88320` (CRC-32) |
| **Search → Memory** (`S`) | Byte patterns, strings or numbers anywhere in memory | Hex `de ad be ef`, with `.` or wildcards |
| **Search → Program Text** | Text in the Listing: labels, comments, mnemonics | Every `XOR` with a non-zero constant |
| **Search → For Instruction Patterns** | A sequence of instructions, with operands you can mask out | Every `cmp reg, imm` followed by `jbe` |

#### Constants are fingerprints
Many algorithms use well-known constants. Search for scalars like `0x67452301` and you'll find hash initialization; `0x63` near a 256-byte table hints at the AES S-box; `0x9E3779B9` shows up in TEA and in many hash functions. Plugins like **FindCrypt** for Ghidra automate this. Remember the ARM64 caveat from Section 10: large constants may be built from 16-bit halves, so search for each half if the full value doesn't hit.

#### Instruction pattern search
Select a few instructions in the Listing, then **Search → For Instruction Patterns**. Ghidra shows their bytes and lets you mask operands, so "`call` to anything, then `test eax, eax`, then `jne`" becomes a reusable pattern. It's the right tool for finding every copy of an inlined check.

> **Try It Yourself (5 mins):** In your `/bin/ls` project, run **Search → For Scalars** with a specific value of `0x2f` (the `/` character). Look at a few hits in the Decompiler: they're path-handling code. Then try **Search → Memory** for the string `--help`.

---

### 21. Patching and Exporting

#### Why it matters
Sometimes understanding isn't enough and you need to change behavior: skip a broken check in your own legacy tool, neutralize a call while testing, or make a crackme always succeed to prove you found the right branch. Patching is also how you confirm a theory: "if this `jne` is the license check, flipping it should accept any key."

#### Patch an instruction
Right-click an instruction in the Listing → **Patch Instruction**. The instruction becomes editable; type the new assembly (for example change `JNZ` to `JZ`, or replace a call with `NOP`s) and press Enter. Ghidra assembles it and shows the new bytes. For raw bytes, use the **Bytes** window (**Window → Bytes**, then toggle editing with the pencil icon).

Keep patches the **same size or smaller** than the original, padding with `NOP`s (`0x90` on x86). Growing an instruction overwrites the next one.

#### Export the patched file
**File → Export Program**, choose the **Original File** format, and pick an output name. That writes the original binary with your byte changes applied. Then:

```bash
chmod +x keycheck.patched
./keycheck.patched alex 0 0
```

Formats like **C/C++** (dump the decompiled code), **ASCII** (the Listing as text) and **XML** are useful for reports and diffs. On macOS, a patched Mach-O needs re-signing before it runs: `codesign -f -s - file` applies an ad-hoc signature.

> [!CAUTION]
> **Patching changes the program; it doesn't explain it.** In malware analysis, patching out an anti-debug check (Section 27) is a legitimate way to keep analyzing. Patching license checks in software you don't own is exactly what Section 2 warned about. Practice on your own binaries.

> **Try It Yourself (10 mins):** Write `int main(void){ int ok = 0; if (ok) puts("unlocked"); else puts("locked"); }`, compile with `gcc -O0`, open it in Ghidra, find the conditional jump that skips `"unlocked"`, patch it, export with **Original File**, and run the result.

---

### 22. Scripting Ghidra with Java and Python (PyGhidra)

#### Why it matters
Anything you do three times by hand, you should script: rename every function that references a string, list all callers of `memcpy`, decrypt every encoded string in a binary. Ghidra's whole API is open to scripts, which turns hours of clicking into seconds.

#### The two languages
- **Java** is Ghidra's native language. Java scripts run anywhere Ghidra runs, no setup needed.
- **Python 3 via PyGhidra.** Since Ghidra 12.0, **PyGhidra** (CPython 3 talking to Ghidra's Java through JPype) is the default Python engine. Launch Ghidra with `support/pyghidraRun` to use it. Older Jython (Python 2) scripts still work if they start with a `# @runtime Jython` header line.

Open **Window → Script Manager** to browse hundreds of bundled scripts, run them, or create your own (the page-with-plus icon). Your scripts go in `~/ghidra_scripts` by default.

#### The flat API
Scripts get handy globals: `currentProgram`, `currentAddress`, `currentFunction`, `monitor` (for progress and cancellation), plus helper methods such as `getFunctionContaining(addr)`, `getReferencesTo(addr)`, `getBytes(addr, n)`, `createLabel(...)`, `toAddr(0x101189)` and `println(...)`. Changes a script makes are wrapped in a transaction for you, so `Ctrl+Z` undoes a whole script run.

#### A Java script: list the big functions
```java
// ListBigFunctions.java - print functions larger than 500 bytes.
// @category ProEnough
import ghidra.app.script.GhidraScript;
import ghidra.program.model.listing.Function;

public class ListBigFunctions extends GhidraScript {
    @Override
    protected void run() throws Exception {
        for (Function f : currentProgram.getFunctionManager().getFunctions(true)) {
            long size = f.getBody().getNumAddresses();
            if (size > 500) {
                println(f.getName() + " @ " + f.getEntryPoint() + " : " + size + " bytes");
            }
        }
    }
}
```

#### A PyGhidra script: who calls the interesting imports?
```python
# xref_report.py - list callers of interesting library functions and decompile them.
# @category ProEnough
from ghidra.app.decompiler import DecompInterface

WATCH = {"strcmp", "strncmp", "memcmp", "strlen", "strtoul", "puts", "printf"}

fm = currentProgram.getFunctionManager()
callers = {}
# Check both local/thunk functions (ELF/Mach-O PLT) and pure external imports (PE IAT / -fno-plt).
for func in list(fm.getFunctions(True)) + list(fm.getExternalFunctions()):
    if func.getName() in WATCH:
        for ref in getReferencesTo(func.getEntryPoint()):
            caller = getFunctionContaining(ref.getFromAddress())
            if caller is not None and not caller.isThunk():
                callers.setdefault(caller, set()).add(func.getName())

ifc = DecompInterface()
try:
    ifc.openProgram(currentProgram)
    for caller, names in sorted(callers.items(), key=lambda kv: kv[0].getEntryPoint().getOffset()):
        print("== %s @ %s calls %s" % (caller.getName(), caller.getEntryPoint(), ", ".join(sorted(names))))
        result = ifc.decompileFunction(caller, 30, monitor)
        if result.decompileCompleted():
            print(result.getDecompiledFunction().getC())
finally:
    ifc.dispose()    # always free the native decompiler subprocess
```

Save it in `~/ghidra_scripts`, refresh the Script Manager, and run it on any program. You'll use it again in Part 6.

#### Using PyGhidra outside Ghidra
PyGhidra is also a normal Python library (`pip install pyghidra`, with `GHIDRA_INSTALL_DIR` set), so a plain Python program can open projects, import and analyze binaries, and run scripts, all without the GUI. The `pyghidra` package documentation shows the current API (`pyghidra.start()`, `open_project()`, `program_context()`, `analyze()`).

> [!TIP]
> **Learn the API by reading.** The bundled scripts in Script Manager are the best examples, and **Help → Ghidra API Help** opens the full Javadoc. For Python, `pip install ghidra-stubs` gives your editor autocompletion.

> **Try It Yourself (10 mins):** Save `xref_report.py`, launch Ghidra via `support/pyghidraRun`, open `/bin/ls` and run it. Then edit `WATCH` to include `getenv` and run it again.

---

### 23. Headless Ghidra, Version Tracking, BSim and the Debugger

#### Why it matters
The GUI is for thinking; headless mode is for scale. And three more Ghidra features answer questions you'll eventually have: "what changed between versions?", "have I seen this function before?" and "what happens when it runs?"

#### The headless analyzer
`support/analyzeHeadless` imports, analyzes and runs scripts with no GUI. Perfect for batch triage of a folder of samples or for CI.

```bash
GHIDRA=~/tools/ghidra_12.2_PUBLIC
mkdir -p /tmp/ghidra-proj    # analyzeHeadless requires the project parent directory to exist

# Import every file in bins/, analyze, run a Java script on each, then delete the temporary project
"$GHIDRA"/support/analyzeHeadless /tmp/ghidra-proj batch \
    -import ~/re-lab/bins \
    -scriptPath ~/ghidra_scripts \
    -postScript ListBigFunctions.java \
    -deleteProject

# Python 3 scripts: the same arguments through pyghidraRun in headless mode (-H)
"$GHIDRA"/support/pyghidraRun -H /tmp/ghidra-proj batch \
    -import ~/re-lab/keycheck \
    -scriptPath ~/ghidra_scripts \
    -postScript xref_report.py
```

Other useful flags: `-process` (run scripts on programs already in a project), `-noanalysis`, `-preScript` (runs before analysis, for setting options), `-recursive` (walk directories), `-overwrite`, and `-log file`. `support/analyzeHeadlessREADME.md` in your Ghidra folder documents them all.

#### Version Tracking: diffing two builds
**Version Tracking** (the footprints icon in the project's Tool Chest) compares two programs, such as version 1.0 and 1.1 of a library, and matches functions using several **correlators** (exact bytes, exact instructions, symbol names, data references, and more). It's how you carry your annotations from an old version to a new one, and how **patch diffing** finds the function a security update changed. Accept the matches you trust and apply their names and types in bulk.

#### BSim: "have I seen this before?"
**BSim** (Behavioral Similarity) builds feature vectors from the decompiler's view of each function and stores them in a database. Then you can ask, for a function in front of you, "which functions in my collection look like this?" even across compilers, optimization levels and architectures. It's useful for spotting reused library code or matching a new malware sample to an old family. BSim supports a local H2 file database for experiments and PostgreSQL or Elasticsearch for teams; the BSim tutorial in `docs/GhidraClass/BSim` walks through setup.

#### The Ghidra Debugger
Ghidra includes a full **Debugger** tool (the bug icon in the Tool Chest) that drives `gdb`, `lldb` or Windows' debugging engine through a bridge called Trace RMI, and shows the live process inside Ghidra's Listing and Decompiler. It records a **trace** you can scroll back through, and includes an **emulator** for running code that can't run natively. Ghidra 12.2 added beta "timeless debugging" views for traces recorded with tools like Intel PIN. It needs Python 3 and the underlying debugger installed. Many people still use a standalone debugger (Section 24) alongside Ghidra, which works well too; try both.

> **Try It Yourself (10 mins):** Copy three small system binaries into `~/re-lab/bins/` and run the first headless command above. Watch the log scroll past, then read your script's output lines. You just analyzed three programs without opening a window.

---

## Part 4: Watching Code Run, Other Tools, and Hostile Binaries

Static analysis tells you what the code *could* do. This part is about watching what it *does*: debuggers that pause a program mid-thought, tracers that log every system call, and instrumentation that hooks functions on the fly. Then a fair look at Ghidra's competitors, and what to do when a binary fights back.

### 24. Debugging with `gdb` (plus pwndbg or GEF) and `lldb`

#### Why it matters
A debugger lets you stop a program at any instruction and look at its registers and memory. When the decompiler says "this compares your serial to something," the debugger tells you *what* that something is, right now, on this input. It's the fastest way to confirm or kill a hypothesis.

#### Make `gdb` friendly
Plain `gdb` works, but plugins add a live "context" view of registers, stack, disassembly and backtrace after every step. Pick one:

```bash
# pwndbg (recommended install script from pwndbg.re; it provides a `pwndbg` command)
curl --proto '=https' --tlsv1.2 -LsSf 'https://install.pwndbg.re' | sh -s -- -t pwndbg-gdb

# or GEF (a single Python file loaded by gdb)
bash -c "$(curl -fsSL https://gef.blah.cat/sh)"
```

As always with `curl | sh`, glance at the script first if you can (the Linux guide's "never run a command you can't explain" rule applies). Both plugins default to Intel syntax.

#### The commands you'll actually use
| Want to | `gdb` command | Note |
| :--- | :--- | :--- |
| Start with arguments | `run alex 1234 0` (or `r`) | |
| Stop at the very first instruction | `starti` | Great for stripped binaries |
| Break at a function / address | `break strlen`, `break *0x555555555269` | `*` means "address" |
| Continue | `continue` (`c`) | |
| Step one instruction, into calls | `stepi` (`si`) | |
| Step one instruction, over calls | `nexti` (`ni`) | |
| Run until this function returns | `finish` | Then look at `$rax` |
| Show registers | `info registers` (`i r`) | pwndbg/GEF show them automatically |
| Examine memory | `x/16xb $rsp`, `x/4wx $rdi`, `x/s $rdi` | b/w/g = 1/4/8 bytes; `s` = string |
| Watch a memory location | `watch *(int *)0x555555558010` | Stops when it changes |
| Show the memory map | `info proc mappings` (pwndbg: `vmmap`) | Find where the binary is loaded |
| Backtrace | `bt` | Who called this? |

#### Lining up Ghidra and the debugger
Ghidra loads a Linux PIE at `0x00100000`. Under `gdb` (which disables ASLR by default), check the program's first mapping with `info proc mappings` (or `vmmap` in pwndbg) to get its `runtime_base`—typically `0x555555554000` on x86-64 Linux, or a different base such as `0xaaaaaaaa0000` on ARM64 Linux:

> runtime address = `runtime_base` + (Ghidra address − `0x100000`)

On x86-64, a Ghidra address of `0x00101269` becomes `0x555555555269`. Two shortcuts: pwndbg's `breakrva 0x1269` sets a breakpoint at an offset from the binary's base automatically, and in Ghidra you can **Window → Memory Map → Set Image Base** (the house icon) to match `runtime_base` directly.

#### `lldb` on macOS
On a Mac, `lldb` is the native debugger (it comes with Xcode's command-line tools). Same ideas, different words:

| `gdb` | `lldb` |
| :--- | :--- |
| `break main` | `b main` / `breakpoint set -n main` |
| `break *ADDR` | `br s -a ADDR` |
| `si` / `ni` | `si` / `ni` (`thread step-inst` / `-over`) |
| `info registers` | `register read` |
| `x/4wx $rdi` | `x/4wx $x0` (ARM64) or `memory read` |
| `info proc mappings` | `image list` |

macOS protects system binaries from debugging (System Integrity Protection); practice on programs you compiled.

> **Try It Yourself (10 mins):** Run `gdb -q ./hello` (from Section 5), then `break puts`, `run`, and `x/s $rdi` to see the string about to be printed. Type `bt` to see that `main` called it, then `finish` and `c`.

---

### 25. Tracing and Instrumentation: `strace`, `ltrace`, x64dbg and Frida

#### Why it matters
Sometimes you don't need to stop the program; you just want a log of what it did. Which files did it open? What did it send on the network? What did it pass to `strcmp`? Tracers answer those questions with one command.

#### `strace`: every system call
A **system call** is a request from a program to the kernel: open a file, read, write, connect, start a process. `strace` logs each one with arguments and return values:

```bash
strace -f -e trace=file,network ./program        # file and network syscalls, following child processes
strace -f -o trace.log ./program                 # everything, to a file
sudo strace -p 1234                              # attach to a running process (Ubuntu's ptrace_scope blocks non-root attach)
```
```text
openat(AT_FDCWD, "/home/alex/.config/app/settings.json", O_RDONLY) = -1 ENOENT (No such file or directory)
```
That one line answers "where does it look for its config?" without opening Ghidra.

#### `ltrace`: library calls
`ltrace ./keycheck alex 1234 0` logs calls into shared libraries, such as `strlen("alex") = 4`. When it works, it can reveal a password compared with `strcmp` in seconds. On many modern Linux builds (full RELRO, `-z now`, CET), `ltrace` shows little or nothing; if so, switch to `gdb` breakpoints or Frida.

#### x64dbg on Windows
**x64dbg** is the free, open-source debugger most Windows reversers use (x32dbg for 32-bit programs). Its layout echoes what you know: a CPU view with disassembly, registers, stack and a memory dump. Keys: `F2` toggles a breakpoint, `F7` steps into, `F8` steps over, `F9` runs, `Ctrl+G` goes to an address or expression. Right-click → **Search for → All referenced strings** is a fast way in, and breakpoints on APIs (`bp CreateFileW` in the command bar) show what the program touches. **WinDbg** (Microsoft's debugger) is the other big name, essential for drivers and crash dumps. *(Process Monitor from Sysinternals is the Windows counterpart to `strace` for file and registry activity.)*

#### Frida in brief
**Frida** injects a JavaScript engine into a running process so you can hook functions, read and change arguments, and replace return values, all without recompiling. It works on Linux, Windows, macOS, Android and iOS, which makes it a favorite for mobile app research.

```bash
# On Ubuntu 24.04+, install CLI tools via pipx/uv or inside a python3 -m venv (bare pip is blocked by PEP 668)
pipx install frida-tools                 # or: uv tool install frida-tools
frida-trace -i "strlen" -f ./program     # auto-generates hook stubs that log each call
```
A small hand-written hook looks like this (Frida 17 API):
```javascript
// hook.js - log the string passed to strlen
Interceptor.attach(Module.getGlobalExportByName('strlen'), {
  onEnter(args) { console.log('strlen(' + JSON.stringify(args[0].readUtf8String()) + ')'); }
});
```
Load it with `frida -l hook.js -f ./program` (see `frida --help` for passing program arguments). Frida's API changes between major versions, so check the docs at `frida.re` when examples from the internet don't run.

> **Try It Yourself (5 mins):** Run `strace -e trace=openat ls /tmp 2>&1 | tail -5` and identify which files `ls` opens besides the directory itself (locale files and libraries). Then `strace -c ls /tmp` for a summary count of syscalls.

---

### 26. Other Disassemblers, Compared Fairly

#### Why it matters
Ghidra is a great default, but it isn't the only serious tool, and job listings, write-ups and teammates will mention the others. Each has real strengths.

| Tool | Cost and license | Strengths | Trade-offs |
| :--- | :--- | :--- | :--- |
| **Ghidra** | Free, open source (Apache 2.0) | Decompiler for every supported architecture, huge processor list, collaboration server, scripting, Version Tracking, BSim, debugger | Java UI feels dated; large binaries can be slow to analyze |
| **IDA Free** | Free for non-commercial use | The industry-standard disassembler UI; cloud decompiler for x86/x64 | Limited architectures and features vs. Pro; no commercial use |
| **IDA Pro** | Commercial subscription, expensive | Polished, fast, Hex-Rays decompilers for major architectures, decades of plugins and FLIRT library signatures; long the professional standard | Price; decompilers are per-architecture add-ons depending on edition |
| **Binary Ninja** | Free edition (non-commercial, limited); paid Personal and Commercial | Modern UI, excellent Python API, layered intermediate languages (LLIL/MLIL/HLIL) that are great for automated analysis, built-in debugger | Smaller plugin ecosystem than IDA |
| **radare2** | Free, open source | Command-line, scriptable, runs everywhere including over SSH, great for quick looks and exotic formats | Steep learning curve; terse commands |
| **rizin + Cutter** | Free, open source | rizin is a 2020 fork of radare2 focused on stability; Cutter is its Qt GUI, with a Ghidra-decompiler plugin (`rz-ghidra`) | Smaller community than Ghidra |

Honest opinions: **learn Ghidra first** because it's free with no strings and has everything. Try **IDA Free** so the IDA-based write-ups you read make sense. Try **Binary Ninja's free edition** if you love scripting. Learn a few **radare2/rizin** commands (`r2 -A bin`, then `afl` to list functions, `pdf @ main` to print a function) for when you're on a headless box. Skills transfer: names, types, xrefs and structs work the same way everywhere.

> **Try It Yourself (10 mins):** Install radare2 (`sudo apt install radare2`, or build from GitHub for the newest version), open `hello` with `r2 -A hello`, run `afl`, then `pdf @ main`. Compare its view with Ghidra's for the same function.

---

### 27. Obfuscation and Anti-Analysis: Recognizing When a Binary Fights Back

#### Why it matters
Malware authors and some commercial vendors work hard to make reversing slow. You don't need to master their tricks, but you do need to **recognize** them so you don't waste a day reading an unpacking stub thinking it's the real program. This section is about recognition and safe handling, not evasion.

#### Packers
A **packer** compresses or encrypts the real program and wraps it in a small stub that unpacks it into memory at run time. Signs you're looking at one:

- Very few imports (often just `LoadLibrary`/`GetProcAddress` or a handful of libc calls).
- Few or meaningless strings.
- High entropy sections (close to 8.0 in Detect It Easy).
- Odd section names (`UPX0`/`UPX1`, `.vmp0`, random characters) and a section that's empty on disk but large in memory.
- Ghidra finds only a few functions, and the decompiler output is a loop writing into memory followed by a jump to a computed address.

**UPX** is the common, legitimate, open-source packer used to shrink executables. DIE identifies it, and UPX itself reverses it: `upx -d packed -o unpacked`. Malware often uses modified UPX or custom packers that `upx -d` refuses; then analysts let the sample unpack itself in a sandbox VM and dump the unpacked image from memory with debugger plugins. Commercial **protectors** (VMProtect, Themida and similar) go further, translating code into a custom virtual machine's bytecode, which is a specialist topic.

#### Code obfuscation
- **String encryption:** strings are decrypted just before use. FLOSS (Section 13) or a short script that reimplements the decryptor (Section 22) recovers them.
- **Control-flow flattening:** a function's blocks are rearranged into one big `switch` inside a loop driven by a state variable. The Function Graph looks like a star.
- **Opaque predicates:** conditions that always go one way but are hard for tools to prove, adding fake branches.
- **Junk code and overlapping instructions:** bytes designed to confuse linear disassemblers.
- **API hashing:** instead of importing `CreateFileW`, the code walks loaded modules and compares hashes of export names. A constant like `0x7C0017A5` being compared in a loop over export names is the giveaway.

#### Anti-debugging and anti-VM checks
| Check | Platform | What it looks like |
| :--- | :--- | :--- |
| `IsDebuggerPresent`, `CheckRemoteDebuggerPresent` | Windows | Imports with these names, or reads of the PEB `BeingDebugged` byte |
| `NtQueryInformationProcess(ProcessDebugPort)` | Windows | Call into `ntdll` with class `7` |
| `ptrace(PTRACE_TRACEME)` | Linux | Fails if a debugger is already attached |
| `TracerPid` in `/proc/self/status` | Linux | String `TracerPid` in the binary |
| Timing checks | All | `rdtsc` or clock calls around code; big differences mean single-stepping |
| VM detection | All | `cpuid` with leaf `0x40000000`, VMware/VirtualBox strings, MAC address prefixes, registry keys |

When you spot one during analysis, note it, and in your isolated lab either step past it in the debugger or patch it in a copy (Section 21). Then keep going. Never use these techniques to make software of your own evade security tools.

> [!WARNING]
> **Packed means "assume it's hostile."** A packed binary from an unknown source belongs in the malware lab (Section 28), not on your daily VM.

> **Try It Yourself (10 mins):** Pack your statically linked `hello-static` from Section 5 (tiny dynamic `hello` is too small for UPX to compress; rebuild with `gcc -static hello.c -o hello-static` if needed): `sudo apt install upx-ucl`, then `upx -o hello-static.upx hello-static`. Compare `strings`, `readelf -S` and DIE's entropy for both. Open `hello-static.upx` in Ghidra and see how little it finds. Finally `upx -d hello-static.upx -o hello-static.unpacked` and confirm it matches the original's behavior.

---

### 28. Malware Analysis Lab Hygiene

#### Why it matters
Malware is written to escape, spread, encrypt and steal. Analysts handle live samples safely every day by following boring rules consistently. Break the rules once and the sample may reach your real files, your accounts or your employer's network.

#### The layout
```mermaid
flowchart TD
    H["Host computer (never runs samples)"] --> HV["Hypervisor"]
    HV --> W["Windows analysis VM (FLARE-VM)"]
    HV --> R["Linux VM (REMnux): fake internet, tools"]
    W -- "isolated internal network (no host NIC)" --> R
    R -- "no route" --x I["Real internet and home network"]
```

#### The rules
1. **Dedicated VMs.** Use a Windows VM with **FLARE-VM** (Mandiant's script that installs a standard Windows reversing toolkit; follow the README on its GitHub page exactly, in a fresh throwaway VM) and/or **REMnux** (a Linux distribution for malware analysis, currently based on Ubuntu 24.04, available as a ready-made virtual appliance or via its installer).
2. **Snapshot before, revert after.** Every sample runs from a clean snapshot. Revert when done, every time.
3. **No network to the real world—or the host.** Put your analysis VMs on an **internal network** (called "Internal Network" in VirtualBox, "LAN Segment" in VMware) with no host adapter. Avoid **host-only** networking for live malware: host-only gives your host OS an IP on the same virtual subnet, letting scanning or worm-like samples reach services listening on your host. If the sample needs "internet," give it a fake one on that internal network: REMnux can run **INetSim**, which answers DNS, HTTP and other protocols with canned responses, and **FakeNet-NG** does the same on Windows.
4. **No shared folders, clipboard or drag-and-drop** between host and analysis VM. Turn them off in the VM settings.
5. **Handle samples defanged.** Store them in password-protected archives (the community convention is the password `infected`), and rename them with extensions like `.malware` so nobody double-clicks them.
6. **Get samples from research sources** such as MalwareBazaar, never from live attacks against people.
7. **Keep the hypervisor updated.** VM escapes are rare but real.
8. **Mind data rules.** Samples from your employer's incidents may contain customer data; follow their policies about where analysis happens and what tools (including online sandboxes and AI services) may see it.

> [!CAUTION]
> **The most common lab failure isn't an exotic VM escape; it's a shortcut.** Running "just one quick test" on the host, leaving a shared folder enabled, or bridging the network to download one more tool. Make the safe path the easy path.

> **Try It Yourself (20 mins):** Import the REMnux virtual appliance into your hypervisor, attach its network adapter to an **internal network** (or VMware LAN Segment) with static IPs (e.g., `198.51.100.10` for REMnux and `198.51.100.20` for a second VM), take a snapshot, and run `inetsim` (see the REMnux docs for starting it). From the second VM on the same internal network, `curl http://198.51.100.10/` and see INetSim's fake page. No malware needed to practice the setup.

---

## Part 5: AI-Assisted Reversing with ReVa

Large language models are surprisingly good at the tedious middle of reversing: reading a hundred small functions, proposing names, spotting a familiar algorithm, summarizing what a call graph does. They're also confidently wrong often enough that you must check them. This part shows how to put an AI assistant *inside* Ghidra with **ReVa**, how to work with it, and where the limits are.

### 29. What ReVa Is (and How AI Talks to Ghidra)

#### Why it matters
Pasting decompiled functions into a chat window works for one function. It falls apart for a real program: the model can't follow cross-references, can't see the strings, and can't write its findings back. Connecting the model to Ghidra directly fixes all three.

#### MCP: the USB port for AI tools
The **Model Context Protocol (MCP)** is an open standard that lets an AI application (the **client**, such as Claude Code, Claude Desktop or VS Code's Copilot chat) connect to **servers** that expose **tools**: small functions the model can call with structured arguments. Think of MCP as a USB port: any client can plug into any server that speaks the protocol.

**ReVa** (short for Reverse Engineering Assistant, by cyberkaida) is a free, open-source Ghidra extension that runs an MCP server *inside Ghidra*. Its tools let a model list functions and strings, decompile a function, follow cross-references, rename functions and variables, set types and comments, create structures, and (if you allow it) run PyGhidra scripts. ReVa's design choice is many small tools that return focused fragments plus hints about where to look next, which keeps the model's context small and nudges it to explore the way a human would.

```mermaid
flowchart TD
    U["You"] --> C["AI client (Claude Code, VS Code...)"]
    C <--> M["Language model"]
    C -- "MCP over HTTP (localhost:8080)" --> R["ReVa extension"]
    R --> G["Ghidra project: listing, decompiler, types"]
    G --> U2["You see renames and comments live in the CodeBrowser"]
```

#### Two modes
- **Assistant mode:** Ghidra's GUI is open with ReVa enabled; the client connects to ReVa's server on `localhost`. You and the model work on the same program at the same time, and every rename shows up in your CodeBrowser.
- **Headless mode:** ReVa starts Ghidra itself with no GUI (via PyGhidra), creating a temporary project. Good for automation and quick questions like "import this file and tell me what it does."

#### Related projects
- **GhidraMCP** (by LaurieWired): an earlier, simpler Ghidra MCP server with a plugin plus a small Python bridge; good if you want a minimal tool set.
- **IDA and Binary Ninja** have community MCP servers too, and Binary Ninja's vendor offers its own AI assistant. The concepts in this part carry over.

**Is "REA" the same thing?** If someone tells you to "use REA with Ghidra," they almost certainly mean ReVa, the Reverse Engineering Assistant; its Python package is literally named `reverse-engineering-assistant`.

> **Try It Yourself (5 mins):** Read the ReVa README on GitHub (`github.com/cyberkaida/reverse-engineering-assistant`) and note which Ghidra versions the current release supports. Then check your own Ghidra version under **Help → About Ghidra**. They must match.

---

### 30. Setting Up ReVa with an MCP-Capable Client

#### Why it matters
A wrong version or a missed checkbox is the usual reason "the AI can't see Ghidra." Ten careful minutes here saves an hour of confusion.

#### Install the extension (assistant mode)
1. Download the ReVa release zip built for **your exact Ghidra version** from the project's GitHub releases page (file names look like `ghidra_12.2_PUBLIC_<date>_reverse-engineering-assistant.zip`). ReVa's current releases support Ghidra 12.0 and later.
2. In Ghidra's **project window**: **File → Install Extensions**, click **+**, choose the zip, and restart Ghidra.
3. Still in the project window: **File → Configure**, click the plug icon ("Configure all plugins"), and tick **ReVa Application Plugin**.
4. Open a program in the CodeBrowser: **File → Configure**, plug icon, tick **ReVa Plugin**, then **File → Save Tool** so it's on by default.

ReVa now listens on `http://localhost:8080/mcp/message` (change the port in the project window's tool options if 8080 is taken).

#### Connect a client
With **Claude Code** (ReVa's recommended client), register the server once:
```bash
claude mcp add --scope user --transport http ReVa http://localhost:8080/mcp/message
claude            # start a session with Ghidra open; type /mcp to confirm ReVa is connected
```
**VS Code** and other clients accept the same URL as an HTTP MCP server in their MCP settings. Check your client's documentation for where that configuration lives.

ReVa's repository also offers a Claude Code plugin with skills for triage, deep analysis and CTF work: `claude plugin marketplace add cyberkaida/reverse-engineering-assistant`.

#### Headless mode
```bash
export GHIDRA_INSTALL_DIR=~/tools/ghidra_12.2_PUBLIC    # must always be set for headless ReVa
uv tool install reverse-engineering-assistant           # or: pipx install reverse-engineering-assistant
claude mcp add --scope user ReVa-headless -- mcp-reva
```
Projects in headless mode are created under `.reva/projects/` in the current directory and cleaned up afterward.

> [!WARNING]
> **ReVa can run code.** Its scripting tools execute PyGhidra code inside your Ghidra. Keep it listening on `localhost` only (the default). If you ever expose it on a network, turn on its API-key authentication or disable the scripting tools in its settings. And think carefully before letting an AI client auto-approve tool calls while you analyze malware (next section).

> **Try It Yourself (10 mins):** Install ReVa, open your `/bin/ls` program in the CodeBrowser, connect your client, and ask: *"List the ten most interesting strings in the open program and which functions use them."* Click a function it names to check the answer yourself.

---

### 31. Working With an AI Reversing Partner: Workflows, Limits and Data Handling

#### Why it matters
An AI assistant can make you much faster or quietly lead you to wrong conclusions. The difference is how you work with it: specific asks, small steps, and verification of every claim that matters.

#### How a request flows
```mermaid
sequenceDiagram
    participant Y as You
    participant C as AI client
    participant R as ReVa (in Ghidra)
    Y->>C: "Summarize FUN_001011d6 and rename it"
    C->>R: decompile function at 0x001011d6
    R-->>C: pseudocode, callers, referenced strings
    C->>R: get cross-references and callee details
    R-->>C: results
    C->>R: rename function to check_license, add comment
    R-->>C: done
    C-->>Y: summary plus what it changed
```

#### Workflows that work
- **Triage first:** *"Give me an overview of this program: what it imports, its interesting strings, and the five functions you'd look at first, with reasons."*
- **Annotate a neighborhood:** *"Start from main. Rename variables and functions as you go when you're confident, prefix names with `maybe_` when you're not, and add a plate comment to each function you rename."*
- **Summarize a call graph:** *"Describe what happens from the network receive call down to where the data is parsed, as a numbered list of functions with one line each."*
- **Hypothesis testing:** *"I think FUN_00104a20 is a CRC-32. What evidence for and against do you see in the constants and loop structure?"* Asking for evidence, not a verdict, gets better answers.
- **Types:** *"The first parameter of these three functions looks like the same struct. Propose a structure definition from the offsets used, and apply it."*
- **Write the boring code:** *"Write a PyGhidra script that decrypts every string passed to FUN_00101400"* or *"write a Python keygen from this check."* Then run and test it yourself.

#### Limits to keep in mind
- **Models guess fluently.** A plausible name is not a proven name. Models can misread signedness, swap argument order, or "recognize" a famous algorithm from one constant.
- **They see what the decompiler shows.** If Ghidra's types or signatures are wrong, the model inherits the error. Fixing types (Sections 18–19) helps humans and models alike.
- **Context is finite.** On a large binary, the model sees fragments. Scope requests to a function or subsystem.
- **Packed and obfuscated code** defeats models just as it defeats decompilers. Unpack first.
- **Prompt injection is real in RE.** Strings inside a hostile binary are data written by the attacker, and a sample could contain text such as instructions aimed at an AI. Treat tool output as untrusted data, don't let an assistant auto-run scripts or executables on malware, and review what it proposes to execute.

#### Verify the claims that matter
1. **Check the listing.** Click the address the model cites and read the instructions yourself.
2. **Confirm dynamically.** If the model says "this compares the serial against the hash," set a breakpoint and look (Section 35).
3. **Test generated code.** A keygen or decryptor that works on real input is evidence; one that "looks right" isn't.
4. **Keep a findings log** that separates *observed* (you saw it) from *inferred* (you or the model concluded it).

#### Data-handling concerns
When you use a cloud-hosted model, decompiled code, strings and your notes leave your machine. For your own crackmes, no problem. For a client's proprietary firmware, an employer's unreleased product, or malware from an incident that may contain customer data, check your contract and your organization's AI policy first. Options include approved enterprise AI services with data-retention terms your organization has reviewed, or a **local model** (served by a tool like Ollama) through an MCP-capable client, accepting that local models are usually weaker. *(The Pro Enough Guide to Building LLMs explains what's happening inside the model; the Linux guide covers running Ollama.)*

> [!TIP]
> **Let the AI do the typing, not the believing.** Renaming fifty obvious helper functions, drafting structs, writing scripts and summarizing are great uses. Deciding "this binary is safe" or "this bug is exploitable" stays your job.

> **Try It Yourself (15 mins):** On `/bin/ls`, ask your assistant to pick one function, explain it and rename it. Then verify: read the decompiler output yourself and write down one thing it got right and one thing it glossed over or got wrong. Undo with `Ctrl+Z` if needed.

---

## Part 6: The Crackme Project, End to End (and When Things Break)

Time to put everything together on one realistic job. You'll play both sides: first the developer who writes a small license-checking program, then the reverser who gets only the stripped binary and has to answer: *how does it decide a license is valid, and can I generate valid keys?* Because you wrote it, everything here is legal, and you have an answer key.

The plan:

| Section | Step | Main tools |
| :--- | :--- | :--- |
| 32 | Write and build the crackme | `gcc`, `strip` |
| 33 | Triage it and find `main` | `file`, `strings`, Ghidra |
| 34 | Recover the check, retype the struct, script it, write a keygen | Ghidra, PyGhidra, Python |
| 35 | Confirm it in a debugger | `gdb` + pwndbg |
| 36 | Do it again with ReVa | ReVa + AI client |

*(Outputs and addresses below are examples from one build; yours will differ slightly with compiler version.)*

### 32. Build Your Own Crackme

#### The source
Save this as `~/re-lab/crackme/keycheck.c`. Don't study it too hard: the point of the next sections is to recover it from the binary.

```c
/* keycheck.c - a tiny "license key" crackme for practicing reverse engineering.
 * Usage:  ./keycheck <name> <serial-hex> <tier 0-2>
 */
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <stdint.h>

struct license {
    char     user[16];   /* offset 0x00 */
    uint32_t serial;     /* offset 0x10 */
    uint8_t  tier;       /* offset 0x14 */
};

static const char *TIER_NAMES[] = { "Basic", "Plus", "Pro Enough" };

static uint32_t hash_name(const char *s)
{
    uint32_t h = 0x1337;
    while (*s) {
        h = (h * 31) ^ (uint8_t)*s;
        s++;
    }
    return h;
}

static int check_license(const struct license *lic)
{
    if (strlen(lic->user) < 3)
        return 0;
    if (lic->tier > 2)
        return 0;
    uint32_t expected = (hash_name(lic->user) ^ 0xC0FFEE) + lic->tier;
    return lic->serial == expected;
}

int main(int argc, char **argv)
{
    struct license lic;

    if (argc != 4) {
        puts("usage: keycheck <name> <serial-hex> <tier 0-2>");
        return 1;
    }
    memset(&lic, 0, sizeof lic);
    strncpy(lic.user, argv[1], sizeof lic.user - 1);
    lic.serial = (uint32_t)strtoul(argv[2], NULL, 16);
    lic.tier   = (uint8_t)atoi(argv[3]);

    if (check_license(&lic)) {
        printf("Welcome, %s! %s tier unlocked.\n", lic.user, TIER_NAMES[lic.tier]);
        return 0;
    }
    puts("Nope. That license is not valid.");
    return 2;
}
```

#### Build two copies
```bash
cd ~/re-lab/crackme
gcc -Wall -O0 -g -o keycheck.debug keycheck.c     # answer key: symbols and DWARF
strip -o keycheck keycheck.debug                  # the "release" you'll reverse
./keycheck alex 1234 0
file keycheck keycheck.debug
```
```text
Nope. That license is not valid.
keycheck:       ELF 64-bit LSB pie executable, x86-64, ..., dynamically linked, ..., stripped
keycheck.debug: ELF 64-bit LSB pie executable, x86-64, ..., with debug_info, not stripped
```

We use `-O0` so the structure stays visible for a first pass; Section 38 suggests rebuilding at `-O2` as a follow-up challenge. From here on, pretend you never saw the source.

---

### 33. Triage and Finding `main`

#### Triage
```bash
sha256sum keycheck > notes.md
strings -n 6 keycheck
nm -D keycheck
```
```text
usage: keycheck <name> <serial-hex> <tier 0-2>
Welcome, %s! %s tier unlocked.
Nope. That license is not valid.
Basic
Plus
Pro Enough
...
                 U atoi@GLIBC_2.2.5
                 U memset@GLIBC_2.2.5
                 U printf@GLIBC_2.2.5
                 U puts@GLIBC_2.2.5
                 U strlen@GLIBC_2.2.5
                 U strncpy@GLIBC_2.2.5
                 U strtoul@GLIBC_2.34
```
Already a story: three arguments, a hex serial (`strtoul`, probably base 16), a numeric tier (`atoi`), three tier names, and no `strcmp`. So the serial is probably *computed* and compared as a number, not as a string. Write that hypothesis in `notes.md`.

#### Finding `main` in a stripped binary
Import `keycheck` into Ghidra and analyze with defaults. The Symbol Tree has no `main`, but it has `entry`. The startup chain looks like this:

```mermaid
flowchart TD
    K["Kernel starts process"] --> E["entry (_start)"]
    E --> L["__libc_start_main(main, argc, argv, ...)"]
    L --> M["FUN_00101276 = main"]
    M --> X["exit(return value)"]
```

Open `entry` in the Decompiler. You'll see something like:

```c
void entry(undefined8 param_1,undefined8 param_2,undefined8 param_3)
{
  undefined8 unaff_retaddr;
  undefined1 auStack_8 [8];

  __libc_start_main(FUN_00101276,unaff_retaddr,&stack0x00000008,0,0,param_3,auStack_8);
  do {
                    /* WARNING: Do nothing block with infinite loop */
  } while( true );
}
```

The first argument to `__libc_start_main` is `main`. Double-click it, press `L`, and rename it `main`. Then fix its signature (**Edit Function Signature**) to `int main(int argc, char **argv)`. The string-first route works too: **Defined Strings** → `usage: keycheck` → show references → you land in the same function.

> **Try It Yourself (5 mins):** Find `main` both ways (from `entry` and from the usage string) and confirm they're the same address.

---

### 34. Recovering the Check, Retyping the Struct and Scripting It

#### Read `main`
After the signature fix, `main` decompiles to roughly this (names like `local_28` depend on stack offsets):

```c
int main(int argc,char **argv)
{
  int iVar1;
  ulong uVar2;
  char local_28 [16];
  uint local_18;
  undefined1 local_14;

  if (argc != 4) {
    puts("usage: keycheck <name> <serial-hex> <tier 0-2>");
    return 1;
  }
  memset(local_28,0,0x18);
  strncpy(local_28,argv[1],0xf);
  uVar2 = strtoul(argv[2],(char **)0x0,0x10);
  local_18 = (uint)uVar2;
  iVar1 = atoi(argv[3]);
  local_14 = (undefined1)iVar1;
  iVar1 = FUN_001011d6(local_28);
  if (iVar1 == 0) {
    puts("Nope. That license is not valid.");
    return 2;
  }
  printf("Welcome, %s! %s tier unlocked.\n",local_28,(&PTR_s_Basic_00103d80)[(byte)local_14]);
  return 0;
}
```

Clues: a 0x18-byte block is zeroed; the name goes into the first 16 bytes (max 15 chars), the serial into a `uint` right after, the tier into a byte after that; and only the **address of the first field** goes to `FUN_001011d6`. Three locals laid out back to back and passed as one pointer: that's a struct.

#### Create the struct and apply it
In the Data Type Manager, create `license` (Section 19):

| Offset | Type | Name |
| :--- | :--- | :--- |
| `0x00` | `char[16]` | `user` |
| `0x10` | `uint` | `serial` |
| `0x14` | `byte` | `tier` |

In `main`, retype `local_28` (`Ctrl+L`) as `license`. The separate locals collapse into `lic.user`, `lic.serial`, `lic.tier`. Rename `FUN_001011d6` to `check_license` and set its signature to `int check_license(license *lic)`.

#### Read the check
Now `check_license` reads almost like source:

```c
int check_license(license *lic)
{
  size_t len;
  uint h;

  len = strlen(lic->user);
  if (len < 3) return 0;
  if (lic->tier > 2) return 0;
  h = FUN_00101189(lic->user);
  return lic->serial == (h ^ 0xc0ffee) + (uint)lic->tier;
}
```

`FUN_00101189` is the loop you met in Section 8: start at `0x1337`, multiply by 31, XOR in each byte. Rename it `hash_name` with signature `uint hash_name(char *s)`. The full rule:

> **serial = (hash_name(name) XOR 0xC0FFEE) + tier**, where the name is at least 3 characters and tier is 0–2.

Compare with `keycheck.debug` in a second Ghidra window: the names you chose should line up with the real ones.

#### Script it
Suppose a new build moves everything around. A script can find the check by its distinctive constant and re-apply your names. Save as `~/ghidra_scripts/name_keycheck.py`:

```python
# name_keycheck.py - find the function using 0xC0FFEE and label the crackme's functions.
# @category ProEnough
from ghidra.program.model.scalar import Scalar
from ghidra.program.model.symbol import SourceType

MAGIC = 0xC0FFEE
listing = currentProgram.getListing()

for ins in listing.getInstructions(True):
    hit = any(isinstance(obj, Scalar) and obj.getUnsignedValue() == MAGIC
              for i in range(ins.getNumOperands()) for obj in ins.getOpObjects(i))
    if not hit:
        continue
    check = getFunctionContaining(ins.getAddress())
    if check is None:
        continue
    check.setName("check_license", SourceType.USER_DEFINED)
    check.setComment("serial == (hash_name(user) ^ 0xC0FFEE) + tier")
    print("check_license at %s (constant used at %s)" % (check.getEntryPoint(), ins.getAddress()))
    # getCalledFunctions returns an unordered Set; hash_name is the only local (non-import) callee.
    for callee in check.getCalledFunctions(monitor):
        if not callee.isThunk() and not callee.isExternal():  # skip library imports like strlen
            callee.setName("hash_name", SourceType.USER_DEFINED)
            print("hash_name at %s" % callee.getEntryPoint())
    break
```
Run it from the Script Manager (launched via `pyghidraRun`), or headless across many builds with `pyghidraRun -H ... -postScript name_keycheck.py` (Section 23).

#### Write the keygen
```python
#!/usr/bin/env python3
"""keygen.py - recreate keycheck's check_license() math."""
import sys

def hash_name(name: bytes) -> int:
    h = 0x1337
    for b in name:
        h = ((h * 31) ^ b) & 0xFFFFFFFF      # & keeps it a 32-bit unsigned value, like uint32_t
    return h

name = sys.argv[1].encode()[:15]              # the program keeps at most 15 characters
tier = (int(sys.argv[2]) if len(sys.argv) > 2 else 0) & 0xFF  # mirrors (uint8_t) cast
print(f"{((hash_name(name) ^ 0xC0FFEE) + tier) & 0xFFFFFFFF:x}")
```
```bash
python3 keygen.py alex 2           # e14dc43
./keycheck alex e14dc43 2
```
```text
Welcome, alex! Pro Enough tier unlocked.
```

> **Try It Yourself (15 mins):** Do the whole section yourself, then answer: what happens with a 20-character name? With tier `258`? (Hint: look at `strncpy`'s length and the cast to a byte.) Check your answers with the keygen.

---

### 35. Confirming It Dynamically in `gdb`

#### Why bother, if the keygen works?
Because on a real target you won't have a keygen until your understanding is right, and the debugger is how you check intermediate steps: "is *this* the expected value?" Let's watch `check_license` compute it.

In Ghidra's Listing for `check_license`, find the `CMP` that compares the serial with the computed value near the end (say it's at `0x0010124e`). With gdb's default no-ASLR base, that's `0x555555554000 + 0x124e` (Section 24).

```bash
pwndbg ./keycheck          # or: gdb -q ./keycheck
```
```text
pwndbg> breakrva 0x124e
pwndbg> run alex 1234 0
...
 RAX  0x1234
 RDX  0xe14dc41
...
 ► 0x55555555524e    cmp    eax, edx
```
`0x1234` is the hex serial you typed (parsed in base 16 by `strtoul`); the other register holds `0xe14dc41`, the expected serial for "alex," tier 0, exactly what the keygen prints for `python3 keygen.py alex 0`. (Which register holds which depends on your compiler; pwndbg's context shows both.) Two more checks worth doing:

```text
pwndbg> x/s $rdi            # at a breakpoint on check_license's first instruction: the user name
pwndbg> x/6xw $rdi          # the whole struct: name bytes, then serial, then tier
pwndbg> finish              # run to the end of check_license; $rax is 0 or 1
```

Static analysis said what the code computes; the debugger showed it computing that on real input. Hypothesis confirmed. Note it in `notes.md` as *observed*.

> **Try It Yourself (10 mins):** Break at `check_license`'s entry, run with your own name, dump the struct with `x/6xw $rdi`, and identify the serial and tier fields in the output. Then `set *(int*)($rdi+0x10) = <expected>` before continuing and watch the program accept the license: you just patched memory at run time.

---

### 36. The Same Crackme, With ReVa Assisting

#### Set up
Import a **fresh** copy of the stripped `keycheck` into a new Ghidra project (so your earlier names don't give the answer away), analyze it, and connect your AI client to ReVa (Section 30).

#### A good session, step by step
1. **Triage:** *"Triage the open program keycheck: imports, strings, entry point, and where main is."* Expect it to find `__libc_start_main`'s first argument and the usage string. Check by clicking the address it gives.
2. **Annotate:** *"Rename main and the functions it calls based on what they do. Use maybe_ prefixes when unsure. Add a plate comment to each."* Watch the names appear in your Symbol Tree.
3. **Types:** *"main passes one pointer to the check function, and the data behind it holds a name, a serial and a tier. Create a struct for it with offsets, and apply it to main's local and to the check function's parameter."* Open the struct in the Data Type Manager and compare it with your table from Section 34.
4. **Explain:** *"Explain exactly how the serial is validated, as a formula."*
5. **Build:** *"Write a Python keygen for this check."*
6. **Verify:** run the generated keygen against `./keycheck` with three names and all three tiers, and confirm one value in `gdb` as in Section 35.

#### What to watch for
- Did it get the **8-bit tier** right, or treat it as an `int`? (Retyping matters; the `tier > 2` check and the byte cast change behavior for inputs like `258`.)
- Did it notice names longer than **15 characters** get truncated? Many first answers miss this; ask *"what happens with a 20-character name?"* and check its reasoning against the `strncpy` call.
- Did it explain `0x1337` and `31` as constants of the hash rather than "magic numbers it can't explain"?
- Did its keygen keep the result to **32 bits**? A Python keygen without `& 0xFFFFFFFF` produces wrong serials for longer names.

In a typical run the assistant gets to the formula in a few minutes and handles the renaming in seconds. You saved the tedious part and spent your attention on the edge cases, which is the right division of labor.

> **Try It Yourself (20 mins):** Run the session above and keep score: for each step, note whether you had to correct the assistant. Then compare the time it took with your manual pass in Sections 33–34.

---

### 37. Where to Practice Next

#### Why it matters
Reversing is learned by doing, in many small reps. These platforms give you legal targets, graded difficulty and communities that publish write-ups after you've tried.

| Resource | What it is | Start with |
| :--- | :--- | :--- |
| **crackmes.one** | Community-uploaded crackmes rated by difficulty, with solutions | Difficulty 1.0–2.0, Linux or Windows, C/C++ |
| **picoCTF** (`picoctf.org`) | Carnegie Mellon's free, beginner-friendly CTF practice gym | The "Reverse Engineering" category in the picoGym |
| **pwn.college** | Arizona State's free dojo-based course on binary analysis and exploitation, with browser-based workspaces | "Program Interaction" then the reversing modules |
| **OpenSecurityTraining2** (`ost2.fyi`) | Free, in-depth courses on x86-64 assembly, debuggers, reversing and firmware | "Architecture 1001: x86-64 Assembly", then its reverse-engineering courses |
| **Malware Unicorn workshops** (`malwareunicorn.org`) | Amanda Rousseau's free RE101 and RE102 workshops | RE101, with its prepared VM approach |
| **Flare-On** | Mandiant's annual reversing challenge (past years' challenges and solutions stay online) | An early challenge from a past year |

A path that works: two weeks of picoCTF reversing problems, then OST2's x86-64 course alongside crackmes.one, then a Flare-On challenge or two. Write up each solve in a few paragraphs; explaining it is where it sticks.

> **Try It Yourself (30 mins):** Make an account on picoCTF, solve one reversing challenge, and write a five-line write-up in your notes: question, tools, key insight, answer, what you'd do faster next time.

---

### 38. Real-World Curveballs: Optimized, Static and Non-C Binaries

#### Why it matters
Your crackme was the friendly case: `-O0`, dynamic, plain C. Real targets are usually optimized, sometimes statically linked, and increasingly written in Go, Rust or C++. Knowing what changes keeps you from thinking Ghidra is "broken."

- **Optimized builds:** rebuild the crackme with `gcc -O2 -s`. `check_license` and `hash_name` get inlined into `main`, the multiply becomes a shift-and-subtract (Section 6), and branches become `setcc`/`cmov`. Same answer, less structure: lean on the constant `0xc0ffee` and the imports to find your way.
- **Statically linked and stripped:** thousands of unnamed library functions. Let **Function ID** (on by default) name what it recognizes, and look for libc fingerprints (a function called with a format string is probably `printf`). Identifying the library version and comparing against a build of it with symbols, via Version Tracking or BSim (Section 23), names hundreds of functions at once.
- **Go:** big static binaries with their own calling convention and string format (pointer plus length, not null-terminated). Recent Ghidra versions recognize Go runtime metadata and recover function names; check that the Golang analyzers ran.
- **Rust:** heavily inlined, long mangled names (demangled automatically), and panics with source file paths in `strings` that are great landmarks.
- **C++:** classes, vtables (Section 12) and RTTI (run-time type information) that often reveal class names even when stripped.
- **Firmware:** often a raw binary with no header. You'll pick the processor and base address yourself (Section 39).

> **Try It Yourself (20 mins):** Build `gcc -O2 -s -o keycheck.o2 keycheck.c`, import it, and find the check again using only the constant (**Search → For Scalars**, `0xc0ffee`). Note how the decompiled `main` differs from the `-O0` version.

---

### 39. "Something Broke, Now What?" The Reversing Troubleshooting Playbook

When Ghidra's output makes no sense, the tool is usually fine and one of its inputs is wrong: the format, the architecture, the base address, a type or a signature. Walk through this loop.

```mermaid
flowchart TD
    A["Output looks wrong"] --> B{"Few functions, few strings, high entropy?"}
    B -- "Yes" --> P["Packed: identify with DIE, unpack in the lab, re-import"]
    B -- "No" --> C{"Instructions look random or invalid?"}
    C -- "Yes" --> D["Wrong architecture, endianness or base: re-import with the right language"]
    C -- "No" --> E{"Decompiler output garbled?"}
    E -- "Yes" --> F["Fix signatures, types, non-returning calls; re-run analysis"]
    E -- "No" --> G["Missing names: imports, FID, debug symbols, type archives"]
```

| Symptom | Likely cause | Fix |
| :--- | :--- | :--- |
| Very few functions, decompiler shows a loop writing memory then jumping into it | Packed or encrypted | DIE for identification; `upx -d` if plain UPX; otherwise unpack dynamically in the malware lab and import the dump (Section 27) |
| Disassembly is nonsense, lots of `??` and invalid instructions | Wrong processor, endianness or 32/64-bit mode | Re-import with **Language** set correctly; check `file` output or firmware datasheets |
| References point to empty space; strings aren't linked to code | Wrong **base address** for a raw image | **Window → Memory Map → Set Image Base**; look for absolute pointers in the data to infer the real base |
| Code after a call is undefined or shown as data | A call to a non-returning function (`exit`, `abort`) wasn't marked, or analysis stopped early | Mark the function **No Return** in its signature; select the bytes and press `D`, then `F` |
| "Could not recover jumptable" warning | Switch table pattern not recognized | Re-run analysis after fixing types around the index; some bundled scripts help define tables manually |
| Too many or too few parameters in decompiler output | Wrong calling convention or signature | **Edit Function Signature**; set the convention; turn on **Decompiler Parameter ID** and re-analyze |
| `*(int *)(param_1 + 0x10)` everywhere | Unknown struct | Create and apply the struct (Section 19) |
| `CONCAT31(...)`, `SUB84(...)`, `extraout_` variables | Register pieces with uncertain types, often a wrong return type upstream | Fix the callee's return type and parameter sizes |
| No names at all, even for libc | Statically linked and stripped | Function ID, type archives, BSim/Version Tracking against a symbolized library build (Section 38) |
| Debugger addresses don't match Ghidra | PIE/ASLR rebasing | Use the offset formula or **Set Image Base** (Section 24) |
| Program behaves differently in the debugger or VM | Anti-debug or anti-VM checks | Find the check (Section 27) and step past it in the lab |

Three habits make this list rarely needed: **read the import summary** after every import, **check `file` before you load**, and **fix types early** instead of reading around bad ones.

> [!TIP]
> **When stuck, change the view.** Switch from the Decompiler to the Listing, from static to dynamic, from this function to its callers. Most "impossible" problems in RE are a single wrong assumption that a different view exposes.

---

## Appendix A: The "Pro Enough" Reverse Engineering Cheat Sheet

Grouped by job. Section numbers point to the full story.

### Triage (Sections 13–14)
| Task | Command | Notes |
| :--- | :--- | :--- |
| What is it? | `file bin` | Format, architecture, PIE, stripped |
| Fingerprint | `sha256sum bin` | Search the hash; don't upload sensitive files |
| Text inside | `strings -n 8 bin` / `strings -e l bin` | ASCII / UTF-16LE |
| Packer, compiler, entropy | `diec bin` / `diec -e bin` | Detect It Easy |
| Mitigations | `pwn checksec bin` | PIE, canary, NX, RELRO |
| ELF header, sections | `readelf -h bin`, `readelf -S -W bin` | |
| Needed libraries | `readelf -d bin \| grep NEEDED` | Never `ldd` untrusted files |
| Imports | `nm -D bin` | Survive stripping |
| Disassemble a function | `objdump -d -M intel --disassemble=main bin` | Intel syntax |
| Mach-O libraries / disasm | `otool -L bin` / `otool -tV bin` | macOS |
| Demangle C++ | `c++filt _Z5totalPK5Shape` | |

### Build Practice Binaries (Sections 5–6)
| Task | Command |
| :--- | :--- |
| Unoptimized with debug info | `gcc -O0 -g -o prog prog.c` |
| Optimized and stripped | `gcc -O2 -s -o prog prog.c` |
| Strip a copy | `strip -o prog.stripped prog` |
| Assembly listing | `gcc -S -masm=intel prog.c` |
| Static link | `gcc -static -o prog prog.c` |

### Ghidra Keys and Menus (Sections 15–21)
| Task | Key / Menu |
| :--- | :--- |
| Go to address or symbol | `G` |
| Back / forward | `Alt+Left` / `Alt+Right` |
| Rename | `L` |
| Retype variable (Decompiler) | `Ctrl+L` |
| Edit function signature | Right-click function name → Edit Function Signature |
| Show references to | `Ctrl+Shift+F` |
| Comment | `;` (plate/pre/post via right-click) |
| Bookmark | `Ctrl+D`; Window → Bookmarks |
| Set data type (Listing) | `T` |
| Disassemble / create function / clear | `D` / `F` / `C` |
| Equate (name a constant) | `E` |
| Highlight uses | Middle-click |
| Search memory | `S` or Search → Memory |
| Constants, strings, patterns | Search → For Scalars / For Strings / For Instruction Patterns |
| Patch | Right-click → Patch Instruction; export with File → Export Program → Original File |
| Re-run analysis | Analysis → Auto Analyze |
| Change image base | Window → Memory Map → house icon |

### Ghidra Automation (Sections 22–23)
| Task | Command |
| :--- | :--- |
| Launch with Python 3 | `support/pyghidraRun` |
| Headless batch, Java script | `support/analyzeHeadless /tmp/p proj -import bin -postScript S.java -scriptPath ~/ghidra_scripts` |
| Headless, Python script | `support/pyghidraRun -H /tmp/p proj -import bin -postScript s.py` |
| Run on existing project | add `-process` (with `-noanalysis` to skip analysis) |

### Debugging and Tracing (Sections 24–25)
| Task | `gdb` / pwndbg | `lldb` |
| :--- | :--- | :--- |
| Run with args | `run a b c` | `run a b c` |
| First instruction | `starti` | `process launch --stop-at-entry` |
| Break at address | `break *0x5555...` / `breakrva 0x1234` | `br s -a 0x...` |
| Step in / over | `si` / `ni` | `si` / `ni` |
| Return from function | `finish` | `finish` |
| Registers | `i r` | `register read` |
| Memory | `x/16xb $rsp`, `x/s $rdi` | `x/16xb $sp`, `x/s $x0` |
| Memory map | `vmmap` | `image list` |
| Syscalls | `strace -f -e trace=file,network ./bin` | (macOS: `eslogger`, Xcode Instruments, or `frida-trace`) |
| Library calls | `ltrace ./bin` | |
| Hook functions | `frida-trace -i "strlen" -f ./bin` | same |

### Address Math
| Task | Formula |
| :--- | :--- |
| Ghidra (Linux PIE) → gdb | `runtime_base + (ghidra − 0x100000)` (`runtime_base` is typically `0x555555554000` on x86-64; check `vmmap`) |
| PE RVA → virtual address | `ImageBase + RVA` |

### AI-Assisted (Sections 29–31)
| Task | Command / prompt |
| :--- | :--- |
| Connect Claude Code to ReVa in Ghidra | `claude mcp add --scope user --transport http ReVa http://localhost:8080/mcp/message` |
| Headless ReVa | `export GHIDRA_INSTALL_DIR=...; uv tool install reverse-engineering-assistant; claude mcp add --scope user ReVa-headless -- mcp-reva` |
| Triage prompt | "Overview: imports, strings, five functions to look at first, with reasons." |
| Annotation prompt | "Rename as you go; prefix uncertain names with maybe_; add plate comments." |
| Verification habit | Click every cited address; confirm in a debugger; test generated code |

---

## Appendix B: The "Pro Enough" Glossary

Every term, acronym and tool mentioned in this guide, in plain English.

### A
- **AAPCS64 (Procedure Call Standard for the Arm 64-bit Architecture):** ARM64's calling convention: arguments in `x0`–`x7`, return in `x0`.
- **AArch64 / ARM64:** The 64-bit ARM instruction set used in phones, Apple Silicon Macs and many servers (Section 10).
- **ABI (Application Binary Interface):** The low-level rules compiled code follows: calling conventions, data layout, system call interface.
- **AES (Advanced Encryption Standard):** The most widely used symmetric cipher; its S-box constants are easy to spot.
- **Analyzer (Ghidra):** One automated analysis pass, such as string finding or demangling, run during auto-analysis.
- **Anti-debugging:** Code that detects or hinders a debugger, such as `IsDebuggerPresent` or `ptrace` checks.
- **API hashing:** Resolving library functions by comparing hashes of their names instead of importing them, to hide imports.
- **ASLR (Address Space Layout Randomization):** Loading code and data at random addresses each run to make exploitation harder.
- **Assembler:** The tool that turns assembly text into machine code in an object file.
- **Assembly language:** Human-readable text form of machine instructions, like `mov eax, 1`.
- **AT&T syntax:** Assembly notation with source before destination and `%` on registers; default in GNU tools.
- **Auto Create Structure:** Ghidra decompiler action that drafts a struct from how a pointer is used.

### B
- **Base address / image base:** The address at which a binary is (or is assumed to be) loaded in memory.
- **Basic block:** A straight-line run of instructions with one entry and one exit; boxes in a function graph.
- **Binary:** A compiled program or library file containing machine code and data.
- **Binary Ninja:** A commercial (with free edition) reversing platform known for its API and intermediate languages.
- **BinDiff:** A binary diffing tool for comparing two versions of a program.
- **binutils:** The GNU toolkit including `objdump`, `readelf`, `nm`, `strings` and `strip`.
- **Bookmark (Ghidra):** A saved, annotated location you can return to from the Bookmarks window.
- **BSim (Behavioral Similarity):** Ghidra feature that finds structurally similar functions across binaries using a database.
- **`.bss`:** The ELF section for zero-initialized global variables; takes no space on disk.
- **Bug bounty:** A program in which a vendor pays researchers for responsibly reported vulnerabilities.

### C
- **Calling convention:** The contract for how functions receive arguments, return values and preserve registers (Section 9).
- **capa:** Mandiant tool that detects capabilities in executables by matching code patterns.
- **CERT/CC (CERT Coordination Center):** A coordinator that helps researchers and vendors handle vulnerability disclosure.
- **CET (Control-flow Enforcement Technology):** Intel hardware protection; the reason for `endbr64` at function starts.
- **CFAA (Computer Fraud and Abuse Act):** The main U.S. computer misuse law.
- **`c++filt`:** Command that demangles C++ symbol names.
- **CISC (Complex Instruction Set Computer):** Architecture style with variable-length, feature-rich instructions, like x86-64.
- **Claude Code:** Anthropic's command-line AI coding assistant; an MCP client that ReVa recommends.
- **Clean room:** A design method where one team documents behavior and a separate team, isolated from the original code, reimplements it.
- **CodeBrowser:** Ghidra's main analysis window with listing, decompiler and other panels.
- **Compiler Explorer (godbolt.org):** Website showing the assembly that many compilers produce for your code.
- **Compiler idiom:** A recognizable instruction pattern a compiler uses for a common operation, like `xor eax, eax` for zero.
- **Compiler:** Translates source code into assembly or machine code.
- **Control-flow flattening:** Obfuscation that rewrites a function into a state-machine loop around a big `switch`.
- **Copyright Office (U.S.):** The agency that runs the three-yearly DMCA exemption rulemaking.
- **Crackme:** A small program built to be reversed for practice, typically checking a password or key.
- **CRC-32 (Cyclic Redundancy Check):** A common checksum algorithm with recognizable constants.
- **Cross-reference (XREF):** A record that one location in a program refers to another.
- **CTF (Capture the Flag):** A security competition with puzzles in categories like reversing and exploitation.
- **Cutter:** The open-source GUI for rizin.
- **CVE (Common Vulnerabilities and Exposures):** Public identifiers for disclosed security vulnerabilities.

### D
- **Data type archive (`.gdt`):** A file of reusable Ghidra types, such as libc or Windows API definitions.
- **Data Type Manager:** Ghidra window listing built-in, program and archive data types.
- **Debugger:** A tool that runs a program under control so you can pause, step and inspect it.
- **Decompiler:** A tool that reconstructs C-like source from machine code; its output is an informed guess.
- **Demangling:** Converting compiler-encoded symbol names (C++, Rust) back into readable form.
- **Detect It Easy (DIE, `diec`):** Free tool that identifies compilers, packers and file types and shows entropy.
- **Diaphora:** An open-source binary diffing plugin, commonly used for patch diffing.
- **Disassembler:** A tool that turns machine code bytes into assembly instructions.
- **DMCA (Digital Millennium Copyright Act):** 1998 U.S. law; Section 1201 restricts circumventing technical protection measures.
- **DWARF:** The standard debug information format on Linux and macOS.
- **dyld:** The macOS dynamic loader.
- **Dynamic analysis:** Studying a program by running it.
- **Dynamic linking:** Resolving library code at load or run time rather than copying it into the executable.

### E
- **Eclipse Temurin:** A free, widely used OpenJDK build from the Adoptium project.
- **ELF (Executable and Linkable Format):** The binary format on Linux, Android and most Unix-like systems.
- **Emulator:** Software that executes instructions for one CPU without the real hardware; Ghidra includes one.
- **Endianness:** Byte order of multi-byte values; little-endian stores the least significant byte first.
- **Entropy:** A measure of randomness; values near 8 bits per byte suggest compressed or encrypted data.
- **Entry point:** The address where execution of a binary begins.
- **Epilogue:** Instructions at the end of a function that restore the stack frame and return.
- **Equate (Ghidra):** A name assigned to a constant in the listing.
- **EULA (End User License Agreement):** The license you accept to use software; may restrict reverse engineering.
- **EU Software Directive:** European law that, among other things, permits limited decompilation for interoperability.
- **Exports:** Functions or data a binary makes available to others, typical of libraries.

### F
- **Fair use:** A U.S. copyright doctrine allowing some unlicensed uses; courts have applied it to reversing for interoperability (for example *Sega v. Accolade*).
- **FakeNet-NG:** Windows tool that simulates network services for malware analysis.
- **FindCrypt:** Plugin family that finds cryptographic constants in binaries.
- **Flags (`rflags`):** CPU status bits like ZF, SF, CF and OF set by comparisons and arithmetic.
- **Flare-On:** Mandiant's annual reverse engineering challenge.
- **FLARE-VM:** Mandiant's script that turns a Windows VM into a reversing and malware analysis workstation.
- **FLIRT (Fast Library Identification and Recognition Technology):** IDA's signatures for naming library functions.
- **FLOSS (FLARE Obfuscated String Solver):** Tool that recovers obfuscated and runtime-built strings.
- **Frame pointer:** A register (`rbp`, `x29`) pointing at the current stack frame.
- **Frida:** Dynamic instrumentation toolkit that injects JavaScript into processes to hook functions.
- **Function graph:** A flowchart view of one function's basic blocks.
- **Function ID (FID):** Ghidra analyzer that names known library functions by hashing their code.

### G
- **gdb (GNU Debugger):** The standard command-line debugger on Linux.
- **GEF (GDB Enhanced Features):** A gdb plugin that adds context views and reversing commands.
- **Ghidra:** The NSA's free, open-source software reverse engineering suite, released publicly in 2019.
- **GhidraMCP:** A community MCP server (by LaurieWired) that exposes Ghidra to AI clients.
- **Go:** A compiled language whose binaries are large, static and carry runtime metadata.
- **GOT (Global Offset Table):** A table of addresses filled in by the dynamic loader for imported functions and data.

### H
- **Hash (file):** A fixed-size fingerprint of a file's contents, such as SHA-256.
- **Headless analyzer:** Ghidra's command-line mode (`analyzeHeadless`) for batch analysis.
- **Hex-Rays:** The company behind IDA and its decompilers.
- **Homebrew:** A package manager for macOS.
- **Hypervisor:** Software that runs virtual machines, like VirtualBox, VMware or KVM.

### I
- **IAT (Import Address Table):** The PE equivalent of the GOT: addresses of imported functions.
- **IDA (Interactive Disassembler):** Long-standing commercial disassembler; IDA Free is the non-commercial edition.
- **Imports:** Functions a binary uses from shared libraries; names survive stripping.
- **INetSim:** Linux tool that simulates internet services for malware labs.
- **Inlining:** Compiler optimization that copies a function's body into its caller.
- **Instruction pointer (`rip`, `pc`):** Register holding the address of the next instruction.
- **Intel PIN:** A dynamic binary instrumentation framework from Intel, used to record execution traces.
- **Intel syntax:** Assembly notation with destination first; used by Ghidra, IDA and x64dbg.
- **ISA (Instruction Set Architecture):** The instruction "language" a CPU family understands.

### J
- **JDK (Java Development Kit):** The Java runtime and tools; Ghidra 12.2 needs JDK 25.
- **Jump table:** An array of code addresses or offsets used to implement a `switch`.
- **JPype:** The Python–Java bridge PyGhidra is built on.
- **Jython:** A Python 2 implementation on the JVM; Ghidra's former default Python engine.

### K
- **Keygen:** A program that generates valid license keys by reimplementing a check.
- **KVM (Kernel-based Virtual Machine):** The Linux kernel's built-in hypervisor, often managed with virt-manager.

### L
- **Language (Ghidra):** The processor, endianness, size and variant used to interpret a binary, like `x86:LE:64:default`.
- **Linker:** Combines object files and libraries into an executable and resolves references.
- **Link register (LR, `x30`):** ARM64 register that holds the return address after `bl`.
- **Listing:** Ghidra's disassembly view.
- **lldb:** The LLVM debugger; default on macOS.
- **LLIL/MLIL/HLIL:** Binary Ninja's low-, medium- and high-level intermediate languages.
- **Load/store architecture:** A design where only load and store instructions access memory (ARM64).
- **ltrace:** Linux tool that logs calls to shared library functions.

### M
- **Machine code:** The binary instructions a CPU executes.
- **Mach-O:** The executable format of macOS and iOS.
- **MalwareBazaar:** A research repository for sharing malware samples.
- **Mangling:** Encoding function names with type information, as C++ and Rust compilers do.
- **MCP (Model Context Protocol):** An open standard for connecting AI applications to tool servers.
- **MD5 / SHA-1:** Older hash algorithms with well-known initialization constants; no longer safe for security uses.
- **Memory map:** The layout of loaded segments in a process or a Ghidra program.

### N
- **`nm`:** Lists symbols in object files and binaries.
- **NOP:** An instruction that does nothing; used for padding and patching.
- **NX (No-eXecute):** Protection that marks data memory as non-executable.

### O
- **Obfuscation:** Transformations that make code harder to understand without changing its behavior.
- **`objdump`:** GNU tool to display headers and disassemble binaries.
- **Object file (`.o`):** Compiled machine code not yet linked into an executable.
- **Ollama:** A tool for running language models locally.
- **Opaque predicate:** A condition whose outcome is fixed but hard for tools to determine.
- **OpenJDK:** The open-source reference implementation of Java.
- **OpenSecurityTraining2 (OST2):** Free online courses on assembly, reversing and low-level security.
- **Optimization level:** Compiler setting (`-O0` to `-O3`, `-Os`) controlling how aggressively code is transformed.
- **`otool`:** macOS tool for inspecting Mach-O files.

### P
- **Packer:** A tool that compresses or encrypts a program inside an unpacking stub.
- **Padding:** Unused bytes a compiler inserts in structs for alignment.
- **Patch diffing:** Comparing binaries before and after an update to find what changed.
- **PDB (Program Database):** Microsoft's separate debug-information file.
- **PEB (Process Environment Block):** A Windows per-process structure; includes the `BeingDebugged` flag.
- **PE (Portable Executable):** The Windows executable format (`.exe`, `.dll`, `.sys`).
- **picoCTF:** Carnegie Mellon's free, beginner-friendly CTF platform.
- **PIE (Position-Independent Executable):** An executable that can load at any base address.
- **pipx / uv:** Tools that install Python command-line applications in isolated environments.
- **PLT (Procedure Linkage Table):** Stubs in an ELF that jump to imported functions via the GOT.
- **Process Monitor:** Sysinternals tool that logs Windows file, registry and process activity.
- **Program (Ghidra):** An imported binary plus all your analysis of it, stored in a project.
- **Project (Ghidra):** A folder holding programs and annotations.
- **Prologue:** Instructions at the start of a function that set up its stack frame.
- **Prompt injection:** Text crafted to manipulate an AI model into following unintended instructions.
- **ptrace:** The Linux system call debuggers use; also used in anti-debug tricks.
- **pwn.college:** Arizona State University's free platform for learning binary analysis and exploitation.
- **pwndbg:** A gdb plugin for reversing and exploitation with rich context views.
- **pwntools:** A Python CTF and exploitation library; includes `checksec`.
- **PyGhidra:** CPython 3 integration for Ghidra, used for scripting and headless automation.

### R
- **radare2 (r2):** Open-source command-line reversing framework.
- **Red zone:** 128 bytes below `rsp` that System V leaf functions may use without adjusting the stack.
- **Register:** A small, fast storage slot inside the CPU.
- **Relocation:** A note in an object file saying where an address must be filled in during linking or loading.
- **RELRO (Relocation Read-Only):** Protection making the GOT read-only after startup.
- **REMnux:** A Linux distribution of malware-analysis tools.
- **Responsible disclosure:** Reporting vulnerabilities privately to the vendor and allowing time for a fix before publication.
- **Return address:** Where execution continues after a function returns.
- **ReVa (Reverse Engineering Assistant):** Open-source Ghidra extension that exposes Ghidra to AI models through MCP.
- **Reverse engineering (RE):** Working backward from a finished system to understand how it works.
- **RIP-relative addressing:** x86-64 addressing relative to the instruction pointer, used for position-independent code and string loads.
- **RISC (Reduced Instruction Set Computer):** Architecture style with simple, fixed-length instructions, like ARM64.
- **rizin:** A fork of radare2, paired with the Cutter GUI.
- **`.rodata` / `.rdata`:** Read-only data sections holding constants and strings (ELF / PE).
- **RTTI (Run-Time Type Information):** C++ metadata that can reveal class names.
- **Rust:** A compiled systems language; binaries are heavily inlined with mangled names.
- **RVA (Relative Virtual Address):** An address relative to a PE file's image base.

### S
- **Scalar:** A constant number used as an instruction operand.
- **Section:** A named region of a binary file, like `.text` or `.data`.
- **Segment:** A region the loader maps into memory, made of one or more sections.
- **`security.txt`:** A standard file at `/.well-known/security.txt` telling researchers how to report vulnerabilities.
- **Shadow space:** 32 bytes the Windows x64 caller reserves on the stack for the first four arguments.
- **SHA-256:** A cryptographic hash used to identify files.
- **SIMD (Single Instruction, Multiple Data):** Vector instructions using `xmm`/`ymm` registers.
- **Snapshot:** A saved VM state you can revert to.
- **Stack:** Per-thread memory for return addresses, saved registers and local variables; grows downward.
- **Stack canary:** A secret value checked before return to detect stack buffer overflows.
- **Stack frame:** One function call's region of the stack.
- **Static analysis:** Studying a program without running it.
- **Static linking:** Copying library code into the executable at build time.
- **strace:** Linux tool that logs system calls.
- **`strings`:** Prints printable character runs found in a file.
- **`strip`:** Removes symbols and debug information from a binary.
- **Struct:** A composite data type with fields at fixed offsets.
- **Symbol:** A name attached to an address, such as a function or global.
- **Symbol table:** The list of symbols in a binary, removed by stripping.
- **System call (syscall):** A request from a program to the operating system kernel.
- **System V AMD64 ABI:** The calling convention for x86-64 on Linux, macOS and BSD.

### T
- **TEA (Tiny Encryption Algorithm):** A small block cipher recognizable by the constant `0x9E3779B9`.
- **`.text`:** The section containing executable code.
- **Thunk:** A tiny function that just jumps to another, like a PLT stub.
- **Timeless debugging:** Recording an execution trace so you can move backward and forward through it.
- **Trace RMI:** The bridge Ghidra's Debugger uses to control external debuggers.

### U
- **Universal (fat) binary:** A Mach-O file containing code for several architectures.
- **UPX (Ultimate Packer for eXecutables):** A common open-source executable packer; `upx -d` unpacks it.
- **UTM:** A free virtualization app for macOS, popular on Apple Silicon.

### V
- **Version Tracking:** Ghidra feature that matches functions between two versions of a program.
- **VirtualBox / VMware:** Popular desktop hypervisors for running VMs.
- **Virtual memory:** Per-process address spaces translated to physical memory by the CPU and OS.
- **VirusTotal:** A service that scans files and lets you search for known samples by hash.
- **VM (Virtual Machine):** A software-emulated computer running on a hypervisor.
- **VS Code (Visual Studio Code):** A popular code editor whose Copilot chat can act as an MCP client.
- **vtable (virtual table):** A table of function pointers used for C++ virtual method calls.

### W
- **WinDbg:** Microsoft's debugger for Windows applications, drivers and crash dumps.

### X
- **x64dbg:** Free, open-source debugger for Windows (with x32dbg for 32-bit programs).
- **x86-64 (AMD64, x64):** The 64-bit instruction set of Intel and AMD desktop and server CPUs.

---

## Appendix C: Where to Learn More

### Books
- ***The Ghidra Book*, 2nd ed. (Chris Eagle & Kara Nance, No Starch Press):** The definitive Ghidra manual, from navigation to scripting and extensions.
- ***Practical Malware Analysis* (Michael Sikorski & Andrew Honig, No Starch Press):** The classic hands-on malware text; its lab method is still the template.
- ***Practical Binary Analysis* (Dennis Andriesse, No Starch Press):** ELF internals, disassembly and building your own analysis tools.
- ***Reversing: Secrets of Reverse Engineering* (Eldad Eilam, Wiley):** An older classic that explains the mindset and Windows internals behind reversing.
- ***Practical Reverse Engineering* (Bruce Dang et al., Wiley):** Dense coverage of x86, x64, ARM and Windows kernel reversing.
- ***Hacking: The Art of Exploitation* (Jon Erickson, No Starch Press):** C, assembly, memory and exploitation from first principles.
- ***Computer Systems: A Programmer's Perspective* (Bryant & O'Hallaron, Pearson):** The best explanation of how C becomes machine code, memory and linking.
- ***Reverse Engineering for Beginners* (Dennis Yurichev, free online):** Huge, free, example-driven tour of compiler output across architectures.

### Official Docs
- **Ghidra docs (`ghidra-sre.org` and the `docs/` folder of your install):** Getting Started, the GhidraClass beginner/intermediate/advanced slides, and the API Javadoc.
- **ReVa README (`github.com/cyberkaida/reverse-engineering-assistant`):** Current install steps, supported versions and skills.
- **Model Context Protocol (`modelcontextprotocol.io`):** The spec and client/server concepts.
- **Intel 64 and IA-32 Architectures Software Developer's Manuals and the Arm Architecture Reference Manual:** The final word on any instruction.
- **System V AMD64 ABI and Microsoft's "x64 calling convention" docs:** The calling-convention rules from the source.
- **pwndbg (`pwndbg.re`), GEF and Frida (`frida.re`) docs:** Commands and APIs change; check here first.

### YouTube and Streams
- **LiveOverflow:** Clear, thoughtful videos on binary exploitation, reversing and the hacker mindset.
- **OALabs:** Practical malware unpacking and analysis tutorials.
- **stacksmashing:** Hardware and firmware reversing with Ghidra.
- **John Hammond:** CTF walkthroughs and malware analysis for beginners.
- **LaurieWired:** Approachable reversing and Ghidra content (and author of GhidraMCP).
- **cyberkaida (Twitch):** ReVa is designed and built live on stream.

### Communities
- **r/ReverseEngineering and r/Malware:** News, tools and write-ups.
- **Reverse Engineering Stack Exchange:** Q&A for specific tool and technique questions.
- **Ghidra's GitHub Discussions and Issues:** Where to ask Ghidra questions and report bugs.

### Hands-On Practice
- **crackmes.one:** Rated crackmes with community solutions.
- **picoCTF:** Free beginner CTF practice with a reversing category.
- **pwn.college:** Free, structured binary analysis and exploitation dojos.
- **OpenSecurityTraining2 (`ost2.fyi`):** Free deep courses on x86-64, debuggers and reversing.
- **Malware Unicorn RE101/RE102 (`malwareunicorn.org`):** Free reversing and malware workshops.
- **Flare-On (`flare-on.com`):** Mandiant's annual challenge; past challenges stay available.
- **Compiler Explorer (`godbolt.org`):** See what any compiler emits for your code, instantly.

---

### One Final Rule of Being "Pro Enough"
You will misread a function, chase a decompiler artifact for an hour, and confidently rename something wrong. **Everyone does.** The pros aren't the ones who never guess wrong; they're the ones who write down their guesses, check them against the listing and the debugger, and fix them without ego. Ask a small question, answer it, verify it, write it down. Repeat. That's reverse engineering.

---

*© 2026 Sam Posten, ProEnough LLC. This guide is free to read, print, share, and adapt under the [Creative Commons Attribution-ShareAlike 4.0 International License](https://creativecommons.org/licenses/by-sa/4.0/) (CC BY-SA 4.0): credit "Sam Posten, ProEnough LLC (proenough.com)" and share any adapted versions under the same license. Latest edition: [proenough.com/guides](https://proenough.com/guides/).*
