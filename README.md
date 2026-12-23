# TempleOS Primitives

**TempleOS V5.03, read straight from its own disc, and written down as a
specification.**

TempleOS is one man's operating system: Terry A. Davis wrote all of it, the
compiler and the kernel and the file system, and put the source of every part on the
disc it boots from. This repository keeps that disc, every file on it as it lies
there, and a specification of the formats you need to read it. Every rule is checked
against the disc byte for byte, and every rule names the TempleOS source on that disc
that states it.

Nothing else is in here. There are no outside libraries and no other operating
system's conventions: the disc describes itself, and the specification only writes
down what it says.

## What is in this branch

| Path | What it is |
|---|---|
| `ISO/TempleOS.ISO` | the disc, 17,350,656 bytes, sha256 `5d0fc944e5d89c155c0fc17c148646715bc1db6fa5750c0b913772cfec19ba26` |
| `T/` | every one of its 652 files, exactly as stored, in its own folders (`.Z` files still compressed) |
| `T-expanded/` | the 645 `.Z` files expanded, the `.Z` dropped from each name |
| `SPEC/01-ISO-AND-REDSEA.md` | where everything is on the disc; the RedSea boot record, directory entries and attributes; how to read a file |
| `SPEC/02-LZW-Z.md` | the `.Z` format (`CArcCompress`) and Terry Davis's LZW, step by step |
| `SPEC/03-PRINT.md` | `Print()`'s format language, from `StrPrintJoin`, and where it is not C's `printf` |
| `SPEC/04-VERIFICATION.md` | what was checked and how; how to check a new implementation |
| `SPEC/05-RFOS.md` | what rfOS's own specification adds to Terry Davis's work |
| `VERIFY/MANIFEST.tsv` | every entry on the disc: path, attributes, block, size, sha256 stored and expanded |
| `VERIFY/print_vectors.tsv` | 2,800 `Print()` formats with their expected output |
| `VERIFY/Print.HC.expected` | the output of the disc's own `T:/Demo/Print.HC` |
| `VERIFY/mirror_comparison.tsv` | this disc against the GitHub mirror files on this repository's earlier `main` |
| `VERIFY/cia_foundation_comparison.tsv` | this disc against `github.com/cia-foundation/TempleOS`, every file |
| `SPEC/07-WHAT-THIS-ADDS.md` | what this repository adds, in plain words, and the letter of 7 December 2017 |
| `SPEC/06-TAMPER-CHECK.md` | the search for back doors: the mirror, four other discs, and the compiled kernel and compiler symbol by symbol; and how much each published copy lost |
| `VERIFY/other_discs.tsv` | the other TempleOS discs checked, and what was found |
| `VERIFY/binary_comparison.txt` | the symbol-by-symbol comparison of the kernel and compiler binaries |

`T:` is the name TempleOS gives its own disc, and paths here use it.

## What was found

- **The disc can be read with no outside tools.** It is a RedSea drive behind a few
  CD descriptors that TempleOS writes only so a PC will boot it. The RedSea boot
  record is the 512-byte block 88; TempleOS computes that number itself in
  `RedSeaISO()`. From there every file is one contiguous run of blocks.
- **Every `.Z` file is accounted for.** All 645 expand to exactly their stated size,
  and all 645 compress again, with TempleOS's own `CompressBuf()`, to the very bytes
  on the disc. The expansions here are therefore exactly what Terry Davis compressed.
- **Directories begin with themselves.** The first entry of every directory is that
  directory (in the root, `.`), and the second is `..`. A reader that does not skip
  both walks in circles.
- **TempleOS's text has its own bytes.** Byte 0x1F, `CH_SHIFT_SPACE`, is a space that
  does not break a line, and it is everywhere in the sources. µ is byte 0xE6.
  DolDoc files can carry sprite data after the text's 0 byte.
- **`Print()` is not `printf`.** `h` is not "short": it gives an aux number, which
  makes `%d` print in engineering units (`%10h?d` of 123456789 is `123.45679M`) and
  makes `%c` repeat (`%h25c`). `%n` is engineering form, not a count written to
  memory. `t` truncates to the width. `-` left-justifies text but never numbers. `,`
  groups hex and binary by 4. And `%f` rounds at each floating step, so `%.1f` of 9.95
  prints `10.0`.

## Why read the disc, and not a copy of the source

The earlier `main` of this repository (kept as the branch `spare-parts`) and the
Temple2 repository both had to take TempleOS's source from a GitHub mirror, because
the usual tools could not open the disc. Temple2's README asked for that mirror to
be "cross-examined later on". This is that cross-examination, file by file
(`VERIFY/mirror_comparison.tsv`):

- 329 of the 514 mirror files are identical to the disc.
- 124 differ only because the mirror shows TempleOS's byte 0x1F as a plain space.
- 40 have the same text but different binary data after it.
- 5 differ otherwise, and 16 are not on this disc under that name.

The next section explains every one of those differences. The bytes in `T/` are the
ones TempleOS compiles and runs.

Another copy of V5.03 (sha256 `958a6ab2…`) was read the same way and is an earlier
build of the same release: 578 files identical, 64 changed, and a few added or
removed between the two (its web logs end in June 2017, this disc's later).

## Was the cia-foundation mirror tampered with?

`github.com/cia-foundation/TempleOS` is the mirror most copies of TempleOS's source
come from. Its history is a series of imports of Terry Davis's nightly discs (each
commit carries his name, set by the importer, not signed by him), ending with the
nightly of 2017-11-21, plus three commits of 2020 by the importer. Its branch
`archive` (commit `c26482b`) was compared with this disc, file by file
(`VERIFY/cia_foundation_comparison.tsv`):

