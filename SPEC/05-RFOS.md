# 05. rfOS: what its own specification adds to Terry Davis's work

rfOS (HDGL-Substrate-RF, `github.com/stealthmachines/HDGL-Substrate-RF`) is a
bare-metal operating system by Josef Kulovany. It reads this disc with its own
RedSea and `.Z` code (sections 01 and 02), runs TempleOS's HolyC through its own
gate, and prints with TempleOS's own format language (section 03). This section
says what rfOS's specification keeps from TempleOS and what it adds. The figures are
from rfOS release gate9i.

TempleOS's principles, which rfOS keeps:

- One author's code, top to bottom; nothing taken from anyone else.
- No layers between a program and the machine that the program cannot see.
- The system describes itself: its sources are on its own disc.

## 1. Exact numbers past 64 bits

TempleOS's numbers are `I64`, `U64` and `F64`. An F64 holds 53 bits and rounds;
an I64 wraps at 2^63.

In rfOS's gate each HolyC variable is a cell holding *a*·φ + *b* in ℤ[φ]: two signed
768-bit integers, *a* at offset 0 and *b* at offset 96, each 12 little-endian
64-bit words, 192 bytes a cell. Adding, subtracting and the steps below are exact on
all 768 bits; a result that would pass them stops the program with that reason
instead of wrapping. A product or a comparison whose parts pass 64 bits stops the
same way. A plain integer *v* is the cell (0, *v*).

Print's F64 formats (`%n`, `%f`) are done without the FPU: the literal is held as its
exact IEEE bits, and the value *m*·2^*x* is divided out exactly, with one rounding at
the end (section 03 and 04 say where this differs from TempleOS).

## 2. Steps that can be undone, and checked as they run

- **FIRE**: (*a*, *b*) → (*a* + *b*, *a*), which multiplies the cell by φ.
  **WATER**: (*a*, *b*) → (*b*, *a* − *b*), which divides by φ. Each is the exact
  inverse of the other, so a run of them can be walked back.
- **The norm check.** With the ORACLE flag (bit 0 of a word's flags), every FIRE and
  WATER step checks that the norm *N* = *b*² + *ab* − *a*² of the cell changes sign
  (*N*(φ) = −1, so multiplying by φ flips it). A step that breaks this stops the
  program.
- **Every word is checked before it runs.** A gate word is 8 bytes:

  | Byte | 0 | 1 | 2..3 | 4 | 5 | 6 | 7 |
  |---|---|---|---|---|---|---|---|
  | Field | opcode | step, or a source slot | param (int16) | target slot | z mode | flags | CRC8 |

  The CRC8 is the XOR of bytes 0 to 6, rotated left by 1. It catches damage on the
  way, not a deliberate change (anyone can compute it).

The opcodes:

| | |
|---|---|
| 0x00 NOP, 0x01 FIRE, 0x02 WATER, 0x03 NULL, 0x04 SCALE, 0x05 BRANCH, 0x06 LOOP, 0x07 IO_READ, 0x08 JMP | Josef's first set |
| 0x09 EXPORT, 0x0A COPY, 0x0B ADD_CELL, 0x0C SUB_CELL | Josef's second set |
| 0x0D LDI, 0x0E LDH, 0x0F ADDI, 0x10 MUL, 0x11 NEG, 0x12 CMP, 0x13 CMPI, 0x14 PRINT (the whole cell), 0x15 SHR, 0x16 TEXT | what exact HolyC needed besides |
| 0x17 PRINT with a TempleOS format | byte 1 the aux number (−128 for `h?`), param the width and (high byte) the decimals, z the code, flags as below |
| 0xFF HALT | |

The 0x17 word's flags byte is rfOS's own packing of TempleOS's `PRTF_*` bits:
0x01 pad zero, 0x02 left, 0x04 upper case, 0x08 newline, 0x10 decimals given,
0x20 comma, 0x40 truncate, 0x80 aux number. These are not TempleOS's values
(TempleOS's truncate is 0x004, for example; see section 03).

## 3. A sandbox with no hardware help

TempleOS runs everything in ring 0 with one address space; it trusts its one user.
rfOS lets visitors from outside run programs, so its gate checks every program
itself, in software. There is no MMU trick, no ring 3 and no VT-x:

| Risk | Check |
|---|---|
| A jump leaves the program | before every fetch, the next word must lie inside the program |
| No HALT | running past the last word stops |
| Text runs past the end | TEXT's bytes must fit inside the program |
| A loop never ends | 4,000,000 steps for a visitor (200,000,000 for the machine's own user); every FIRE and WATER turn counts |
| Too much code | 1,024 bytes (128 words) at most |
| A damaged or unknown word | CRC8 on every word; unknown opcodes refused |
| A number too wide to print | the program stops with that reason rather than print a wrong number |
| Visitors at once | each visitor's half-sent program and cells are its own (8 slots); a visitor who leaves has its half-sent program dropped |

The same rule, software instead of silicon, is how rfOS starts TempleOS itself:
`moire templeos gateless` carries out each of TempleOS's x86-64 instructions in
software (real mode, protected mode, long mode with TempleOS's own paging, x87),
with no VT-x. On the bench H81 it boots the stock V5.03 disc to its own
`MultiCore Start` screen.

## 4. Words between machines with no network stack

TempleOS has no networking, by Terry Davis's choice. rfOS adds none of the usual
stack (no IP, no TCP) inside the OS. Its words cross as sealed frames of its own:

- **The frame** (`SAY1`): `SAY1`, number, sender, length, the sealed words (227
  bytes at most), and a 16-byte tag; 256 bytes at most. The words are sealed with a
  keystream and the tag is checked before anything is opened. The default key is
  public (anyone running rfOS can read those frames); both ends can set a private
  one.
- **On a cable**: the frame rides an Ethernet frame of type 0x88B5, sent and read
  directly by rfOS's own network card code.
- **Through a soundcard**: the frame is sent as tones from line-out to the other
  machine's line-in, 4 bits a symbol as Hamming(7,4) over 7 tones, so any one wrong
  tone in a symbol is corrected.
- **A cell leaves as text**: EXPORT writes the cell's (*a*, *b*) as 2 × 64 twelve-bit
  limbs (uint16 each, 256 bytes), as `ZPHI4096:` followed by 320 Ascii85 characters.
- **Telnet visitors**: `ark-telnet` (`github.com/stealthmachines/ark-telnet`) is a
  small C program on an ordinary host. It takes telnet visitors and passes each
  line, sealed, to rfOS by cable (or over UDP to a host that has the cable). That
  host side uses its own operating system's network stack; rfOS does not.

In gate9i this loop ran end to end with a private key: a HolyC program sent over
telnet ran on the H81 and its exports came back exact, and two visitors at once each
got only their own answers.

## 5. In short

| | TempleOS V5.03 | rfOS gate9i, on the same disc |
|---|---|---|
| Numbers | I64 / U64 / F64 | ℤ[φ] cells, 768-bit *a* and *b*, exact or stopped with a reason |
| A program's steps | x86-64 instructions | 8-byte gate words, CRC8-checked; FIRE/WATER exact inverses with a norm check |
| Who may run code | the one user, ring 0 | also visitors, each bounded by the gate's own checks |
| Running TempleOS | on the CPU | also instruction by instruction in software, no VT-x |
| Between machines | none | sealed SAY1 frames by cable (0x88B5) or soundcard, and telnet through ark-telnet |
| Reading its own disc | RedSea, `.Z` | the same formats, read by rfOS's own code and checked here byte for byte |
