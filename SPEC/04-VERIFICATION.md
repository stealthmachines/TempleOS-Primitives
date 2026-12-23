# 04. Verification: what was checked, and how to check a new reader

Every file in `VERIFY/` is data. No program is needed to use it beyond the one you
are checking.

## 1. The disc

`VERIFY/MANIFEST.tsv` has one row for each of the 712 entries on the disc (60
directories, 652 files):

```
path on T:   attr   clus   size   sha256 of the bytes on disc   sha256 expanded (.Z files)
```

A RedSea reader passes when, for every row, it finds the entry at that path with
that `attr`, `clus` and `size`, and the `size` bytes at block `clus` hash to the
fifth column. A `.Z` expander passes when every `.Z` file expands to bytes that
hash to the sixth column.

The expansions were checked a second way: compressing each one again with
`CompressBuf()`, as `T:/Kernel/Compress.HC` writes it, gives the `.Z` file on the
disc byte for byte, header included, for all 645 of them (`02-LZW-Z.md`, section 6).

## 2. `Print()`: 2,800 formats

`VERIFY/print_vectors.tsv`, one format per row:

```
format   argument   expected output
```

- The program each row stands for is `"fmt <format>|\n", <argument>;`, and the
  expected output is what is printed between `fmt ` and `|`.
- 1,600 rows are integer formats (`d u x X b B c C`, with every flag, width,
  decimals and aux number), from seeds 1 to 8, 200 each.
- 1,200 rows are F64 formats (`n f`), from seeds 1 to 8, 150 each. The argument is
  a decimal literal; its value is the F64 nearest to it, ties to even, as the HolyC
  compiler reads it.
- Bytes outside printable ASCII, a backslash and a tab are written `\xNN`. µ is
  `\xE6`.

`VERIFY/Print.HC.expected` is the whole output of `T:/Demo/Print.HC`.

### Where these expected outputs come from, plainly

They were produced by rfOS's formatter (in assembly, `face_holyc.asm`) and by its
host-side twin (`tools/holyc_to_lz.py`), both written line by line from
`StrPrintJoin` in `T:/Kernel/StrPrint.HC`. The two agree on every row, byte for byte,
and `T:/Demo/Print.HC` ran to the end on bare metal (an H81 board) with the same
output.

They have **not yet** been compared with TempleOS itself running the same lines.
Until that is done, treat a row on which a new implementation disagrees as a
question for `StrPrint.HC`, not as proof either way. Running the 2,800 lines in
TempleOS and comparing is the next check to make.

One difference is known and deliberate, and the rows avoid it: rfOS does its F64
formatting with exact integer arithmetic and rounds once, so for a value whose
F64 scaling step lands on a half it can print a different last digit from TempleOS
(`%.1f` of 9.95: TempleOS `10.0`, rfOS `9.9`; see `03-PRINT.md`, section 3).
Formats rfOS does not give yet (`%e`, `%g`, and numbers past 64 bits) were left out
of the rows.

## 3. The mirror

`VERIFY/mirror_comparison.tsv` compares, file by file and matched by name, the 514
files that were on this repository's earlier `main` (taken from a GitHub mirror)
with the same files on this disc:

| Result | Files |
|---|---|
| identical | 329 |
| differ only where the disc has byte 0x1F (`CH_SHIFT_SPACE`) and the mirror a space | 124 |
| same text; the binary part after the text (sprite data) differs | 40 |
| other differences | 5 |
| no file of that name on this disc | 16 |

So the mirror is mostly the same source with TempleOS's own text bytes changed in
transit. Where they differ, the bytes on this disc are the ones TempleOS compiles and
runs.

## 4. The cia-foundation mirror, every file

`VERIFY/cia_foundation_comparison.tsv` compares all 686 files of
`github.com/cia-foundation/TempleOS` (branch `archive`, commit `c26482b`) with this
disc. Each mirror file is checked three ways, in order: identical; identical to the
disc's file after `TOSZ -ascii` (`T:/Downloads/Linux/TOSZ.CPP`, function `Cvt`:
byte 0x1F becomes 0x20, byte 0x05 is dropped) with LF turned to CRLF; otherwise
listed with the reason. The results and the reasons are in the README, section "Was
the cia-foundation mirror tampered with?".

For the two compiled files, every differing byte after the header was located: each
lies within 7 bytes before the bytes `55 48 8B EC` (`PUSH RBP; MOV RBP,RSP`), the
first instruction of a HolyC function, after the previous function's last
instruction. Those bytes are padding and are never executed.
