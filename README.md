# ReversingPE — The "Pro Enough" Guide to Reverse Engineering

A friendly, practical, legal-first introduction to software reverse engineering with Ghidra and AI-assisted reversing with ReVa, built for students and new engineers.

## Files in This Repository

- **[`pro-enough-reverse-engineering-guide.md`](pro-enough-reverse-engineering-guide.md)** — Full Markdown source (with Mermaid diagrams, tables, code and exercises).
- **[`pro-enough-reverse-engineering-guide.html`](pro-enough-reverse-engineering-guide.html)** — Standalone, offline, print-ready HTML handout.
- **[`pro-enough-reverse-engineering-guide.pdf`](pro-enough-reverse-engineering-guide.pdf)** — Ready-to-share PDF version.

## What's Inside

1. **Part 1: Ground Rules and Your Lab** — What RE is (and a 90-second history), ethics and the law (EULAs, DMCA §1201 and its exemptions, computer misuse laws, responsible disclosure), what RE is actually for, and building a safe VM lab.
2. **Part 2: How Software Becomes a Binary** — Compiler, assembler and linker; optimization levels, debug symbols and stripping; CPU basics; x86-64 essentials; the stack and System V vs. Windows x64 calling conventions; ARM64 essentials; ELF, PE and Mach-O; how if/else, loops, switch jump tables, structs, arrays, strings and virtual calls look in assembly.
3. **Part 3: Triage and Ghidra in Depth** — `file`, `strings`, hashes, Detect It Easy, binutils and `otool`; Ghidra install (JDK 25), projects and auto-analysis, the CodeBrowser, navigation and XREFs, renaming/retyping/signatures/comments, recovering structs, searching, patching and exporting, Java and PyGhidra scripting, headless analysis, Version Tracking, BSim and the Debugger.
4. **Part 4: Watching Code Run, Other Tools, and Hostile Binaries** — gdb with pwndbg/GEF and lldb, `strace`/`ltrace`, x64dbg, Frida, a fair comparison of IDA, Binary Ninja and radare2/rizin/Cutter, recognizing packers and anti-analysis, and malware lab hygiene (FLARE-VM, REMnux, snapshots, no network).
5. **Part 5: AI-Assisted Reversing with ReVa** — MCP and how ReVa exposes Ghidra to AI models, related projects (GhidraMCP), setup with an MCP client, workflows, limits, verifying model claims, and data-handling concerns.
6. **Part 6: The Crackme Project, End to End** — Write and strip your own C crackme, reverse it in Ghidra (find main, recover the check, retype the struct, script it, write a keygen), confirm it in gdb, do it again with ReVa; practice resources, real-world curveballs, and a "Something broke" troubleshooting playbook.
7. **Appendix A:** Cheat sheet grouped by job. **Appendix B:** A–Z glossary. **Appendix C:** Books, docs, channels, communities and practice platforms.

## Read It Online

The latest edition of this guide, and the rest of the series, is free at **[proenough.com/guides](https://proenough.com/guides/)**.

## Suggest a Change

Corrections and improvements are welcome. [Open an issue](../../issues/new/choose) to flag a mistake, or send a pull request that edits `pro-enough-reverse-engineering-guide.md` (the HTML and PDF are rebuilt after merging). See [`CONTRIBUTING.md`](CONTRIBUTING.md) for the details.

## Build

```bash
~/Claude/pe-guides-kit/.venv/bin/python ~/Claude/pe-guides-kit/build_guide.py ~/Claude/ReversingPE/pro-enough-reverse-engineering-guide.md
```

## License

© 2026 Sam Posten, ProEnough LLC. Licensed under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) (see [`LICENSE`](LICENSE)). You're free to read, print, share, and adapt it, including for classes and workshops, as long as you credit "Sam Posten, ProEnough LLC (proenough.com)" and share adapted versions under the same license.
