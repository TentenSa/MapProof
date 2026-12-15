---
id: gnu-ld-manual
title: "LD: The GNU linker"
publisher: Free Software Foundation (GNU Binutils)
version: binutils 2.47
url: https://sourceware.org/binutils/docs/ld.html
access: public
retrieved: 2026-12-15
backs:
  - docs/TROUBLESHOOTING.md#first-match-wins
  - docs/TROUBLESHOOTING.md#section-discarded
  - docs/TROUBLESHOOTING.md#linker-messages
---

# Reference: GNU ld manual

The official manual for the GNU linker. MapProof cites it for how a GNU ld linker script places input sections, what garbage collection removes, and how memory regions are declared. Toolchains built on GNU ld for TriCore follow the same script language.

## Sections used

| Section | Title | Backs |
|---|---|---|
| 3.6.4.2 | Input Section Wildcard Patterns | `docs/TROUBLESHOOTING.md`: when an input section matches more than one pattern, the first match in the script wins |
| 3.6.4.4 | Input Section and Garbage Collection | `docs/TROUBLESHOOTING.md`: with `--gc-sections`, unreferenced sections are removed unless wrapped in `KEEP` |
| 3.6.7 | Output Section Discarding | `docs/TROUBLESHOOTING.md`: sections dropped from the output |
| 3.7 | MEMORY Command | Region declarations used by the examples' linker scripts |

## Notes

Section numbers are from the 2.47 manual. Older versions number the same topics slightly differently; search by title if the number does not match.