| Result | Files |
|---|---|
| identical | 20 |
| exactly this disc's file after `TOSZ -ascii`, with CRLF line ends | 627 |
| differ otherwise | 4 |
| in the mirror but not on this disc | 35 |
| on this disc but not in the mirror | 1 (a letter dated 7 December 2017) |

**No back door was found.** Every difference has a cause that can be shown:

- **627 files: Terry Davis's own converter.** The mirror was made with `TOSZ`, Terry
  Davis's Linux tool, which is on this disc (`T:/Downloads/Linux/TOSZ.CPP`). Its
  `-ascii` option turns byte 0x1F into a space and deletes byte 0x05 (DolDoc's cursor
  mark). Applied to text that is harmless. Applied to the binary data stored after
  a file's text it is not: 45 files have it damaged in the mirror, 40 of them with
  sprites (`SPEC/06-TAMPER-CHECK.md`, section 3). Applying the same conversion to this disc's file gives the mirror's
  file exactly, in every one of the 627.
- **2 files: later edits by Terry Davis.** This disc is about three weeks newer than
  the mirror's last nightly. One line was added to his personal to-do notes
  (`Demo/AcctExample/PersonalNotes.DD`), and one saved game-progress number changed
  (`Demo/AcctExample/Registry.HC`).
- **2 files: the compiled kernel and compiler.** `0000Kernel.BIN.C` and
  `Compiler/Compiler.BIN` are the same length as the disc's, from a build 22 days
  earlier (the kernel's header holds the build date). Every symbol, every absolute
  address and every call and jump was matched one by one, and none differs. The
  differing bytes are the build date and filler: bytes after a return or after a
  string, before the next function, that the compiler never wrote and that nothing
  in either build points to. `SPEC/06-TAMPER-CHECK.md` shows how. The mirror's
  `Compiler.BIN` was also truncated by its own extractor until a fix in February 2020.
- **35 files** are left from older nightlies; the importer's 2020 commit that
  removed files missing from the final snapshot did not remove them all.

Four other copies of TempleOS were checked the same way; see
`SPEC/06-TAMPER-CHECK.md`. What this does not cover: the mirror's older commits. And it shows only that the mirror matches this disc. That this disc is
Terry Davis's own rests on where it came from; its sha256 is given above so that it
can be compared with any other copy.

## How it was read and checked

rfOS reads this disc with its own RedSea and `.Z` code, written in assembly, and runs
`T:/Demo/Print.HC` from it on bare metal. The figures above were checked on the
whole disc by small programs on a separate computer that follow `SPEC/01` and
`SPEC/02` and the TempleOS sources they quote; those programs are not part of this
repository, because the specification and the data are enough to check any reader.

What has not been done yet: the 2,800 `Print()` rows were produced by rfOS's
formatter and its host twin, which agree on every row, but have not been run through
TempleOS itself (`SPEC/04-VERIFICATION.md`).

## The letter the mirror left out

The one file on this disc that cia-foundation/TempleOS does not have is a letter Terry
Davis wrote on 7 December 2017, two weeks after the mirror's last nightly. It is the
only file in `/Downloads/TemplarLetters`:
`T/Downloads/TemplarLetters/TSheikhs/171207SerialPort.DD.Z`, expanded in `T-expanded/`.
In TempleOS: `Ed("::/Downloads/TemplarLetters/TSheikhs/171207SerialPort.DD");`.
Its text, as he wrote it (his spelling kept; the file's own spacing bytes shown as
spaces):

> Letter from St.Terry to T.Sheikhs 171207
>
> Sorry I didn't thank you for your serial port web browser
>
> I had dreams of commanding Intel and the nation
>
> looks like I gotta live in the real world
>
> Perhaps, I can pull-off being king of AZ/NV
>
> and get a lowbandwith network going in a meaningful way
>
> the serial port link out of templeos didn't thrill me
>
> kinda seemed frankenstein but looks like
>
> we gotta live in the real world and I guess the future
>
> is running templeos in vmware in linux
>
> running the serial port out
>
> hopefully i can get a bridge built into a cell
>
> phone.  motorola is local xompany
>
> maybe ge a bridge o cb radio
>
> I have fond memories of the C64 era and bullitin boards
>
> you know it is rich for my soul
>
> yes i picture templeos files being echanged
>
> on this new low bandwidth alternate to the
>
> internet, see if I can get it going

`SPEC/07-WHAT-THIS-ADDS.md` says, in plain words, what this repository adds.

## rfOS

`SPEC/05-RFOS.md` sets out how rfOS builds on this work: exact ℤ[φ] numbers of 768
bits, FIRE and WATER steps that undo each other and are checked as they run, a
sandbox done entirely in software (no MMU tricks, no ring 3, no VT-x), TempleOS itself
stepped instruction by instruction without VT-x, and sealed frames between machines
by cable or soundcard with no network stack in the OS.

- rfOS: https://github.com/stealthmachines/HDGL-Substrate-RF
- ark-telnet: https://github.com/stealthmachines/ark-telnet
- TempleOS: https://templeos.org

## License

TempleOS is in the public domain. Terry A. Davis placed it there. The specification
and the files in `VERIFY/` are dedicated to the public domain as well (`LICENSE`).
