# 06 — The search for back doors

This chapter says how copies of TempleOS were checked for tampering, what was found,
and what was not checked. The reference is this repository's disc (`ISO/`). Every
other copy was compared with it or with the history of
`github.com/cia-foundation/TempleOS` (the "mirror"), which imported Terry Davis's
nightly discs from 2016 to November 2017.

**Result: no back door, and no change to anything that runs, was found in any copy
that could be checked.**

## 1. Source files

A source or document file counts as the same when it is identical byte for byte, or
identical after `TOSZ -ascii` (`T:/Downloads/Linux/TOSZ.CPP`, function `Cvt`: byte
0x1F becomes 0x20 and byte 0x05 is dropped) with line ends turned to CRLF. That is
how the mirror's files were made, so the same conversion reproduces them exactly.

| Copy | Files | Result |
|---|---|---|
| the mirror, branch `archive` | 686 | 647 the same; 2 later edits by Terry Davis on this disc; the kernel and compiler binaries (section 2); 35 left from older nightlies |
| `TempleOSCDV5.03.ISO`, the release of 2017-03-14 | 664 | all the same as the mirror's import of that release |
| the hdgl-v14 copy (sha256 `958a6ab2…`), a nightly of mid-2017 | 653 | 640 the same as some version in the mirror; 13 not, listed below |

The 13 files of the mid-2017 nightly that are in no version of the mirror were each
compared with the nearest nightly. Their changes are one piece of work: a screen
recorder and 29.97 frames per second for the window manager.

- `Kernel/KernelA.HH`, `Adam/WinMgr.HC`, `Doc/FAQ.DD`: `WINMGR_FPS` and the refresh
  loop.
- `Kernel/KernelC.HH`: `TimeCal` was then named `TimeStampFreqCal`.
- `Adam/ADefine.HC`: a line count.
- `Adam/Opt/Utils/FileBMP.HC`: `GR2BMPLst`, frames to BMP files.
- `Demo/AcctExample/TOS/TOSMisc.HC`: a frame grabber.
- `PersonalNotes.DD`, `Registry.HC`, `PersonalMenu.DD`: notes, game scores, menu.
- `Kernel/Kernel.MAP`: the symbol map of that kernel.
- The kernel and compiler binaries: section 2.

None of it touches the network (TempleOS has none), the disk drivers or anything
that starts code.

## 2. The kernel and compiler binaries

`0000Boot/0000Kernel.BIN.C` and `Compiler/Compiler.BIN` cannot be compared by bytes
alone. A build a day apart moves code, and every address after the move changes. So
each binary is taken apart with its own tables, as the loader does
(`T:/Kernel/KLoad.HC`, `Load` and `LoadPass1`):

1. The file starts with a 32-byte `CBinFile` header (`T:/Kernel/KernelA.HH`). The
   module itself starts after the header, at byte 32, and every offset in the tables
   counts from there.
2. The patch table, at `patch_table_offset`, is a list of entries: a type byte, a
   U32, a 0-terminated name, then more data by type. Type 16 to 19 entries are the
   exports, each the start of a named function or variable. A type 20 entry
   (`IET_ABS_ADDR`) lists the places that hold an absolute address. Types 2 to 11
   are imports, and 21 to 24 are heap blocks.
3. The module is cut at every export, so each piece is named.
4. Every absolute address is replaced by the name of the symbol it points into and
   the offset within it. Every `CALL` or `JMP` with a 32-bit offset (opcode E8, E9, or
   0F 80 to 0F 8F) is replaced the same way by its target.
5. The pieces are compared by name between two builds.

This makes a moved function compare equal, while any call or pointer that leads
somewhere else shows up. Every byte of both files is covered: the header, the patch
table, and every piece.

### Results (`VERIFY/binary_comparison.txt`)

| Binary | Nearest mirror build | Symbols | Calls or pointers that lead elsewhere | Differing bytes |
|---|---|---|---|---|
| kernel, this disc | the nightly of 2017-11-21 (`1dd8859`, unchanged since) | 930 | none | build date; filler |
| compiler, this disc | 2020-02-24 (`c26482b`, the repaired copy) | 287 | none | filler |
| kernel, mid-2017 nightly | 2017-06-17 (`f75b59f`) | 930 | 2 calls in `KMain` go to `TimeStampFreqCal` instead of `TimeCal` | build date; filler |
| compiler, mid-2017 nightly | 2020-02-24 (`c26482b`) | 287 | none | filler |

The one changed call is the rename in that nightly's own source (`KernelC.HH`).
`TimeStampFreqCal` and `TimeCal` have the same code, byte for byte after
relocation.

**Filler** is space the compiler leaves without writing to it, so it keeps whatever
was in memory before. There are four kinds here, and in every case it lies between
the end of something and the start of the next function:

- the bytes after a return instruction;
- the bytes after a string's 0 byte;
- the unused bytes of a fixed-size name in the compiler's type table;
- the bytes after a constant table.

