# 07. What this repository adds, and the letter the mirror left out

This section answers, in plain words, the questions people ask about this work. Every
figure here was counted from the bytes (`SPEC/06-TAMPER-CHECK.md`, sections 1 to 3).
Anything not yet checked is marked as such.

## 1. The letter of 7 December 2017

The one file on this disc that the cia-foundation/TempleOS mirror does not have is a
letter Terry Davis wrote on 7 December 2017. It is the only file in
`/Downloads/TemplarLetters`.

- On the disc: `T:/Downloads/TemplarLetters/TSheikhs/171207SerialPort.DD.Z`
- In this repository: `T/Downloads/TemplarLetters/TSheikhs/171207SerialPort.DD.Z` (as
  stored) and `T-expanded/Downloads/TemplarLetters/TSheikhs/171207SerialPort.DD`
  (expanded)
- In TempleOS: `Ed("::/Downloads/TemplarLetters/TSheikhs/171207SerialPort.DD");`

The mirror lacks it because its last import is the nightly of 21 November 2017, two
weeks before the letter was written, not because anything was cut out. The full text
is in the README.

## 2. Was the cia-foundation mirror tampered with?

No. It is authentic, nearly complete, and lossy:

- **Untampered.** No back door was found. Every compiled instruction of its kernel and
  compiler matches this disc's: every symbol, absolute address, call and jump. The
  bytes that differ are filler the compiler leaves uninitialized, plus the build date.
  Every difference in the source traces back to Terry Davis's own converter
  (`TOSZ -ascii`), to its earlier nightly, or to his later edits.
- **Nearly complete by file count: 651 of 652 (99.85%).** It lacks only the letter.
  Two files predate later edits by Terry Davis (`PersonalNotes.DD`, `Registry.HC`),
  because its snapshot stops at 21 November 2017, about three weeks before this disc.
  It also carries 35 files from older nightlies that this disc no longer has.
- **Lossy at the byte level: 632 of 652 files (96.93%) differ.** `TOSZ -ascii` deletes
  DolDoc's cursor bytes (0x05), turns its non-breaking spaces (0x1F) into plain
  spaces, and the import wrote CRLF line ends. In 45 files (6.90%) it also changed the
  binary data stored after the text:
  - 36 `.HC` and 4 `.DD` files with sprites;
  - one `.GR` picture;
  - the two autocomplete dictionaries;
  - the two symbol maps.

To read Terry Davis's source, the mirror can be trusted. To build, run or draw
TempleOS exactly, especially files with sprites, use the disc's bytes (`T/`).

## 3. How much this repository adds

| Measure | cia-foundation/TempleOS | earlier mirror (`spare-parts`) | this repository |
|---|---|---|---|
| the disc's files, byte for byte | 20 of 652 (3.07%) | 322 of 652 (49.39%) | 652 of 652 (100%) |
| the disc's files present | 651 of 652 (99.85%) | 484 of 652 (74.23%) | 652 of 652 (100%) |
| files with damaged binary data | 45 | 38 | 0 |
| files that differ for other reasons | 4 | 7 | 0 |

The earlier mirror has 329 files identical to the disc's, but some are the same disc
file filed under two folders: they cover 322 distinct files of the disc.

Against cia-foundation, 50 files are damaged, out of date or missing:
- the 45 with damaged binary data;
- the 4 that differ otherwise: the kernel and compiler from the earlier build (their
  code is the same, see section 2) and the two later edits;
- the missing letter.

## 4. Does this solve RedSea and Terry Davis's compression?

Yes, for reading and for compressing again, checked against this disc:

- **RedSea** (`SPEC/01-ISO-AND-REDSEA.md`). The RedSea boot record sits at 512-byte block
  88. TempleOS itself computes that number in `RedSeaISO()`. Each file is one
  contiguous run of blocks: a start block and a length. A reader walking the
  directories must skip each one's first two entries, `.` and `..`, or it walks into
  itself forever. Every rule cites the HolyC source on this disc that defines it.
- **`.Z`** (`SPEC/02-LZW-Z.md`). All 645 `.Z` files expand to exactly their stated size,
  and all 645 compress again with TempleOS's own `CompressBuf()` to the very bytes on
  the disc.
- **DolDoc files keep their binary part.** Text, a 0 byte, then sprites. Ordinary tools
  that treat the file as text damage that part, as `TOSZ -ascii` did.

Not yet done: the 2,800 `Print()` rows (`VERIFY/print_vectors.tsv`) come from rfOS's
formatter. They have not been run through TempleOS itself (`SPEC/04-VERIFICATION.md`).
The kernel and compiler have not been rebuilt from source either (section 7).

## 5. Why this matters for preserving Terry Davis's work

- **No emulator needed to read it.** With `SPEC/01` and `SPEC/02`, any program can read,
  expand and compress the disc's files from raw sectors, without booting TempleOS.
- **Nothing lost in the copy.** Earlier GitHub copies kept the readable text, but
  damaged the binary part of 45 files and stripped DolDoc's own bytes. Here every file
  is kept as stored (`T/`) and expanded (`T-expanded/`), and each `.Z` round trip was
  checked.
- **A fixed point to check against.** The disc's sha256, a manifest of every file
  (`VERIFY/MANIFEST.tsv`) and file-by-file comparisons with both mirrors settle what
  differs, and why.
- **Usable by other systems.** rfOS reads `T:` from raw blocks, expands `.Z` in its own
  assembly and steps TempleOS without VT-x (`SPEC/05-RFOS.md`).

## 6. Didn't Terry Davis publish all this?

He published the source, inside the disc. He did not publish it outside the disc:

- **What he gave:** bootable discs in his own RedSea file system, nearly every file
  compressed in his own `.Z` format, with all the code that reads and writes them
  (`RedSeaISO()`, `CompressBuf()`, `TOSZ.CPP`) on the disc itself. To read it properly
  you booted TempleOS. His Linux helper `TOSZ` expands `.Z` files, but its `-ascii`
  option loses bytes.
- **What this adds:** byte-level specifications written from the disc's own source;
  every file unpacked, byte for byte, with the round trip proven; and checks and
  manifests (`VERIFY/`).

## 7. Were people using a broken OS?

- **Inside TempleOS, no.** Anyone who booted the disc, in a VM or on a PC, ran the
  whole OS. TempleOS reads its own RedSea, `.Z` and sprites.
- **Outside it, partly.** Anyone who studied TempleOS on GitHub, searched it or copied
  files out of the mirrors worked with copies in which 45 files had damaged binary
  data and DolDoc's own bytes were gone. The mirror's `Compiler.BIN` was also cut
  short by its extractor until it was repaired in 2020. Files copied from those mirrors
  back into TempleOS lose their sprites and formatting.

Still to do: rebuild `Compiler.BIN` and `0000Kernel.BIN.C` from this disc's source
inside TempleOS, twice (the first rebuilt compiler builds the second), and compare them
with the disc's binaries the way `SPEC/06` compares builds. Until that is done, the
binaries have been compared with other builds, not with their own source.