Three checks show it is filler and not code or data that is used:

- **Nothing points to it.** No absolute address and no 32-bit call or jump in either
  build leads into any differing byte.
- **It is never reached by running on.** Each run of differing bytes comes straight
  after a return or a 0-terminated string and ends at the next function's first
  instruction, `55 48 8B EC` (`PUSH RBP; MOV RBP,RSP`).
- **It changes between Terry Davis's own builds.** The same slots, read in every
  build of the mirror's history, hold different scraps from one nightly to the next:
  zeros, `FF` bytes, and pieces of text such as "it wi", "ave a", "nt" and "ed". The
  mid-2017 nightly holds the same scraps as Terry Davis's nightlies of June 2017.
  The last part of `binary_comparison.txt` lists them.

The mirror's 2020 commits repaired `Compiler.BIN`, which its extractor had cut
short, and did not touch the kernel. Its kernel is the one from Terry Davis's
nightly of 2017-11-21.

## 3. How much each published copy lost

Each figure below was counted again from the bytes, not taken from any summary. The
reference is the 652 files on this disc. The earlier mirror is the 514 files on this
repository's previous `main` (now the branch `spare-parts`), read from git as
committed, with no line-end conversion.

| | this disc (`T/`) | cia-foundation/TempleOS | earlier mirror (`spare-parts`) |
|---|---|---|---|
| files | 652 | 686 | 514 |
| identical to the disc | 652 (100%) | 20 of 652 (3.07%) | 329 of 514 (64.01%) |
| exactly `TOSZ -ascii` of the disc's file | — | 627 (96.17%), CRLF line ends | 162 (31.52%), LF line ends |
| of those, binary part changed | — | 45 (6.90% of 652) | 38 (7.39% of 514) |
| other differences | — | 4 (0.61%) | 7 (1.36%) |
| on the disc but missing | — | 1 (0.15%) | 168 of 652 (25.77%) |
| not on the disc | — | 35 (5.37% of 652) | 16 (3.11% of 514) |

Every file present in either copy is accounted for:

- **Most of the difference is Terry Davis's own tool.** `TOSZ -ascii` deletes every
  0x05 byte (DolDoc's cursor mark) and turns every 0x1F (a space that does not break a
  line) into a plain space. The 329 files the earlier mirror has identical are
  simply files with neither byte in them, which the conversion leaves alone. Both
  mirrors come from the same conversion. Neither is more faithful than the other on
  the files they share.
- **The conversion cannot be undone.** The deleted 0x05 bytes are gone, and a
  converted 0x1F can no longer be told from a real space. For reading the source this
  does not matter, because the text is the same.
- **Where it does matter is binary data stored after a file's text.** The conversion
  also rewrote the bytes after the text's 0 byte in 45 files of cia-foundation:
  - 36 `.HC` and 4 `.DD` files with sprites, damaged;
  - one `.GR` picture;
  - the two autocomplete dictionaries;
  - the two symbol maps.

  The earlier mirror has 38 such files. Those copies cannot draw their pictures as
  TempleOS would.
- **cia-foundation's 4 other differences** are the kernel and compiler binaries
  (section 2) and two later edits by Terry Davis. **The earlier mirror's 7** are:
  - the kernel binary of the earlier build;
  - three Linux tool files (`TOSZ`, `TOSZ.CPP`, `make_tosz`) in an older version;
  - `LightTable.HC`, filed under a name that belongs to a different file;
  - the same two later edits.
- **Missing files.** cia-foundation lacks only the letter of 7 December 2017, so it
  is 651 of 652 by name (99.85%). It stops at the nightly of 21 November 2017. The
  earlier mirror covers 484 distinct files of the disc, because some files appear
  under two folders and 16 of its names are not on the disc.

So the published source is Terry Davis's, changed in transit by his own converter.
It is incomplete by the last three weeks, and carries a few leftovers. Nobody's hand
can be seen in it. To read his code either mirror will do. To build, run or draw
TempleOS exactly, only the disc's bytes (`T/`) will do.

## 4. Not checked

- **LoseThos** (`LTCD.ISO`, sha256 `5801b3d9…`), the name TempleOS had before 2013.
  The mirror has nothing from that time to compare it with. Its files use the same
  `.Z` format with the kinds numbered one lower (1 = 7-bit, 2 = 8-bit), and they have
  not been gone through.
- **The binaries were not rebuilt.** Compiling the kernel and compiler from each
  disc's own source inside TempleOS, and comparing, would be the strongest check.
  The comparison above shows that the binaries match the source as it changed: every
  function matches, and the only changed calls follow that disc's own source.
- Instructions were not decoded one by one. Calls and jumps with 8-bit offsets stay
  inside a function, and inside a matching function they are equal by definition.
- The comparisons rest on this repository's disc being Terry Davis's. Its sha256 is
  given so it can be compared with any other copy.
